# Market Microstructure Lab


台股市場微結構實證研究｜Day 001（2026-12-04）與 Day 002（2026-12-07），TOP800。


## 研究方向與最新進度

- [日內研究｜Intraday](intraday/)：開盤資訊、Tick、成交／價格回饋、Hawkes。
- [跨日與周間研究｜Interday](interday/)：首次跨日參數比較與留出測試；周間研究待更多日期。
- [研究總綱](RESEARCH-ROADMAP-2026-12-05.md)｜[九項推論假設與下一步（12/08）](RESEARCH-HYPOTHESES-2026-12-08.md)
- [Day002 原始資料 manifest（雜湊）](RAW_DATA_MANIFEST-2026-12-07.json)
- [Day002 日內 V2 報告](intraday/DAY002-INTRADAY-V2-REPORT.md)｜[模型及結果](intraday/Day002-intraday-v2-models-results.zip)
- [Day002 跨日報告](interday/DAY002-CROSSDAY-REPORT.md)｜[模型及結果](interday/Day002-crossday-models-results.zip)

## 版本與研究檔案


- `RAW_DATA_MANIFEST-2026-12-04.json`：原始壓縮檔 SHA-256、資料規格及來源說明。
- `research-2026-12-04-models.zip`：所有研究 Python 程式（保留 `work/` 路徑）、執行順序與縱向研究規格。
- `research-2026-12-04-derived-results.zip`：各模型逐股估計、摘要、研究方法與衍生統計圖。包含最新聯合交易活動—價格狀態研究。
- `CHECKPOINT-2026-12-04.md`：目前模型及結果狀態、重點限制。


## 原始資料政策


原始行情不在公開 GitHub 保存。使用者本機持有完整原始 `raw.zip`，本倉庫只保留 SHA-256 與取得方式。原始逐筆成交與報價、秒級交易計數、逐事件價格紀錄、個股細粒度價格路徑等可能重建行情的檔案均不公開。使用者必須依原資料來源之授權取得原始檔，不提供下載原始行情的替代連結。


## 重現研究


1. 解壓 models ZIP 到本地專案目錄；取得有授權的 `raw.zip` 並核對 manifest SHA-256。
2. 將 ZIP 的 `raw/` 解壓到本地 `work/raw/`，建立 `outputs/`，依 models ZIP 內的 `RUN_ORDER.md` 執行。
3. 建議使用 Python 3.14 或相容版本及 requirements 記錄的套件；環境差異可能導致數值優化、缺值及圖表細節不同。
4. 目前僅兩個交易日，資料母體由盤後 TOP800 選擇；Day002為探索性跨日留出，並非最終獨立樣本外驗證。模型係數不是因果效果，報價估值差不是可成交交易績效。


本倉庫不含 API 憑證、帳密、金鑰或原始市場行情。未授予第三方轉散布原始行情的權利。

