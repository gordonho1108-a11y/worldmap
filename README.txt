世界幸福地球仪 · 省州数据更新版
在线版：https://world-happiness-globe-hg.comfortingdugong512.chatgpt.site

电脑本地运行：
1. 解压本 ZIP 到一个文件夹。
2. 在该文件夹打开命令行，运行 python -m http.server 8000 （需 Python 3）。
3. 浏览器打开 http://localhost:8000
直接双击 index.html 可能因浏览器 file:// 限制不能读取 JSON。

手机：推荐用 Chrome / Safari 打开在线版，使用同一个 ChatGPT 账号登录。
如果电脑与手机在可信的同一 Wi-Fi，可在电脑启动上述 HTTP 服务，然后从手机浏览器输入电脑的局域网 IP 加 :8000（需防火墙允许；仅在可信网络使用）。
网页原有旋转、拖动、缩放、搜索、历史、价格等功能保留。
区域幸福数据见 regional-happiness.json，包含每条原始数值、调查年份、量表和来源；网站卡片与数据说明也展示来源。
默认截至所选年份最新调查，精确年模式只显示调查结束年份。无独立数据为灰色；全国幸福分数不会回填省州。
不同调查量表及年份不可直接比较。
印尼采用 2017 年 34 省边界，2022 年后新设省未单列。地图几何源：geoBoundaries / OpenStreetMap / Wambacher，ODbL。
