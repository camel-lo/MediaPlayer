# 多媒體播放器

## 專案簡介
這是一個基於 C# Windows Forms 開發的多媒體播放程式，為「視窗程式設計 (II)」的課堂練習。透過引用 Windows Media Player (COM 元件) 來實現影片與音訊檔案的播放功能。

## 功能特色
* **多格式支援**：可播放 WMV、MP4、AVI 等常見的多媒體檔案格式。
* **檔案選取**：整合 `OpenFileDialog` 元件，讓使用者能從本機自由選擇多媒體檔案。
* **播放控制**：提供獨立的「播放」、「暫停」及「停止」按鈕功能。
* **簡潔介面設計**：透過設定 `uiMode` 屬性為 `none`，隱藏原有的複雜控制列，改用自訂的按鈕進行操作。

<img width="496" height="405" alt="螢幕擷取畫面 2026-05-04 154605" src="https://github.com/user-attachments/assets/0ab23e33-9f07-4090-9d97-d26c7789374d" />
