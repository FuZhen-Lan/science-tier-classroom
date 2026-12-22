# 自然科分層教室

國小自然科分層教學網頁。純靜態網頁，不需要安裝或編譯，打開 `index.html` 就能使用。

## 放上 GitHub Pages

1. 在 GitHub 建立新的 repository。
2. 按 **Add file → Upload files**，把這個資料夾裡的所有檔案拖進去，再按 **Commit changes**。`index.html` 要在最外層，不要多包一層資料夾。
3. 到 **Settings → Pages**，Source 選 **Deploy from a branch**，Branch 選 **main**、資料夾選 **/(root)**，按 **Save**。
4. 等幾分鐘，同一頁會出現網址。

## 使用前請注意

- 不要上傳真實學生的姓名、成績或學校成績匯出檔，也不要上傳課本 PDF 和課程計畫檔。
- repository 設成 private，不代表網站也是私人的；一般方案的網站，知道網址的人都能開啟。
- 登入畫面只能防止學生誤入後台，不是真正的資安保護。
- 資料存在每台裝置自己的瀏覽器裡，不同裝置之間不會同步。

## 檔案

| 檔案 | 內容 |
|---|---|
| `index.html` | 網頁骨架與登入畫面 |
| `style.css` | 版面與顏色 |
| `app.js` | 主程式：登入、後台、學生任務、匯入匯出 |
| `equip.js` | 實驗器材資料與圖 |
| `units.js` | 各單元的探究問題、學習重點、分層任務草案 |
| `plan.js` | 115 學年度學期進度 |
| `xlsx.full.min.js` | Excel 讀寫元件 SheetJS 0.18.5（Apache 2.0，授權見 `SheetJS-LICENSE.txt`） |
