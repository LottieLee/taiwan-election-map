# 台灣選舉里級地圖

1994–2026 年全台總統（1996–2024）與縣市長選舉的地圖：先看全台各縣市，點進縣市看鄉鎮市區，再點鄉鎮看村里，每一層都可以疊上相對任何一屆的變化箭頭（藍綠差距、國民黨或民進黨得票率）。

線上版：https://lottielee.github.io/taiwan-election-map/

- `index.html`：網頁本體（d3、topojson 由 cdnjs 載入）
- `d/nat.json`：全台各縣市（2010 年以前台中、台南、高雄縣市分開）每屆得票
- `d/<縣市代碼>.json`：該縣市每屆的鄉鎮市區與村里得票；陣列為各主要候選人得票，最後一格是有效票
- `g/tw.json`：鄉鎮市區與縣市界（taiwan-atlas）
- `g/<縣市代碼>_<日期>.json`：該縣市在某一版村里界（內政部國土測繪中心，經簡化）

政黨代碼：k 國民黨、d 民進黨、n 新黨、p 親民黨（含 2000 年宋楚瑜）、w 民眾黨（含柯文哲 2014、2018，黃珊珊 2022）、o 其他與無黨籍。

## 資料來源

- 1994–2024 年：中選會選舉資料庫 voteData（[kiang/db.cec.gov.tw](https://github.com/kiang/db.cec.gov.tw)）。2004 年總統選舉台北縣五股以下 15 鄉、台中市、花蓮縣卓溪鄉的村里代碼錯位，改用中選會網站數字。
- 2026 年：中選會各縣市「縣市長選舉候選人在各投開票所得票數一覽表」，依村里加總。
- 村里界：內政部國土測繪中心 2014–2026 年各版（[kiang/taiwan_basecode](https://github.com/kiang/taiwan_basecode)），每個縣市每一屆各自採用對得最好的一版。
- 鄉鎮市區與縣市界：[taiwan-atlas](https://github.com/dkaoster/taiwan-atlas)。
