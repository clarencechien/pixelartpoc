# 用 Forma 重做川端橋橋墩

這次挑出大永和地圖中川端橋的一座雙柱橋墩。兩個版本都沿用地圖的示意尺寸和 14 段拱弧。拱腹指兩柱之間、弧形開口上方的構件。[原本的橋墩造型](https://github.com/clarencechien/pixelartpoc/blob/32266b2a5060edca4e23bc05c7e7c47ef2519087/tools/city/architecture.py#L364) · [Forma v0.4.5](https://github.com/wrong-nebula/forma/releases/tag/v0.4.5)

![正面輪廓及兩種拱高的水平截面對照](../dist/experiments/kawabata/comparison.png)

- **畫面**　把原有橋墩幾何和 Forma 匯出的 GLB 都投影成正面輪廓，採每公尺 3.25 和 6 像素兩種比例。兩次的輪廓遮罩都相差 0 像素。這項比對在地圖頂點封裝前進行，限於正面外形，未測手機幀率。
- **剖面**　原版拱腹為畫面需要繪出正面、背面及拱底，共 84 個三角形。Forma 把同一輪廓擠出 2.64 公尺深，匯出的拱腹有 64 個三角形。按位置合併頂點後，只有一個相鄰三角形的邊在原版有 34 條，在 Forma 版有 0 條。既有地圖的雙橋剖面另用構件資料計算交線。[地圖剖面製作方式](making-of.md#雙橋剖面怎麼切)
- **改參數**　在 Forma 的 MCP 伺服器用嚴格檢查執行同一份模型兩次。把拱高從 1.87 改為 2.15 公尺、固定拱腳與構件頂高，在模型高度 6 公尺處，拱腹截面總面積從 3.2057 降至 2.2630 平方公尺。兩次都截出兩個封閉區塊。尺寸沿用地圖近似值。

## 重現

下載模型指令，用 Forma v0.4.5 CLI 執行以下命令。也可將檔案內容送進同版本 Forma MCP 的 `eval`，設定 `strict: true`、`scene: true`。輸出的橋墩由拱腹、基座、兩柱和頂帽組成，組件各自封閉。檔案末行的 `section(web,6.0)` 查詢拱腹截面。將 `rise = 1.87` 改為 `rise = 2.15` 即可重測。[模型指令](../dist/experiments/kawabata/pier.forma) · [下載 GLB](https://clarencechien.github.io/pixelartpoc/experiments/kawabata/pier.glb)

```sh
forma eval --strict --scene --out pier.glb --render pier.png --view iso pier.forma
```
