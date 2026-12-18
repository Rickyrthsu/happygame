# happygame
這是我做的快樂小遊戲，目前裡面有 12 種可以玩，之後會慢慢優化，然後裡面的AI都是透過神奇的演算法算出來的，有興趣的人可以自己打開慢慢研究，我也還在思考怎麼讓他們獲得更高分
##  怎麼開?
主頁是index.html，直接點兩下打開就可以玩了，沒有網路也能玩（字型會變成電腦內建的）
##  遊戲清單
2048、俄羅斯方塊（新版）、俄羅斯方塊（經典版）、貪食蛇、打字戰鬥機、梭哈、光點、天使與魔鬼、五子棋、合成西瓜、建築小工、散熱大作戰

兩個俄羅斯方塊是分開的，最高分各自記
##  資料夾
- `css/tailwind.css`：所有遊戲共用的樣式，事先產生好的
- `vendor/`：合成西瓜的物理引擎（matter.js）和圖示字型（Font Awesome）
##  改了 HTML 的樣式之後
如果在 HTML 裡加了新的 Tailwind class（例如 `bg-red-500`），要重新產生一次 CSS，不然新的 class 不會有效果：
```
npx tailwindcss@3 -c tailwind.config.js -i css/tailwind.src.css -o css/tailwind.css --minify
```
然後把 HTML 裡 `tailwind.css?v=` 後面的數字改成今天日期，不然 GitHub Pages 可能會先給舊的檔案
##  給不會用git的人一點提示
在目的地資料夾裡面開啟terminal，然後把指令git clone+網址，輸入進去
你就會發現你沒有下載git你沒辦法用
##  有bug怎麼辦
如果有bug可以告訴我
我也不知道你要怎麼告訴我，我也不會修嘿嘿
