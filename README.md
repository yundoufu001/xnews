# xnews — 海外长文 · 中文改写

一个中文长文阅读站：把海外作者（以 AI 领域为主）的公开长文，改写成
可直接读的中文长文，保留原作者与日期署名，并提供归档与 RSS 订阅。

- 仓库：https://github.com/yundoufu001/xnews
- 形态：零依赖静态站，纯 HTML / JSON / XML，无构建步骤、无数据库
- 维护者：勝治（GitHub: [@yundoufu001](https://github.com/yundoufu001)）

## 功能

- `index.html` — 首页：按日期倒序的文章卡片（作者、日期、标题、导语）
- `a/<slug>.html` — 文章页：中文改写全文，单栏长文排版（720px 栏宽、衬线字体）
- `archive.html` — 归档页：全部文章索引
- `articles.json` — 文章元数据清单（id / 标题 / 导语 / 作者 / 日期），供程序消费
- `feed.xml` — RSS 订阅源，新文章发布后同步更新

截至 2026-12-17，站内共 106 篇改写文章，覆盖 OpenAI、Anthropic、
Google DeepMind 等机构与多位独立作者的公开长文，持续更新中。

## 本地运行

无需安装任何依赖，任一静态文件服务器即可：

```bash
git clone https://github.com/yundoufu001/xnews.git
cd xnews
python3 -m http.server 8000
# 浏览器打开 http://localhost:8000
```

也可以直接用浏览器打开 `index.html`，或把整个目录部署到任意静态托管
（Nginx / Caddy / GitHub Pages 等），把根目录指向仓库根即可。

## 部署与服务器需求（demo / 文档）

本项目计划在一台小型 Linux 服务器上长期运行以下服务，均无商业用途、
无广告、无用户追踪：

1. **公开 demo 站**：HTTPS 静态站托管本站（首页、文章页、归档、RSS），
   作为项目对外的可访问演示与长期归档。
2. **项目文档**：同机托管部署说明、更新流程与数据格式（`articles.json`）
   文档页，与 demo 站同域名子路径。
3. **每日同步任务**：定时拉取本仓库新提交并刷新站点文件，生成/校验
   `feed.xml` 与 `articles.json`，保证 demo 与仓库内容一致。

资源需求很低：静态文件总量在 MB 级，2 vCPU / 4 GB 内存 / 50 GB 磁盘
已远超所需；主要诉求是稳定的公网 HTTPS 出口与长期在线，而非算力。

## 内容与署名说明

- 每篇文章保留原作者名与原文日期；改写文本为中文转述，版权归原作者，
  本站仅作阅读与学习用途，权利方如有异议可联系维护者删除。
- 本仓库的站点结构、模板与自有代码以 MIT 许可证发布（见 `LICENSE`）。

## 维护

- 维护者：勝治（[@yundoufu001](https://github.com/yundoufu001)）
- 更新方式：新文章以提交形式进入 `a/`，并同步更新 `index.html`、
  `archive.html`、`articles.json` 与 `feed.xml`。
- 问题反馈：请在 GitHub 仓库提 issue。

## 许可证

MIT，见 [LICENSE](LICENSE)。

<!-- TODO(Simafri): 若获 Fondation Simafri 开源托管支持，在此行替换为正式归属行，
     并在站点页脚同步挂出，例如：
     Hosting for this project is provided by Fondation Simafri (https://www.simafri.com). -->
