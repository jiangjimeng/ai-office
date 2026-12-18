# AI办公室（GitHub Pages 静态版）

把这个目录里的全部文件传到 GitHub Pages 仓库根目录，`index.html` 在根目录即可打开游玩。

- 画面、3D 场景、材质、员工和操作与 Muse 里的 AI办公室空间一致，是同一份客户端打包。
- 没有后台服务器：员工任务、群聊、风控规则和迭代记录存在每位访客自己的浏览器里，互不影响。
- 行情是真实数据，经 AlgoGP 公开接口读取（上游为 Coinbase / Yahoo Finance 等），可能延迟；取不到时会明说，不模拟价格。数据来源：https://www.algogp.com/docs/api/quotes 与 https://www.algogp.com/docs/api/candles
- 群聊和会议在静态版里由本地同事逻辑接话（没有云端模型），外部 AI 仍只在经纪席位盯行情，不代他们发言。
- 材质为 Poly Haven CC0 真扫描 PBR（KTX2），下载量较大，首次打开请等华尔街建好。

## 部署
Fork或下载本仓，Settings→Pages→main/root，打开链接即玩。本地`python -m http.server`后打开localhost。
