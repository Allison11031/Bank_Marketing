# 銀行電話行銷：定存申購預測（Bank Marketing）

預測客戶在電話行銷後，是否會申購定期存款。

> **專案狀態：重新檢視中（v2）**
> 本專案原為碩士班課程作業（v1，以 R 完成）。2026 年 12 月起重新檢視資料與分析流程，修正原分析的問題。v1 的模型結果目前不作為最終結論。

---

## 背景與目標

資料來自葡萄牙一家銀行在 2008–2010 年間進行的電話行銷活動。目標變數 `y` 表示客戶是否申購定期存款。

本專案希望回答兩個問題：

1. 哪些客戶特徵、聯絡方式與經濟環境，和申購意願有關？
2. 能否在**撥打電話之前**，預測哪些客戶較可能申購？

## 資料

| 項目 | 內容 |
|---|---|
| 來源 | [UCI Machine Learning Repository – Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing) |
| 使用檔案 | `bank-additional-full.csv`（41,188 筆，20 個特徵 + 目標變數） |
| 期間 | 2008 年 5 月 – 2010 年 11 月，資料依時間排序 |
| 目標變數 | `y`：yes 4,640 筆（11.27%）、no 36,548 筆，類別不平衡 |

特徵分為四組：

- **客戶基本資料**：age、job、marital、education、default、housing、loan
- **本次活動最後一次聯絡**：contact、month、day_of_week、duration
- **其他活動紀錄**：campaign、pdays、previous、poutcome
- **社會經濟指標**：emp.var.rate、cons.price.idx、cons.conf.idx、euribor3m、nr.employed

原始資料沒有年份欄位。依「資料按時間排序、月份往回跳即換年」的規則推算出 `year`，並以月指標與季指標交叉驗證。

## v1 分析摘要（課程版本）

**方法**
- 描述統計、相關係數熱圖、各變數與 `y` 的申購率比較
- 假設檢定：t 檢定、卡方檢定、Fisher 精確檢定
- 缺失值插補（mice）、stepwise 特徵選擇
- 模型：Logistic Regression、Random Forest、Decision Tree、SVM

**主要觀察**
- 上次行銷活動成功的客戶，本次申購率約 65%，遠高於整體的 11%。
- 學生與退休人士的申購率最高，藍領最低（6.89%）。
- 有無房貸、個人信貸，與是否申購的關聯不明顯。

## 重新檢視中發現的問題

| 項目 | 問題 | 狀態 |
|---|---|---|
| `duration`（通話秒數） | 通話結束後才知道，無法用於撥打前的預測，屬於資料洩漏 | 待修正 |
| `pdays` 與 `previous` | 4,110 筆資料 `pdays = 999`（未聯絡過），但 `previous > 0`（曾被聯絡過），兩者矛盾 | 已調查，待決定分組方式 |
| `unknown` 值 | 6 個類別變數共 12,718 個 unknown，v1 一開始誤判為「無缺失值」 | 待處理 |
| 年齡分組 | 分組標籤與實際區間差一歲 | 待修正 |
| 模型評估 | 不平衡資料以 accuracy 為主要指標；Logistic Regression 的預測輸出用錯尺度 | 待修正 |
| 前處理順序 | 先插補再切分資料，測試集資訊流入訓練過程 | 待修正 |
| 程式可重現性 | v1 程式讀取的是自行新增欄位的資料檔，且使用本機絕對路徑，目前無法直接執行 | 待修正 |

## 專案結構

```
Bank_Marketing/
├── README.md
├── data/                          # 原始資料，不上傳，請從 UCI 下載
│   ├── bank-additional-full.csv
│   └── bank-additional-names.txt
├── Bank marketing.R               # v1 分析程式
├── Bank Marketing Report.pdf      # v1 課程分析報告（PDF）
└── Dataset Introduction.pdf       # v1 資料集介紹
```

## 資料來源與引用

資料來自 UCI Machine Learning Repository。

- 資料集：Moro, S., Rita, P., & Cortez, P. (2014). *Bank Marketing* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306
- 依資料集作者要求引用：Moro, S., Cortez, P., & Rita, P. (2014). A data-driven approach to predict the success of bank telemarketing. *Decision Support Systems*, 62, 22–31.


## 作者

Allison
