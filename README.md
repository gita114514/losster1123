# Ashow Fang Portfolio

紫藍霓虹、遊戲 UI / 面板風的單頁個人作品集，可直接部署到 GitHub Pages。

## 主要檔案

- `index.html`：主頁
- `styles.css`：樣式
- `script.js`：動畫與互動
- `assets/`：favicon、頭像、OG 圖與各區塊視覺資產
- `.nojekyll`：讓 GitHub Pages 以純靜態頁模式提供

## 本機預覽

直接用瀏覽器打開 `index.html` 即可。

## 最短部署到 GitHub Pages

### 方案 A：直接上傳到 repo 根目錄
1. 建立一個新的 GitHub repository
2. 把 `portfolio/` 內所有檔案與資料夾，上傳到 repo 根目錄
3. 到 GitHub Repo → `Settings` → `Pages`
4. `Source` 選 `Deploy from a branch`
5. `Branch` 選 `main`，資料夾選 `/root`
6. 存檔後等幾分鐘，GitHub Pages 就會生成網址

### 方案 B：放到 docs/
1. 把 `portfolio/` 內容複製到 repo 的 `docs/`
2. GitHub Repo → `Settings` → `Pages`
3. `Source` 選 `Deploy from a branch`
4. `Branch` 選 `main`，資料夾選 `/docs`

## 建議上線前補的最後內容

- 真實 Email / 社群連結
- 真實頭像或品牌 Logo
- 自訂網域（可選）
- GA / Search Console（可選）
