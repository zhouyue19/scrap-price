# 四川 / 成都废料回收报价（Termux 每日自动更新）

查看报价（GitHub Pages，公开固定网址）：
https://zhouyue19.github.io/scrap-price/

## 工作方式

- **更新主体**：手机 Termux 本地服务器（`~/scrap-price`），每天北京时间 **08:00、11:30、14:00、18:00** 由 `cronie` 自动执行 `update.py`。
- **数据源**：
  - 主源：八闽废帮 `fj139.com`《全国废金属行情调价汇总》四川条目（废铜 / 废铝 / 废电瓶 / 废不锈钢，含涨跌）
  - 补充：中国废品网 `zgfp.com` 成都频道（补废钢及废铁 / 废铅 / 废锌 / 废纸）
  - 参考：新浪财经期货行情
- **展示方式**：抓取后把 JSON 直接内嵌进 `index.html` 并通过 GitHub API 推送到本仓库 `main` 分支，GitHub Pages 约 1 分钟内自动发布。
  **页面完全内嵌数据，不再依赖 ntfy.sh**（原方案因 GitHub Actions 定时延迟 2~5 小时错过写入窗口导致 ntfy 数据过期清空，已弃用）。
- **手机本地访问**（与手机同一 Wi-Fi 或同一 Tailscale 网络）：
  - 局域网：`http://192.168.1.62:8899/`
  - Tailscale：`http://100.100.21.69:8899/`
- **自动守护**：`crond` 每 5 分钟执行本地 `serverctl.sh watchdog` 检查网页服务，异常自动拉起；Termux 已持有 `termux-wake-lock`。
- **其他说明**：仓库中的 `cloud_price.py` 保留作早期历史参考，线上页面以 Termux 生成的 `index.html` 为准。