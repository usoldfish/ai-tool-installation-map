# AI 工具安装避坑地图

给 AI 新手的安装避坑指南：分清 Claude Desktop、Claude Code、CLI、GUI、TUI、插件、MCP、全局安装和项目安装。

## 适合谁

- 刚开始学习 AI 工具的新手
- Mac 用户
- Vibe Coding 初学者
- 正在使用 Claude、ChatGPT、Cursor、VS Code、MCP、Codex、Gemini、Aider 的人
- 经常遇到 `command not found`、重复安装、插件不生效、pip/npm 装错位置的人

## 页面内容

- Web / GUI / CLI / TUI / 插件怎么分
- Claude Desktop 和 Claude Code 的区别
- AI 工具到底装在哪里
- 全局安装 vs 项目安装
- Mac 用户常见坑
- MCP、插件、扩展的区别
- 新手排查流程
- 工具身份卡模板
- 10 条避坑原则

## 部署到 GitHub Pages

1. 新建 GitHub 仓库，例如：`ai-tool-installation-map`
2. 上传本项目的 `index.html` 和 `README.md`
3. 进入仓库 `Settings` → `Pages`
4. Source 选择 `Deploy from a branch`
5. Branch 选择 `main`，目录选择 `/root`
6. 保存后等待 GitHub Pages 生成公开链接

最终链接通常类似：

```text
https://你的用户名.github.io/ai-tool-installation-map/
```

## 本地预览

直接双击 `index.html` 即可。

也可以用本地服务器：

```bash
python3 -m http.server 8080
```

然后浏览器打开：

```text
http://localhost:8080
```

## 分享建议

- 公众号：放页面链接 + 摘要 + 截图
- 小红书：把页面里的流程图拆成长图
- Threads / X：用短帖引流到 GitHub Pages
- GitHub：README 写清用途，方便被 Star 和收藏
