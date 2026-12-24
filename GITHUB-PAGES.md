# 部署到 GitHub Pages（一步步）

這是新的一本記帳本，請建**新的 repo**，不要覆蓋舊記帳本（accounting-book）的 repo。

## 1. 建新 repo

1. 登入 GitHub，右上角「＋」→「New repository」。
2. Repository name 填一個新名字，例如 `xin-accounting-book`。
3. 選 **Public**（GitHub Pages 免費版需要公開 repo）。
4. 其他選項不用勾，按「Create repository」。

## 2. 上傳 index.html

1. 在新 repo 頁面按「uploading an existing file」連結
   （或「Add file → Upload files」）。
2. 把部署包解壓，拖入 `index.html`（也可以連 `README.md`、`GITHUB-PAGES.md` 一起拖）。
3. 下方按「Commit changes」。

## 3. 開啟 Pages

1. Repo 上方「Settings」→ 左側「Pages」。
2. 「Build and deployment → Source」選 **Deploy from a branch**。
3. Branch 選 `main`、資料夾選 `/ (root)`，按「Save」。
4. 等一兩分鐘，重新整理這個 Pages 設定頁，會出現網址：
   `https://<你的帳號>.github.io/xin-accounting-book/`

## 4. 打開確認

1. 用手機或電腦打開上面的網址，先看到歡迎畫面，按「進入帳本」。
2. 看到示範數字（淨資產 4,428,151）就代表成功。
3. 把網址傳給朋友即可；每個人打開都是自己的一本，資料存在各自的瀏覽器，互不相通。
4. 想開始正式使用：到「設定」按「清除示範資料」。

## 之後更新版本

拿到新版 `index.html` 時：repo 頁面點 `index.html` → 右上角鉛筆旁的「…」或
「Add file → Upload files」再拖一次新版覆蓋 → Commit。等一兩分鐘 Pages 自動更新，
網址不變，使用者重新整理即可（資料存在瀏覽器，不受更新影響）。

## 選用：Google 雲端自動備份

照 `README.md` 的「Google 雲端自動備份設定」做一次；
建立 Client ID 時，「已授權的 JavaScript 來源」填 `https://<你的帳號>.github.io`
（只填來源、不加 repo 路徑）。
