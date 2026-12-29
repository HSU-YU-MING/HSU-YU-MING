# Hsu Yu-Ming (Thomas) — 許彧銘

I build small, sharp developer tools — the kind that turn a tedious manual check into
something CI can fail a PR over. Mostly .NET, with a standing interest in accessibility
and design quality.

**Portfolio: [cornhsu.com](https://cornhsu.com)** · 中文說明在頁面最下方

## Open-source packages

Published under the `Cornhsu.*` prefix on NuGet — all MIT, green CI, released
automatically on tag push via OIDC Trusted Publishing.

| Package | What it does | Downloads |
|---|---|---|
| **[Cornhsu.Parity](https://www.nuget.org/packages/Cornhsu.Parity)** | Numeric design-fidelity checking. Instead of overlaying screenshots for a human to eyeball, it compares real values from your Figma file against the rendered UI: *"padding is 8px, design says 12px"* — precise enough to gate a PR in CI. A dotnet tool. | [![](https://img.shields.io/nuget/dt/Cornhsu.Parity.svg?label=)](https://www.nuget.org/packages/Cornhsu.Parity) |
| **[Cornhsu.XamlContrast](https://www.nuget.org/packages/Cornhsu.XamlContrast)** | Static WCAG contrast audit for XAML source. Never launches the app — scans the whole project, works out what each piece of text actually sits on, checks light and dark themes separately, exits non-zero below AA. A dotnet tool. | [![](https://img.shields.io/nuget/dt/Cornhsu.XamlContrast.svg?label=)](https://www.nuget.org/packages/Cornhsu.XamlContrast) |
| **[Cornhsu.PolyMigrate](https://www.nuget.org/packages/Cornhsu.PolyMigrate)** | The i18n-first static-site migrator — the only one that pairs your multilingual pages automatically, and honestly lists what it could not pair. Proven on a real 516-page, 4.6 GB site. A dotnet tool. | [![](https://img.shields.io/nuget/dt/Cornhsu.PolyMigrate.svg?label=)](https://www.nuget.org/packages/Cornhsu.PolyMigrate) |
| **[Cornhsu.Labeling.EntityFrameworkCore](https://www.nuget.org/packages/Cornhsu.Labeling.EntityFrameworkCore)** | Polymorphic labelling for EF Core: one label attached to any entity type, every link backed by a real foreign key — orphan rows are impossible at the database level. | [![](https://img.shields.io/nuget/dt/Cornhsu.Labeling.EntityFrameworkCore.svg?label=)](https://www.nuget.org/packages/Cornhsu.Labeling.EntityFrameworkCore) |
| **[Cornhsu.XamlKeys](https://www.nuget.org/packages/Cornhsu.XamlKeys)** | Static scope audit for XAML resource keys: works out what every `StaticResource` / `DynamicResource` actually resolves to, and flags keys that won't resolve, duplicates and unused ones. WPF, WinUI, Avalonia and .NET MAUI. A dotnet tool. | [![](https://img.shields.io/nuget/dt/Cornhsu.XamlKeys.svg?label=)](https://www.nuget.org/packages/Cornhsu.XamlKeys) |
| **[Cornhsu.XamlFit](https://www.nuget.org/packages/Cornhsu.XamlFit)** | Static text-fit audit for WPF: measures every translation with real font metrics against the width it will really get, so cut-off translations are caught without launching the app. A dotnet tool. | [![](https://img.shields.io/nuget/dt/Cornhsu.XamlFit.svg?label=)](https://www.nuget.org/packages/Cornhsu.XamlFit) |
| **[Cornhsu.XamlA11y](https://www.nuget.org/packages/Cornhsu.XamlA11y)** | Static accessibility audit for WPF XAML: controls a screen reader can't name, elements the keyboard can't reach, focus you can't see. No app launch, CI exit codes. A dotnet tool. | [![](https://img.shields.io/nuget/dt/Cornhsu.XamlA11y.svg?label=)](https://www.nuget.org/packages/Cornhsu.XamlA11y) |

The four XAML checks (XamlContrast, XamlKeys, XamlFit, XamlA11y) also ship together as one GitHub Action, **[XAML Audit](https://github.com/HSU-YU-MING/cornhsu-xaml-audit)**, which posts a single combined PR comment — [overview](https://cornhsu.com/xaml-audit).

## Selected projects

| Project | What it is | Links |
|---|---|---|
| ♿ **Ramp** | Chrome / Edge extension (MV3). Scans the live post-JavaScript DOM with axe-core, explains each WCAG failure in Traditional Chinese, and maps it to the clause number and A / AA / AAA level of Taiwan's official web accessibility spec. Ships an NVDA reading-order preview and a live-region announcement simulator. | [repo](https://github.com/HSU-YU-MING/ramp-a11y) · [Chrome Web Store](https://chromewebstore.google.com/detail/bbdbehdknkmhpbolgohjlmikbfganhfm) · [about](https://cornhsu.com/ramp-a11y) |
| 👁️ **Cornea** | Select any region of the screen for OCR, translation, structuring or explanation — entirely offline, no data leaves the machine (WPF + Ollama). | [about](https://cornhsu.com/cornea) |
| 🌐 **Walk to Awareness** | Bilingual AI Q&A for a temple exhibition marking the 250th anniversary of US independence (Cloudflare + Gemini). | [live](https://walk-to-awareness.pages.dev) · [about](https://cornhsu.com/walk-to-awareness) |
| 📊 **SDGs News Classifier** | Paste a news link, get it mapped onto the UN's 17 Sustainable Development Goals through three tiers — keywords → Cloudflare Workers AI embeddings → Gemini. Works without an API key. | [repo](https://github.com/HSU-YU-MING/sdgs-news) · [about](https://cornhsu.com/sdgs-news) |
| 📄 **PDFUnlocker** | Small desktop tool that strips the password off a PDF you already have the password for. Handles AES. Signed installer. | [repo](https://github.com/HSU-YU-MING/PDFUnlocker) · [about](https://cornhsu.com/pdf-unlock) |
| 🎮 **Seeking the Light** | Visual-novel education game where Gemini grades free-text answers semantically, so players aren't limited to multiple choice. | [play](https://hsu-yu-ming.github.io/seeking-the-light/) · [repo](https://github.com/HSU-YU-MING/seeking-the-light) |
| 🖥️ **ZeroCel** | 2D animation software that uses AI to fill in the inbetweens and split drawings into layers — the animator keeps the key frames. Rewritten from scratch in C# with Avalonia; all AI runs on your own machine (ONNX / Windows ML). v2.0 for Windows. | [download](https://zerocel.cornhsu.com/download) · [about](https://cornhsu.com/zerocel) |

More — QuillNest, Kindling, FetchWeave and others — at [cornhsu.com](https://cornhsu.com).

## Stack

`C# / .NET / WPF / Avalonia` · `Python` · `JavaScript` · `Cloudflare Pages / Workers / KV` · `Gemini / Ollama / ONNX`

## Background

BSc in Information Application, Fo Guang University (Taiwan); currently a master's
student there.

📫 hello@cornhsu.com

---

<details>
<summary><b>中文版</b></summary>

<br>

我做的是小而利的開發者工具——把原本只能靠人眼一格一格核對的事，變成 CI 可以直接擋 PR 的檢查。
主力是 .NET，長期關注無障礙與設計品質。

**作品集：[cornhsu.com](https://cornhsu.com)**

### 開源套件（NuGet）

以 `Cornhsu.*` 為前綴發佈，皆為 MIT、CI 全綠、推 tag 即以 OIDC Trusted Publishing 自動上架。

| 套件 | 一句話 |
|---|---|
| **[Cornhsu.Parity](https://www.nuget.org/packages/Cornhsu.Parity)** | 數值級設計還原度檢查——不疊圖給人眼看，而是抓 Figma 與實作端的真實數值比對：「padding 是 8px，設計稿寫 12px」，精確到可以進 CI 擋 PR（dotnet tool） |
| **[Cornhsu.XamlContrast](https://www.nuget.org/packages/Cornhsu.XamlContrast)** | XAML 原始碼的 WCAG 對比度靜態稽核——不開 App、掃全專案，算出每段文字實際疊在什麼顏色上，深淺兩套主題各算一次，低於 AA 就讓 CI 紅燈（dotnet tool） |
| **[Cornhsu.PolyMigrate](https://www.nuget.org/packages/Cornhsu.PolyMigrate)** | i18n-first 舊站搬遷工具——唯一會自動配對多語版本頁面的搬遷器，配不起來的也誠實列出；已在真實的 516 頁、4.6 GB 網站上驗證（dotnet tool） |
| **[Cornhsu.Labeling.EntityFrameworkCore](https://www.nuget.org/packages/Cornhsu.Labeling.EntityFrameworkCore)** | EF Core 多型標籤系統——同一個標籤貼在任何型別上，每條連結都有真外鍵，資料庫層級就不可能出現孤兒列 |
| **[Cornhsu.XamlKeys](https://www.nuget.org/packages/Cornhsu.XamlKeys)** | XAML 資源鍵的靜態作用域稽核——算出每個 StaticResource／DynamicResource 實際解析到哪裡，找出找不到、重複與沒用到的鍵；支援 WPF、WinUI、Avalonia、.NET MAUI（dotnet tool） |
| **[Cornhsu.XamlFit](https://www.nuget.org/packages/Cornhsu.XamlFit)** | WPF 多語系文字的靜態容納度稽核——用真的字型度量，量每個語言的譯文放不放得進實際可用的寬度，不開 App 就抓到被切掉的翻譯（dotnet tool） |
| **[Cornhsu.XamlA11y](https://www.nuget.org/packages/Cornhsu.XamlA11y)** | WPF 的靜態無障礙稽核——找出螢幕閱讀器念不出名稱的元件、鍵盤到不了的地方、看不到的焦點，不開 App、CI 離開碼（dotnet tool） |

四支 XAML 檢查（XamlContrast、XamlKeys、XamlFit、XamlA11y）也包成一個 GitHub Action **[XAML Audit](https://github.com/HSU-YU-MING/cornhsu-xaml-audit)**，結果合成一則 PR 留言——[總覽](https://cornhsu.com/xaml-audit)。

### 代表作品

| 作品 | 一句話 |
|---|---|
| ♿ **[Ramp](https://cornhsu.com/ramp-a11y)** | 網頁無障礙檢測擴充套件，以 axe-core 掃 JavaScript 執行後的實際 DOM，用繁體中文說明成因與修正方式，並對應台灣「網站無障礙規範」的準則編號與等級；已上架 Chrome 商店 |
| 👁️ **[Cornea](https://cornhsu.com/cornea)** | 螢幕框選 OCR／翻譯／結構化／解釋，全程離線不外傳（WPF + Ollama） |
| 🌐 **[Walk to Awareness](https://cornhsu.com/walk-to-awareness)** | 香雲寺 × 美國獨立 250 週年雙語 AI 問答（Cloudflare + Gemini） |
| 📊 **[SDGs 新聞分析器](https://cornhsu.com/sdgs-news)** | 貼一則新聞連結，用三層判斷落到聯合國 17 項永續發展目標；免金鑰能用 |
| 📄 **[PDFUnlocker](https://cornhsu.com/pdf-unlock)** | 已知密碼的 PDF 一鍵解鎖，支援 AES，安裝檔有簽章 |
| 🎮 **[佛光尋光記](https://hsu-yu-ming.github.io/seeking-the-light/)** | AI 語意判定互動視覺小說，玩家自由作答也能被理解與評分（Gemini） |
| 🖥️ **[ZeroCel](https://cornhsu.com/zerocel)** | 用 AI 補中割和拆圖層的 2D 動畫軟體，關鍵格留給動畫師；C# 與 Avalonia 從頭重寫，AI 全部在本機執行（ONNX · Windows ML）；2.0 版可[下載](https://zerocel.cornhsu.com/download)（Windows） |

更多作品（QuillNest、Kindling、FetchWeave⋯⋯）都在 [cornhsu.com](https://cornhsu.com)。

### 學歷

佛光大學資訊應用學系畢業，現為同校碩士生。

📫 hello@cornhsu.com

</details>
