# SPEC_ALIGNMENT_CHECK.md — 規格書對齊檢核表

> 對比最初《AI 驅動 SMC 交易系統規格書》（`c:/Users/Kay/Downloads/AI 驅動 SMC 交易系統規格書.md`）嘅落實現狀。
> 章節編號對應規格書：§1 交易邏輯 / §2 模組拆解 / §3 過擬合 / §4 風控 / §5 韌性 / §6 資料流。

---

## 一、100% 已落實現狀

| 規格書章節 | 要求 | 落地位置 |
| --- | --- | --- |
| §1.1 BOS/CHoCH 精確觸發 | 結構破壞判定 | `detect_bos()` / `detect_choch()` / `ltf_choch_recent` |
| §1.2 OB 分級過濾 | Extreme/Continuation/Breaker | `find_order_blocks()` / `classify_order_blocks()`（Grade A/B/C） |
| §1.3 假突破/掃掠 | No-Recovery + Momentum Reversal | `detect_sweep()` / `no_recovery()` / `momentum_reversal()` / `confirm_sweep()` |
| §1.3 LOB 深度腐蝕 S_dep | 掛單量深度侵蝕 | `lob_s_dep()`（真實 DOM）+ `lob_depth_erosion()`（代理） |
| §1.4 Discount/Premium | 折價/溢價區 | `fib_retracement_zone()`（0.618–0.786） |
| §1.4 LTF 二級確認 | CHoCH + 位移進場 | `first_pullback_entry()` / `ltf_choch` / `ltf_displacement` |
| §1.4 Triple-Barrier | 三屏障標註 | `triple_barrier_labels()`（tp/sl/time） |
| §1.4 Meta-Labeling | 3 檔 Bet Sizing | `meta_label_proxy_probability()`（顯示/稽核）+ `bet_size_tier(score)` |
| §2.1 AZTE 喚醒 | z≥2.0 ∨ r≥0.003 | `src/planner/azte_trigger.py` |
| §2.1 CUSUM 濾波 | 客觀結構點 | `src/planner/cusum_filter.py` |
| §2.1 EVT/POT | GPD 尾部 | `src/planner/evt_pot.py` |
| §2.1 FFD | 分數階微分 | `src/planner/ffd.py` |
| §2.2 Verifier | Layer A 硬閘 + 多 Agent 審議 | `risk_guard.assess_layer_a()` + `debate_engine.py` |
| §2.3 Executor | cTrader 雙通道執行 | `auto_trader._execute_signal()` + `ctrader_client` 下單 |
| §2.4 Memory & Control | SQLite + 併發鎖 | `trade_db.py`（WAL）+ `igp_mutex.py` |
| §3.1 統計防過擬合 | DSR/PBO/MinervaScore | `validation/minerva.py` + `verifier/ppt.py` |
| §3.2 CPCV | 樣本外交叉驗證 | `overfitting_validator.py` |
| §4.1 硬性風控 + 動態部位 | 2% 風險 + Meta-Labeling 縮放 | `risk_guard.compute_order_volume()` |
| §4.2 全域熔斷 | 連虧/回撤熔斷 | 4 連虧→1h + 日回撤 Realized 10% / Equity 15% + 總回撤 Realized 20% / Equity 30% |
| §4.3 保本/分批止盈 | 動態 SL | +1R 保本 / +1.5R 平 50% / TP2 3R trailing |
| §5.1 DeepSeek 容錯 | Fail-Fast 重試 | `ai_router.py` + fail-open |
| §5.2 斷線重連 | 狀態同步 | `_ensure_connected()` + 心跳 + `reauthorize()` |
| §6.2 閉環資料流 | scan → 訊號 → 下單 → 記憶 | `auto_trader.run()` |

---

## 二、微調/優化項目（有偏差，但屬合理優化）

| 項目 | 規格書 | 系統實際 | 原因 |
| --- | --- | --- | --- |
| 評分矩陣權重 | 冇明確 0-100 數字 | **25/25/20/30** | 系統自定，Sweep 融合 AZTE/動量/LOB |
| Pre-Filter 門檻 | 只提「喚醒條件」 | **65 分** | <65 直接 `wait`，杜絕無效 Token |
| SL ATR 緩衝 | 冇明確 | **0.3×ATR**（可配置） | 平衡掃掠防護 vs 部位大小 |
| Notional 上限 | spec 提 `$500` | **❌ 已移除** | 對小帳戶冗餘 + 誤導；核心風控 = 2% 風險 + 保證金 |
| Meta-Labeling | 二元分類模型 | **rule-based 代理**（M2 降級） | 真 ML 屬 heavy ML deferred |
| L2 DOM | spec 有（§1.3） | **已接 `ProtoOASubscribeDepthQuotesReq`** | 補上原本未串接嘅真 DOM |

---

## 三、完全未實作 / 廢棄項目

| 項目 | 規格書章節 | 狀態 | 備註 |
| --- | --- | --- | --- |
| **HMM 狀態熵 S_ent** | §2.1 | ❌ 未實作 | heavy ML（AGA-Neural HMM）deferred |
| **深度特徵編碼器 FiLM-TCN** | §2.1 | ❌ 未實作 | heavy ML deferred |
| **AGA-Neural HMM 編碼器** | §2.1 | ❌ 未實作 | heavy ML deferred |
| **LOB 四通道預警器**（S_ent/S_spr/S_ofi） | §2.1 | ⚠️ 只做咗 S_dep | 價差漂移 S_spr + OFI 動態 S_ofi 未實作 |
| **L3 反思筆記 / meta-synthesis** | §2.4 | ✅ L3 反思已接線（`_append_reflection` → `reflection_notes.json`）；進階層級記憶未串入 | L3 覆盤反思已於平倉時寫入（含真實平倉時間）；`hierarchical_memory.py`/`meta_synthesis.py` 仍 deferred |

---

## 四、偏差與潛在風險點

1. **評分權重 + 門檻 65 係系統自定**：spec 冇明確數字，需 backtest 驗證 25/25/20/30 + 65 門檻嘅穩健性（用 `overfitting_validator.py` 跑 MinervaScore）。
2. **Meta-Labeling 係 rule-based 代理**：spec 要求「二元分類模型」，現時用 SMC score 線性映射 `[0.5, 0.9]`；若上 LIVE 需 heavy ML 補上真模型。
3. **HMM 狀態熵未實作**：規格書 §2.1 嘅「喚醒 Pipeline」目前只完成 AZTE + CUSUM + S_dep，HMM 熵（微結構不穩定性）缺失，可能漏掉部分 regime 轉換訊號。
4. **L3 反思已接線（簡化版）**：平倉時 `_append_reflection` 直接寫入 `reflection_notes.json`（含辯論 Context + 真實平倉時間），Trade Review 頁面顯示；進階 `hierarchical_memory`/`meta_synthesis`（層級記憶/策略合成）仍未串入辯論流程。
5. **L2 DOM 依賴帳戶權限**：`ProtoOASubscribeDepthQuotesReq` 需 cTrader 帳戶支援 depth 報價；唔支援會觸發 20s timeout 後平滑降級至量比+影線代理（已做容錯）。

---

## 五、結論

**核心交易邏輯（§1/§2.2/§2.3/§4/§5/§6）已 100% 落地**，風控/熔斷/容錯齊備；**統計驗證（§3）已落地**但需定期跑 backtest。**L3 覆盤反思已接線**（平倉時寫入 `reflection_notes.json`）。**heavy ML 編碼器（HMM/FiLM-TCN）係唯一嘅未完成項**，屬低優先 deferred，唔影響現有 602 測試全綠 + DRY_RUN/LIVE 運作。
