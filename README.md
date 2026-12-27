# magpie-plugins

[magpie](https://usemagpie.ai) 社区插件集合。

## 插件

| 插件 | 说明 | 安装 |
|---|---|---|
| [ua-switcher](ua-switcher/) | 切换 magpie 发往上游的 User-Agent 与配套请求头；控制页面跟随 macOS / Windows 系统深浅色（在 Magpie 窗口内跟随窗口主题）自动切换外观。 | `magpie plugin add magpie-page-ua-switcher` |

根目录的 `magpie-plugin.json` 指向插件子目录；插件发布到 npm，仓库打 `magpie-plugin` 话题后出现在 Magpie 插件市场。