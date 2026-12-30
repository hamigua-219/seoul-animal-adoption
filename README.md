# 首爾動物認養網站

這是一個可上傳到 GitHub Pages 的動物認養網站作業，包含 10 隻小狗、10 隻小貓的資料與三個網頁。

## 檔案說明

- `index.html`：首頁，包含狗狗區、貓咪區、全部／狗／貓篩選、名稱或品種搜尋、「我想認養」聯絡資訊彈窗、認養前準備清單與聯絡資訊。
- `volunteer.html`：志工招募頁面，包含志工工作內容、加入前須知與示意報名表單。
- `adoption-process.html`：認養流程頁面，包含認養五步驟與常見提醒。
- `animals.csv`：20 隻動物資料，欄位包含照片、名稱、品種、年齡、性別、個性描述、健康狀況、種類。
- `README.md`：本說明文件。

## 上傳前要修改的地方

地區已設定為「首爾」，站名為「首爾動物認養網站」。

以下仍是明顯的範例佔位資料，請依作業或實際需求修改：

- 聯絡電話：`0900-000-000（範例，請自行修改）`
- 聯絡信箱：`example@example.com（範例，請自行修改）`
- 聯絡地址：`首爾市範例地址（請自行修改）`

這些文字出現在三個 HTML 檔案的頁尾，首頁的「我想認養」彈窗中也有。可以用編輯器的「尋找與取代」一次修改。

動物名稱、品種、年齡、個性與健康狀況目前是作業示意資料。若要更換，請同時修改：

1. `animals.csv`
2. `index.html` 裡的 `const animals = [...]` 資料

這樣 CSV 與網站顯示內容才會一致。

## 如何上傳到 GitHub

1. 登入 GitHub，點右上角 `+`，選擇 `New repository`。
2. 輸入 repository 名稱，例如 `seoul-animal-adoption`。
3. 選擇 `Public`，再點 `Create repository`。
4. 在 repository 頁面點 `uploading an existing file`，或使用 `Add file` → `Upload files`。
5. 把以下檔案拖進去：
   - `index.html`
   - `volunteer.html`
   - `adoption-process.html`
   - `animals.csv`
   - `README.md`
6. 點 `Commit changes` 完成上傳。

## 如何開啟 GitHub Pages

1. 進入 GitHub repository。
2. 點上方 `Settings`。
3. 左側選單點 `Pages`。
4. 在 `Build and deployment` 的 `Source` 選擇 `Deploy from a branch`。
5. Branch 選擇 `main`，資料夾選擇 `/ (root)`。
6. 點 `Save`。
7. 等待幾分鐘後，回到 `Settings` → `Pages`，就會看到網站網址，通常格式為：

```text
https://你的GitHub帳號.github.io/seoul-animal-adoption/
```

## 注意事項

- 網站使用 Tailwind CSS CDN 與 Unsplash 公開圖片，瀏覽時需要網路。
- 圖片載入失敗時，首頁會自動顯示備用圖案，避免版面破掉。
- 志工報名表單是示意功能，送出後不會真的傳送或儲存資料。
- 本網站動物與聯絡資料皆為作業範例，不要把範例電話、信箱或地址當成真實機構資料。
