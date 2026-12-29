# 湘居 · 长沙选房

长沙楼盘三维看房网页：日照、窗景、道路噪声、楼间距、户型和周边配套。纯静态页面，无需后端。

- 直接打开乾道·湘江湾：在网址后加 `?p=qiandao`
- 本地预览：在本目录运行 `python -m http.server 8000`，再打开 `http://localhost:8000`（不能直接双击 index.html）

价格、销控、日照和噪声均为模拟计算，以项目方公示为准。

## 数据来源

- 建筑轮廓与道路：© OpenStreetMap contributors，按 ODbL 许可使用
- 地形：AWS Terrain Tiles
- 近期卫星影像：Contains modified Copernicus Sentinel data 2026
- 高清卫星影像与电子地图：高德地图，版权归其所有
- 组件：three.js（MIT）、Leaflet（BSD-2-Clause）
