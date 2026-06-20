# WhatsNew-Radar

WhatsNew-Radar 是一个本地运行的 AI 项目日报工具。它会从 GitHub 和 Hugging Face 抓取近期热门项目，去重、打分后调用 LLM 生成中文 Markdown 日报。

## 功能

- 抓取 GitHub Trending、GitHub Search、Hugging Face Models
- 使用 LLM 评估项目价值并生成 Top 5 中文日报
- LLM 不可用时自动使用规则打分兜底
- 提供简单的本地 Web UI
- 支持离线 Mock 模式，方便测试流程

## 安装

需要 Node.js 20 或更高版本。

```bash
git clone https://github.com/<your-name>/WhatsNew-Radar.git
cd WhatsNew-Radar
npm install
```

## 配置

复制 `.env.example` 为 `.env`，填入需要的 Key：

```bash
cp .env.example .env
```

```dotenv
SILICONFLOW_API_KEY=sk-xxxxxxxxxxxxxxxxxxxx
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxx
HF_TOKEN=hf_xxxxxxxxxxxxxxxxxxxx
```

其中 `SILICONFLOW_API_KEY` 用于生成日报，`GITHUB_TOKEN` 和 `HF_TOKEN` 用于提高数据源访问稳定性。

## 运行

命令行运行：

```bash
npm start
```

启动本地 UI：

```bash
npm run ui
```

然后打开：

```text
http://localhost:8787
```

生成的日报会保存到：

```text
digests/YYYY-MM-DD/daily.md
```

## 常用命令

```bash
npm start                 # 真实抓取并生成日报
npm run ui                # 启动本地 Web UI
npx tsx src/main.ts --mock # 使用 Mock 数据测试
npm run typecheck         # TypeScript 类型检查
```


**Q: 没有 GitHub Token 能用吗？**
能，但 Search API 匿名速率仅 10 req/min，建议申请一个不带任何 scope 的 Token。

**Q: 怎么定时运行？**
搭配系统 cron / 任务计划程序调用 `npm start` 即可。CI 部署可参考 GitHub Actions。

**Q: 想加新数据源？**
在 `src/sources/` 下新建一个 fetch 模块，返回 `RawItem[]`，再在 `src/sources/index.ts` 的 `fetchAll` 中注册。
## License

MIT
