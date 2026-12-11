# 👋 Hi, I'm YoLab

###  YoLab 工作室 | 專為中小企業打造客製化解決方案

幫工廠與辦公室把每天重複、容易出錯的工作交給系統：抄寫、核對、盤點、報表。  
對不上的地方系統會標出來，由人確認後才動帳；做完附原始碼與文件，換人也接得下去。

---

## 🛠 技術棧

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-7A6418?style=for-the-badge&logo=sqlite&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-C0502E?style=for-the-badge&logo=claude&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0B8C74?style=for-the-badge&logo=fastapi&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-6B3FD4?style=for-the-badge&logo=opencv&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-2D4F9E?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-3E7E2F?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Go](https://img.shields.io/badge/Go-00819E?style=for-the-badge&logo=go&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-9B3B6E?style=for-the-badge&logo=postgresql&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-56606E?style=for-the-badge&logo=githubactions&logoColor=white)

---

##  接案服務項目

每項服務都有對應的 Demo，可以先看實際畫面再談需求。

| 服務 | 幫你省下什麼 | 先看 Demo |
|------|-------------|-----------|
| **工廠工單與品檢** | 派工、手機品檢、良率報表在同一套系統，不用紙本抄回來再打進 Excel | [yolab-workorder](https://github.com/Yakitori197/yolab-workorder) |
| **AOI 瑕疵檢測** | 相機判定 OK／NG 並框出瑕疵位置，減少人眼全檢 | [yolab-aoi-demo](https://github.com/Yakitori197/yolab-aoi-demo) |
| **單據辨識入帳** | 訂單、送貨單、發票的 PDF 或照片自動抓欄位，錯的標出來，確認後匯出 | [yolab-doc-entry](https://github.com/Yakitori197/yolab-doc-entry) |
| **帳實核對** | 手機盤點，採購、進貨、發票、收款自動配對，只看對不上的項目 | [yolab-reconcile](https://github.com/Yakitori197/yolab-reconcile) |
| **企業文件問答（AI）** | 員工用中文問規章與規格，答案附原文來源，權限外的文件查不到 | [yolab-doc-qa](https://github.com/Yakitori197/yolab-doc-qa) |
| **爬蟲與通知** | 網站資料定時抓取、比對變動，推送到 LINE 或 Discord | [yolab-web-watch](https://github.com/Yakitori197/yolab-web-watch) |
| **報表與資料整理** | Excel／CSV 健檢與營運報表，要看的數字打開就有 | [yolab-sales-dashboard](https://github.com/Yakitori197/yolab-sales-dashboard) |

---

##  精選專案

每個作品都附上「解決什麼問題」與主要限制。CI badge 會即時連到該 repo 的 GitHub Actions，可直接點開查看最新結果。

###  工廠與辦公室 Demo
| 專案 | 解決的問題 | 狀態 |
|------|-----------|------|
| [**yolab-workorder**](https://github.com/Yakitori197/yolab-workorder) | 工廠工單派工、手機品檢與良率報表在同一套系統；Excel 匯入前先預覽、標出重複料號 | [![CI](https://img.shields.io/github/actions/workflow/status/Yakitori197/yolab-workorder/ci.yml?branch=main&label=CI&logo=github)](https://github.com/Yakitori197/yolab-workorder/actions/workflows/ci.yml) |
| [**yolab-aoi-demo**](https://github.com/Yakitori197/yolab-aoi-demo) | 不需相機就能試的 AOI：判定 OK／NG、框出瑕疵位置與差異熱點；使用合成影像，不代表產線良率 | [![CI](https://img.shields.io/github/actions/workflow/status/Yakitori197/yolab-aoi-demo/ci.yml?branch=main&label=CI&logo=github)](https://github.com/Yakitori197/yolab-aoi-demo/actions/workflows/ci.yml) |
| [**yolab-doc-entry**](https://github.com/Yakitori197/yolab-doc-entry) | 訂單、送貨單、發票的 PDF 或手機照片自動抓欄位；金額不對、統編不符、單號重複都標出來，確認後才匯出 | [![CI](https://img.shields.io/github/actions/workflow/status/Yakitori197/yolab-doc-entry/offline.yml?branch=main&label=CI&logo=github)](https://github.com/Yakitori197/yolab-doc-entry/actions/workflows/offline.yml) |
| [**yolab-reconcile**](https://github.com/Yakitori197/yolab-reconcile) | 帳實核對：手機盤點，採購、進貨、發票、收款自動配對，只列出對不上的項目並算出影響金額；人確認後才結案 | [![CI](https://img.shields.io/github/actions/workflow/status/Yakitori197/yolab-reconcile/demo.yml?branch=main&label=CI&logo=github)](https://github.com/Yakitori197/yolab-reconcile/actions/workflows/demo.yml) |
| [**yolab-doc-qa**](https://github.com/Yakitori197/yolab-doc-qa) | 企業文件問答：中文問規章與規格，答案附原文來源，查不到就說查不到，權限外的文件看不到 | [![CI](https://img.shields.io/github/actions/workflow/status/Yakitori197/yolab-doc-qa/ci.yml?branch=main&label=CI&logo=github)](https://github.com/Yakitori197/yolab-doc-qa/actions/workflows/ci.yml) |

###  資料品質與營運報表
| 專案 | 解決的問題 | 狀態 |
|------|-----------|------|
| [**yolab-excel-auditor**](https://github.com/Yakitori197/yolab-excel-auditor) | 上傳 Excel／CSV，在瀏覽器內完成 14 項資料品質健檢與 0–100 可解釋評分；檔案不會上傳到伺服器 | [![CI](https://github.com/Yakitori197/yolab-excel-auditor/actions/workflows/ci.yml/badge.svg)](https://github.com/Yakitori197/yolab-excel-auditor/actions/workflows/ci.yml) [線上 Demo](https://yakitori197.github.io/yolab-excel-auditor/) |
| [**yolab-sales-dashboard**](https://github.com/Yakitori197/yolab-sales-dashboard) | 把 POS／電商匯出的銷售明細（CSV／XLSX）變成營運報表：營收、毛利、客單價、趨勢與同期比較；只在瀏覽器內計算，匯出只含彙總值 | [![CI](https://github.com/Yakitori197/yolab-sales-dashboard/actions/workflows/ci.yml/badge.svg)](https://github.com/Yakitori197/yolab-sales-dashboard/actions/workflows/ci.yml) [線上 Demo](https://yakitori197.github.io/yolab-sales-dashboard/) |
| [**yolab-data-contract-guard**](https://github.com/Yakitori197/yolab-data-contract-guard) | 偵測 CSV／JSON／NDJSON 的 schema drift 與 breaking change，提供 CLI 與 GitHub Action；報告只含位置與統計，不輸出原始值 | [![CI](https://github.com/Yakitori197/yolab-data-contract-guard/actions/workflows/ci.yml/badge.svg)](https://github.com/Yakitori197/yolab-data-contract-guard/actions/workflows/ci.yml) 尚未發布到 npm |

###  開發者工具與 AI Agent 安全
| 專案 | 解決的問題 | 狀態 |
|------|-----------|------|
| [**yolab-agent-skill-guard**](https://github.com/Yakitori197/yolab-agent-skill-guard) | 離線掃描 `SKILL.md`、`AGENTS.md`、`CLAUDE.md` 等 AI agent 指令檔，找出內嵌憑證、破壞性指令、prompt injection 與未固定版本的相依；單一 Go 執行檔，輸出可重現 | [![CI](https://github.com/Yakitori197/yolab-agent-skill-guard/actions/workflows/ci.yml/badge.svg)](https://github.com/Yakitori197/yolab-agent-skill-guard/actions/workflows/ci.yml) |
| [**yolab-devlog**](https://github.com/Yakitori197/yolab-devlog) | 自架的工程工作日誌：技術決策、事故時間軸、筆記與程式片段集中管理；單一 SQLite 檔、不對外連線 | [![CI](https://github.com/Yakitori197/yolab-devlog/actions/workflows/ci.yml/badge.svg)](https://github.com/Yakitori197/yolab-devlog/actions/workflows/ci.yml) |

###  爬蟲與資料整合
| 專案 | 解決的問題 | 狀態 |
|------|-----------|------|
| [**yolab-web-watch**](https://github.com/Yakitori197/yolab-web-watch) | 用 YAML 設定要觀察的網頁，定時擷取成結構化資料並比對新增／刪除／欄位變動，再推送 Discord 或 LINE 通知；預設遵守 robots.txt、限速、阻擋內網位址，附可離線執行的示範 | [![CI](https://github.com/Yakitori197/yolab-web-watch/actions/workflows/ci.yml/badge.svg)](https://github.com/Yakitori197/yolab-web-watch/actions/workflows/ci.yml) |

###  金融資料與聊天機器人
| 專案 | 解決的問題 | 狀態 |
|------|-----------|------|
| [**yolab-quote**](https://github.com/Yakitori197/yolab-quote) | 台股／美股統一行情 API，多個資料來源自動備援；加密貨幣只有市場模型，需自行註冊資料來源 | [![CI](https://github.com/Yakitori197/yolab-quote/actions/workflows/ci.yml/badge.svg)](https://github.com/Yakitori197/yolab-quote/actions/workflows/ci.yml) |
| [**Discord_StockBot**](https://github.com/Yakitori197/Discord_StockBot) | Discord 股票查詢機器人：台股／美股／指數、等級與角色獎勵，支援 PostgreSQL 持久化 | 使用 yolab-quote v0.1.1 |
| [**Stock_LineBot_Public**](https://github.com/Yakitori197/Stock_LineBot_Public) | 台股／美股 LINE 報價機器人（開源版，Flask + LINE Messaging API） | 使用 yolab-quote v0.1.1 |
| [**yolab-paper-trading-lab**](https://github.com/Yakitori197/yolab-paper-trading-lab) | 用自己的指標與參數做加密貨幣紙上交易：計入手續費、滑價與資金費率，帳目可重現；不碰真錢、沒有下單路徑 | [![tests](https://github.com/Yakitori197/yolab-paper-trading-lab/actions/workflows/tests.yml/badge.svg)](https://github.com/Yakitori197/yolab-paper-trading-lab/actions/workflows/tests.yml) |

###  工業 AI 視覺
| 專案 | 解決的問題 | 狀態 |
|------|-----------|------|
| [**CCD_System**](https://github.com/Yakitori197/CCD_System) | 產線 AOI 自動光學檢測 v1.2：YOLOv8 推理、OK/NG 判定策略分層、序列埠硬體剔除、可擴充工業相機介面 | 需相機與序列設備 |
| [**Yolov8_TrainSystem**](https://github.com/Yakitori197/Yolov8_TrainSystem) | YOLOv8 一條龍訓練工具：多攝影機擷取、標註、訓練、即時辨識與批次分檔 | 需自備影像資料 |

###  實用工具與學習資源
| 專案 | 解決的問題 | 狀態 |
|------|-----------|------|
| [**build-your-own-data-stack**](https://github.com/Yakitori197/build-your-own-data-stack) | 以「親手重建」學資料基礎設施的學習地圖：資料庫、儲存引擎、查詢引擎、訊息佇列 | [![CI](https://github.com/Yakitori197/build-your-own-data-stack/actions/workflows/ci.yml/badge.svg)](https://github.com/Yakitori197/build-your-own-data-stack/actions/workflows/ci.yml) |
| [**Quiz-Station**](https://github.com/Yakitori197/Quiz-Station) | 品管與建築師考題線上練習：年度／法規篩選、錯題紀錄、法規修正提醒；2025 年答案尚無官方逐題來源可核對 | [線上練習](https://yakitori197.github.io/Quiz-Station/) |
| [**BatchExtractor**](https://github.com/Yakitori197/-BatchExtractor-) | 批次遞迴解壓巢狀壓縮檔的 Windows 工具（7-Zip 後端，中英雙語 GUI） | Windows |
| [**GitHub_UploadSystem**](https://github.com/Yakitori197/GitHub_UploadSystem) | 新手向 Python 模組化專案樣板，含設定管理與單元測試 | [![tests](https://github.com/Yakitori197/GitHub_UploadSystem/actions/workflows/python-tests.yml/badge.svg)](https://github.com/Yakitori197/GitHub_UploadSystem/actions/workflows/python-tests.yml) |

---

## 📫 聯絡我

有專案需求或想先聊聊流程，請到官網的聯絡區，用 LINE 或需求表單留言。第一次諮詢不收費。

[![聯絡 YoLab](https://img.shields.io/badge/💬_LINE／需求表單-到官網聯絡-06C755?style=for-the-badge)](https://yakitori197.github.io/YoLab/#contact)
[![Website](https://img.shields.io/badge/🌐_YoLab_官網-blue?style=for-the-badge)](https://yakitori197.github.io/YoLab/)

---

<p align="center">
  <i>「用技術解決問題，讓自動化創造價值」</i>
</p>
