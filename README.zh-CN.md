# website-monitor

> 中文说明。功能与命令以原仓库 [README.md](README.md) 为准，如有出入请以英文版为准。

用 GitHub Action 定期监控一批网站的内容变化，检测到变化时通过 Telegram 发送通知。

## 工作原理

- 在 `csv` 目录的 CSV 文件里定义要监控的网站列表，workflow 定期解析并检查。
- 监控会按指定的 CSS 选择器提取网页文本，保存到 `texts` 目录。
- 文本发生变化时发送 Telegram 通知；`texts` 目录提交到仓库，可用 Git diff 查看变更历史。

监控结果还会通过 GitHub Pages 发布为静态网站和 RSS 订阅源，通知记录保存在 `notifications.jsonl`。

## CSV 格式

表头：label,active,error_count,url,selector,type,proxy,hash

- label：网站标签
- active：是否启用，yes 或 no
- url：要监控的网址
- selector：CSS 选择器；rss 类型时为逗号分隔的 feed 字段列表
- type：static（静态）/ dynamic（Selenium）/ stealth（反爬）/ rss（订阅源）
- proxy：是否启用代理，yes 或 no
- hash：兼容保留，新条目填占位值

## 本地脚本 monitor.py

python monitor.py --url <网址> [--selector <CSS选择器>] [--wait <秒数>] [--verbose] [--no-verify]

安装方式见原 README 的 Installation 一节。

## 参与贡献

欢迎提交 issue 与 PR。报告问题时请附出问题的网址、type、期望与实际结果、相关日志（去掉任何 secret）。
