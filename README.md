# 南機場與西門町時光模型

台北中華路的兩端，從 1950 到 2026 年。這是一座可以旋轉、縮放、拖曳時間軸的 3D 街區模型，用瀏覽器就能看。

**線上瀏覽：<https://nibuchoo.github.io/nanjichang-ximending-3d/>**

![1950、1974、2026 年的模型](preview.jpg)

另外三座模型：

- **[台北 101 與信義計畫區](https://nibuchoo.github.io/nanjichang-ximending-3d/taipei101/)**，檔案在 [`taipei101`](taipei101/) 資料夾。
- **[高雄車站](https://nibuchoo.github.io/nanjichang-ximending-3d/kaohsiung-station/)**，檔案在 [`kaohsiung-station`](kaohsiung-station/) 資料夾。
- **[板橋車站](https://nibuchoo.github.io/nanjichang-ximending-3d/banqiao-station/)**，檔案在 [`banqiao-station`](banqiao-station/) 資料夾。

## 怎麼看

- 按播放鍵會自動導覽 17 個事件，約兩分鐘。
- 拖曳下方時間軸換年份，上方按鈕切換全景、西門町、南機場。
- 手機：單指旋轉，雙指縮放平移。電腦：拖曳旋轉，滾輪縮放，右鍵平移。
- 點一下街區會拉近，屋頂上方標出每棟樓層；拉得愈近，標得愈多。再點一棟建物，旁邊會立起量尺，每格一層樓。
- 「看高度」把整座模型換成樓層色階，顏色愈深愈高，拖時間軸就能看天際線怎麼長高。
- 點標籤看單一地點的說明。右上角「說明」有圖例、年表和參考資料。

## 哪些有依據，哪些是推估

- 道路、河岸和約 1,190 棟現況建物的輪廓來自 OpenStreetMap。
- 已消失的田地、球道、眷舍、鐵道棚屋和中華商場，位置對照中央研究院 1948 到 1980 年空照描出。這裡沒有收錄空照影像。
- 低矮老屋、棚屋和一部分米白樓房，由程式依空照裡有房子的範圍補上。它們的年代是推估，不能當單棟屋齡看。
- 約 600 棟的樓層數有紀錄，來自 OpenStreetMap 或報導；標「約」的是推估。樓房的公尺數以每層 3.3 公尺換算，不是測量值。
- 畫面上的高度放大 1.35 倍；標示的公尺數沒有放大。

## 檔案

| 檔案 | 內容 |
| --- | --- |
| `index.html` | 頁面與 3D 程式（three.js） |
| `buildings.csv` | 建物位置、長寬、方位、高度（分米）、類型、建成年、拆除年，以及資料等級 `q`：2 樓層有紀錄，1 輪廓有紀錄但樓層推估，0 位置和樓層都是推估 |
| `outlines.json` | 輪廓不規則的建物 |
| `ground.json` | 道路、水面、綠地、田地 |
| `trees.csv` | 樹木（示意） |

座標單位是公尺，原點為 TWD97 二度分帶（EPSG:3826）的 (300300, 2768100)。

資料檔要由網頁伺服器提供，直接點兩下 `index.html` 會看不到模型。要在自己電腦上看，可以在這個資料夾執行 `python3 -m http.server`，再打開 <http://localhost:8000>。

## 資料授權

資料檔含 OpenStreetMap 的衍生內容，© OpenStreetMap 貢獻者，依 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) 授權。轉用時請保留這段標示。
