# LiteLLM Auto Router v2 — 完整整理

> 來源：LiteLLM 官方文件 <https://docs.litellm.ai/docs/proxy/auto_routing>
> 版本：Ships in **v1.94.x**（最早 dev release：2026-07-14）
> 整理日期：2026-07-27

---

## 1. 這是什麼（一句話）

LiteLLM Auto Router v2 是**內建在 LiteLLM Gateway（Proxy）裡的「自動選模型」路由器**：
client 只呼叫一個虛擬模型（例如 `smart-router`），router 會**自動判斷每個請求的複雜度**，
再轉發到對應「等級（tier）」的真實模型。**一個 router 同時支援 complexity、semantic、adaptive 三種路由。**

- 產品定位：把「模型選擇」從 client 端搬到 Gateway 統一處理。
- 舊版 **Semantic Auto Router 已 deprecated**（純 embedding，舊 config 仍可用）；v2 是推薦版。

---

## 2. 核心概念：四個 Tier（等級）

固定四級，由低到高：

```
SIMPLE  <  MEDIUM  <  COMPLEX  <  REASONING
```

每個 tier 對應一個（或一組）真實模型。多規則衝突時，一律**升到最高命中的 tier**（rule order 不會靜默改變行為）。

---

## 3. 最小設定（Proxy Quick Start）

```yaml
model_list:
  - model_name: gpt-4o-mini
    litellm_params: { model: openai/gpt-4o-mini, api_key: os.environ/OPENAI_API_KEY }
  - model_name: gpt-4o
    litellm_params: { model: openai/gpt-4o, api_key: os.environ/OPENAI_API_KEY }
  - model_name: claude-sonnet-5
    litellm_params: { model: anthropic/claude-sonnet-5, api_key: os.environ/ANTHROPIC_API_KEY }
  - model_name: gpt-5.5
    litellm_params: { model: openai/gpt-5.5, api_key: os.environ/OPENAI_API_KEY }

  # 這一顆就是 auto router
  - model_name: smart-router
    litellm_params:
      model: auto_router/complexity_router
      complexity_router_config:
        tiers:
          SIMPLE:    gpt-4o-mini
          MEDIUM:    gpt-4o
          COMPLEX:   claude-sonnet-5
          REASONING: gpt-5.5
        complexity_router_default_model: gpt-4o
```

呼叫方式跟一般模型一模一樣：

```bash
curl -X POST http://localhost:4000/v1/chat/completions \
  -H "Authorization: Bearer $LITELLM_API_KEY" \
  -d '{"model": "smart-router", "messages": [{"role": "user", "content": "What is 2+2?"}]}'
```

---

## 4. 三種分類方式（擇一；失敗一律 fallback 回 heuristic scorer）

### 4.1 Heuristic scorer（預設）
- **零 API 呼叫、亞毫秒（sub-millisecond）**。
- 對每個請求打 7 個維度的分數，加權後映射到 tier。
- **兩個以上 reasoning 標記 → 無視分數，直接進 REASONING。**

| 維度 | 判斷內容 | 預設權重 |
|---|---|---|
| tokenCount | 短（<15）或長（>400）prompt | 0.10 |
| codePresence | "function"、"class"、"api"、"database" 等 | 0.30 |
| reasoningMarkers | "step by step"、"think through"、"analyze" | 0.25 |
| technicalTerms | "architecture"、"distributed"、"encryption" | 0.25 |
| simpleIndicators | "what is"、"define"、問候語 | 0.05 |
| multiStepPatterns | "first...then"、編號步驟 | 0.03 |
| questionComplexity | 多個問號 | 0.02 |

### 4.2 LLM classifier
- 用一顆小而快的模型（Haiku、gpt-4o-mini…）做**結構化輸出**分類。
- 走同一個 `Router` instance，所以憑證、預算、fallback 都適用。
- timeout / 空內容 / schema 不符 → fallback 回 heuristic scorer。

```yaml
classifier_type: llm
classifier_llm_config:
  model: claude-haiku-4-5-20251001
  timeout_ms: 2000
```

### 4.3 Keyword rules（關鍵字規則）
- **決定性短路（deterministic short-circuit）**：命中關鍵字就落到該 tier，在 scorer 之前執行。
- 多規則命中 → 升到最高 tier。
- 開 `semantic_keyword_matching: true` 可用 embedding 比對「換句話說」的近似語意（MAX 聚合，避免被同 tier 其他詞稀釋）；embedding 失敗則 fallback 回 scorer。

```yaml
keyword_tier_rules:
  - keywords: ["hi", "hello", "thanks"]
    tier: SIMPLE
  - keywords: ["kubernetes", "k8s", "istio"]
    tier: REASONING
semantic_keyword_matching: true
embedding_model: voyage-3-5
match_threshold: 0.5
```

---

## 5. Tier Pools（一個 tier 可對多個模型）

- **單一字串**：把該 tier 釘死在一個模型。
- **List**：每次請求在池中**均勻隨機挑**（等同 simple-shuffle）；空池會在載入時報錯，不會落到 default。
- **List + `adaptive: true`**：在池內做 **Thompson sampling（多臂賭博機）**。
  - 冷啟動只在分類到的 tier 內採樣，避免成本權重把初始流量全壓到最便宜的模型。
  - 模型若出現在多個 tier，取「距分類 tier 的最小距離」。
  - 後續回合的 feedback 歸因回**實際服務上一個回應的模型**。

```yaml
tiers:
  SIMPLE:    ["gpt-4o-mini", "claude-haiku-4-5"]   # 隨機池
  MEDIUM:    gpt-4o                                # 單一釘選
  COMPLEX:   claude-sonnet-5
  REASONING: gpt-5.5
adaptive: true
```

---

## 6. Session Affinity（預設開啟）

- 把一個 session **第一輪選的模型釘住**，後續回合**跳過重新分類**。
- 目的：
  1. 不讓後續輕量問題（例如 "thanks!"）被重分類到別的 tier，而**破壞 provider 端的 prompt cache**。
  2. 讓多輪對話留在同一模型，避免「A 模型產生的歷史（如 Anthropic `thinking` block）被送到 B 模型」造成錯誤。
- `session_id` 從 request metadata 讀取；讀不到就照常每輪分類。
- 與 `adaptive: true` 併用時，被釘選的回合仍會標記 bandit 的 chosen-model metadata，讓 reward feedback 持續運作。

```yaml
session_affinity: true            # 預設；設 false 則每輪都重新分類
session_affinity_ttl_seconds: 3600
```

---

## 7. Custom Technical Keywords

內建技術詞清單較通用（有 "tcp" 沒 "udp"、有 "api" 沒 "kafka"）。此設定是**附加**到內建清單（不是取代）。

```yaml
custom_technical_keywords: [kafka, redis, postgresql, mongodb, udp, dns, ssl, ssh]
```

---

## 8. 完整可調參數（heuristic scorer 邊界與權重，皆選填）

```yaml
tier_boundaries:
  simple_medium:     0.15
  medium_complex:    0.35
  complex_reasoning: 0.60
token_thresholds:
  simple:  15
  complex: 400
dimension_weights:
  tokenCount:         0.10
  codePresence:       0.30
  reasoningMarkers:   0.25
  technicalTerms:     0.25
  simpleIndicators:   0.05
  multiStepPatterns:  0.03
  questionComplexity: 0.02
complexity_router_default_model: claude-sonnet-5
```

---

## 9. Decision Log（可觀測性）

每個路由決策輸出**一行可 grep 的 log**，用 `cause=` 標明決策來源：

```
ComplexityRouter: routing decision cause=complexity_scorer,      tier=SIMPLE,    score=-0.150, signals=['short (7 tokens)', 'simple (what is)'], routed_model=gpt-4o-mini
ComplexityRouter: routing decision cause=literal_keyword_match,  tier=REASONING,                                                              routed_model=gpt-5.5
ComplexityRouter: routing decision cause=semantic_keyword_match, tier=REASONING,                                                              routed_model=gpt-5.5
ComplexityRouter: routing decision cause=llm_classifier,         tier=COMPLEX,   score=1.000, signals=['llm-classifier:COMPLEX'],             routed_model=claude-sonnet-5
ComplexityRouter: routing decision cause=session_affinity_pin,                                                                                routed_model=gpt-5.5
```

`cause=` 種類：`complexity_scorer`、`literal_keyword_match`、`semantic_keyword_match`、`llm_classifier`、`session_affinity_pin`。

---

## 10. Router 上的 alias `litellm_params`

在 auto router deployment 上設的 `drop_params`、`cache_control_injection_points` 等 `litellm_params`，
會在 router 選定 tier 時**合併進外送請求**。**caller 明確傳的值優先**於 alias 預設。

```yaml
- model_name: smart-router
  litellm_params:
    model: auto_router/complexity_router
    drop_params: true
    cache_control_injection_points:
      - location: message
        role: system
    complexity_router_config: { ... }
```

---

## 11. Python SDK

```python
from litellm import Router

router = Router(
    model_list=[
        {"model_name": "gpt-4o-mini", "litellm_params": {"model": "gpt-4o-mini"}},
        {"model_name": "gpt-4o",      "litellm_params": {"model": "gpt-4o"}},
        {"model_name": "claude-sonnet","litellm_params": {"model": "claude-sonnet-4-20250514"}},
        {"model_name": "o1-preview",  "litellm_params": {"model": "o1-preview"}},
        {
            "model_name": "smart-router",
            "litellm_params": {
                "model": "auto_router/complexity_router",
                "complexity_router_config": {
                    "tiers": {
                        "SIMPLE":    "gpt-4o-mini",
                        "MEDIUM":    "gpt-4o",
                        "COMPLEX":   "claude-sonnet",
                        "REASONING": "o1-preview",
                    },
                    "session_affinity": True,
                    "complexity_router_default_model": "gpt-4o",
                },
            },
        },
    ],
)

response = await router.acompletion(
    model="smart-router",
    messages=[{"role": "user", "content": "What is 2+2?"}],
)
```

---

## 12. UI 設定

- 位置：**Models + Endpoints > Add Model > Auto Router tab**。
- Router Type 預設 "Auto-Router v2 [Recommended]"。
- 設定四個 tier 的 model group，可選啟用 Semantic Keyword Matching / LLM Classifier / Adaptive。
- **Test Connection**：對每個不同 tier model group 跑一次最小的 `/v1/chat/completions` 或 `/v1/embeddings`；
  綠列＝該 tier 真的可連，紅列＝顯示真實的 provider 錯誤。
- Tier / classifier 下拉排除 embedding-mode 模型；語意 embedding 下拉只列 embedding-mode 模型。
- **提交時四個 tier 都必填**，缺的會就地標紅。

---

## 13. 「何時用」對照（官方 When to use）

| 面向 | Semantic（舊/embedding） | v2 Complexity Router |
|---|---|---|
| 分類器 | utterances 的 embedding 比對 | Heuristic / LLM classifier / 詞彙+語意規則 |
| Tier 值 | 一個模型 | 一個模型、隨機池、或 adaptive（Thompson）池 |
| 延遲 | ~100–500ms（embedding 呼叫） | 亞毫秒（heuristic/keyword）或一次小 classifier 呼叫（LLM）|
| Session 釘選 | 無 | 可選 `session_affinity`（以 request metadata 的 session_id 為 key）|
| Log | 無路由原因訊號 | 每個決策有 `cause=` 標記 |
| 最適用 | 意圖式路由 | 成本/品質分級、規則+分類混合、prompt-cache 釘選 |

---

## 14. 與我們 vLLM Semantic Router 的比較（報告重點）

| 維度 | LiteLLM Auto Router v2 | 我們的 vLLM Semantic Router |
|---|---|---|
| 分類方式 | 三選一：heuristic / LLM / keyword(+semantic) | **embedding 語意相似度**（mmBERT）|
| 預設開銷 | heuristic **亞毫秒**、零 API | embedding **~115ms CPU/次**（CPU candle，無 GPU）|
| Tier 數 | 固定 4 級（SIMPLE/MEDIUM/COMPLEX/REASONING）| decisions + priority，可自訂 |
| Tier 內多模型 | 單一 / 隨機池 / adaptive bandit | 加權負載平衡（如 L4 34/33/33）|
| Session 黏著 | 內建 `session_affinity`（保 prompt cache）| **無** |
| Adaptive / bandit | 有（Thompson sampling）| **無** |
| 成本感知 | 隱含於 tier 分級 + adaptive 權重 | **無顯式成本模型** |
| 可觀測性 | `cause=` 決策 log | router log（selected-decision/model/confidence）|
| 部署形態 | LiteLLM Gateway 內建 | 獨立 ext_proc + Envoy sidecar |
| 供應商 | 多雲 API（OpenAI/Anthropic…）為主 | 自架 vLLM 後端（L4/H100）|

### 結論摘要
1. **兩者做同一件事**（依複雜度自動選模型），但 LiteLLM 把它做成 Gateway 內建功能。
2. **最大差異**：LiteLLM 預設用**亞毫秒 heuristic**，embedding 只是選項；我們**每次都跑 embedding**（較重）。
3. **LiteLLM 多出**：session affinity（保 prompt cache）、adaptive bandit、可 grep 的 `cause=` log——
   正好呼應 IBM Research 那篇文章講的「caching」與「多目標最佳化」痛點。
4. 跟我們路由邏輯最像的，其實是 LiteLLM **已 deprecated 的舊 Semantic Auto Router**；v2 是它的進化版。

---

## 15. 一頁式重點（報告用）

- **是什麼**：LiteLLM Gateway 內建的自動選模型路由器（v1.94.x，Auto Router v2）。
- **怎麼分類**：heuristic（預設，亞毫秒）／ LLM classifier ／ keyword(+semantic)，三選一、可 fallback。
- **分成幾級**：SIMPLE < MEDIUM < COMPLEX < REASONING，四級，衝突升最高。
- **tier 可放**：單模型 / 隨機池 / Thompson-sampling adaptive 池。
- **加分功能**：session affinity（保 prompt cache）、custom keywords、可調權重與邊界、`cause=` 決策 log。
- **怎麼用**：Proxy YAML / Python SDK / UI 三種；client 只呼叫 `smart-router`。
- **對我們的意義**：功能超集；可考慮把我們的 vLLM 後端接到 LiteLLM 當統一 gateway，補齊 session/adaptive/cost 能力。
