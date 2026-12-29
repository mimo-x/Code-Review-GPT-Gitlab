<p align="center">
  <img src="docs/img/log.png" width="220" alt="Code Review GPT"/>
</p>

<p align="center">
  <a href="https://github.com/mimo-x/Code-Review-GPT-Gitlab/stargazers"><img src="https://img.shields.io/github/stars/mimo-x/Code-Review-GPT-Gitlab?style=flat-square&color=2563eb" alt="stars"/></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/mimo-x/Code-Review-GPT-Gitlab?style=flat-square&color=64748b" alt="license"/></a>
  <img src="https://img.shields.io/badge/Django-4.1-0c4b33?style=flat-square&logo=django" alt="Django"/>
  <img src="https://img.shields.io/badge/Vue-3-42b883?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue 3"/>
  <img src="https://img.shields.io/badge/Docker-Compose-2496ed?style=flat-square&logo=docker&logoColor=white" alt="Docker"/>
</p>

<p align="center">
  <a href="./README.md">中文</a> · <b>English</b> · <a href="https://tqz0rsrhsvf.feishu.cn/docx/FlgzdMrj0oYOg2xXY7EcrsZZnjb?from=from_copylink">Documentation (Chinese)</a>
</p>

## 📚 Overview

> Code Review GPT reviews GitLab merge requests (MRs) and posts findings on the affected lines. Its built-in Review Agent follows dependencies across files to catch regressions that a diff alone can miss.

**What makes it useful? ✨**

🐶 **GitLab integration.** Get a summary and inline discussions directly in your MR. Support for GitHub, Gitee, and Bitbucket is planned.

🤖 **Review Agent.** A code change graph helps agents divide the work and check findings against the source.

🐱 **Choice of review engine.** Use Review Agent, send the diff to a model in one pass, or run Claude Code in a checkout of the MR.

🦊 **Self-hosted models.** Run reviews on your own infrastructure, including with smaller models such as Qwen3.5-9B.

🦁 **Ongoing development.** We follow code review research and use it to improve how agents investigate and prioritize findings.

## 🧠 Review Agent

Review Agent uses a **symbol-level code change graph (ChangeGraph)** to plan repository-wide reviews. Agents investigate related changes in parallel, then a final review combines their findings.

<p align="center">
  <a href="docs/img/readme/review-agent.png"><img src="docs/img/readme/review-agent.png" width="720" style="max-width: 92%;" alt="Review Agent groups related changes, investigates each cluster in parallel, and consolidates the findings"/></a>
</p>

**🕸️ Graph-based review**

Review Agent uses abstract syntax trees to identify changed functions, methods, and classes across multiple languages. Graph edges capture relationships such as calls and imports.

- **Task planning.** The scheduler groups related changes across files and allocates investigation budgets based on risk and complexity.
- **Code exploration.** Agents look up definitions, trace calls, and search for references to see how a change affects other parts of the repository.

**🔍 Parallel investigation**

Each agent investigates one cluster of changes with its own context and working memory. It can use 11 code analysis tools to gather evidence.

- **Candidate sampling.** Independent passes identify potential issues from different angles. The agent merges overlapping candidates before investigating them.
- **Context management.** As the context window fills up, the agent hides older tool output while keeping evidence references and a record of open questions and findings.
- **Traceable findings.** Each finding must identify a source snippet and cite tool evidence. Agents can revise or withdraw findings as they learn more.

**🎯 From candidates to findings**

The system checks code locations and evidence references, filters findings, and removes semantic duplicates. A final review groups issues with a common root cause and reassesses their severity.

**Review depth**

| Tier | How it works |
| :--- | :--- |
| **Standard** (recommended) | Focuses on merge blockers to keep routine reviews fast and inexpensive. |
| **Enhanced** | Allows more steps and a larger budget to check callers and edge cases. |
| **Expert** | Adds independent candidate sampling for broader coverage. Uses more tokens and takes longer. |

## 🏗️ Platform architecture

A shared review pipeline connects GitLab, review engines, model providers, and notification channels. You can switch engines without reconfiguring webhooks or notifications.

<p align="center">
  <a href="docs/img/readme/architecture.png"><img src="docs/img/readme/architecture.png" width="500" style="max-width: 92%;" alt="GitLab webhooks feed parallel review pipelines that share model routing and publishing services"/></a>
</p>

**⚡ Parallel review pipelines**

The platform can review multiple MRs concurrently. It matches webhook events and applies project filters before invoking the selected engine. Engines that need repository access get a separate worktree at the MR's commit, backed by a shared local mirror.

**🧩 Pluggable review engines**

All engines implement the same review interface. The admin console builds the settings form from the options each engine declares.

| Engine | How it reviews changes | Status |
| :--- | :--- | :---: |
| **Review Agent** | Coordinates multiple agents using the code change graph. | ✅ Available |
| **Single-pass LLM** | Sends the diff to a model in one call for a quick, low-cost review. | ✅ Available |
| **Claude Code** | Runs Claude Code in a dedicated worktree for the MR. | ✅ Available |
| **Codex, OpenCode, and others** | Additional third-party agents. | 🚧 Planned |

**🌐 Model routing**

A shared routing layer connects to OpenAI, Anthropic, Gemini, DeepSeek, and self-hosted model services.

**📣 Follow-up reviews and notifications**

When you push new commits, the platform uses issue fingerprints to match findings to existing GitLab discussions and updates the MR summary in place. New critical and major issues can appear inline on the diff. You can also send summaries to DingTalk, Feishu, and WeCom.

## 🖥️ Admin console

<p align="center">
  <b>Choose a review engine and review depth</b>
</p>

<p align="center">
  <a href="docs/img/readme/engine-config.gif"><img src="docs/img/readme/engine-config.gif" width="660" style="max-width: 92%;" alt="Choose a review engine and review depth"/></a>
</p>

<p align="center">
  <b>Enable reviews, select triggers, and customize prompts</b>
</p>

<p align="center">
  <a href="docs/img/readme/project-setup.gif"><img src="docs/img/readme/project-setup.gif" width="660" style="max-width: 92%;" alt="Set up a GitLab project"/></a>
</p>

<table align="center" style="display: table; width: auto; max-width: 92%; margin-inline: auto;">
  <tr>
    <td align="center" width="50%" valign="top">
      <a href="docs/img/readme/prompt.png"><img src="docs/img/readme/prompt.png" width="270" style="max-width: 88.25%;" alt="Review prompt editor"/></a><br/>
      <sub>Customize prompts by event</sub>
    </td>
    <td align="center" width="50%" valign="top">
      <a href="docs/img/readme/events.png"><img src="docs/img/readme/events.png" width="306" alt="Webhook event settings"/></a><br/>
      <sub>Choose which events trigger a review</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <a href="docs/img/readme/models.png"><img src="docs/img/readme/models.png" width="306" alt="Model provider settings"/></a><br/>
      <sub>Configure hosted and self-hosted models</sub>
    </td>
    <td align="center" valign="top">
      <a href="docs/img/readme/logs.png"><img src="docs/img/readme/logs.png" width="306" alt="Webhook logs"/></a><br/>
      <sub>Monitor webhook deliveries</sub>
    </td>
  </tr>
</table>

## 🚀 Quick start

### Docker Compose

Start with a fresh clone. The Docker image includes the Review Agent runtime.

```bash
git clone https://github.com/mimo-x/Code-Review-GPT-Gitlab.git
cd Code-Review-GPT-Gitlab
cp .env.example .env
```

Set `DEFAULT_USERNAME` and `DEFAULT_PASSWORD` in `.env` for the admin console. For English review comments, also set `REVIEW_OUTPUT_LANGUAGE=en`.

```bash
docker compose up -d
```

### Review your first merge request

Sign in at [localhost:3000](http://localhost:3000). The console uses Chinese labels.

1. In **Settings (配置管理)**, enter your GitLab URL and access token under **GitLab 配置**. Choose an engine under **审查引擎**, configure the default model or Claude CLI, and save.
2. Under **Webhook 事件**, click **初始化默认规则** if the rule list is empty.
3. In your GitLab project, open **Settings → Webhooks**. Enter a URL GitLab can reach, such as `http://<server>:8000/api/webhook/gitlab/`. Select **Merge request events**, save the webhook, and send a test event to register the project.
4. Reviews are off by default for new projects. In **Projects (项目管理)**, open the project and click **开启审查**. Under **Webhook 事件**, select **MR 创建** (opened), **MR 更新** (updated), or both, then click **保存** (Save).

Create or update an MR that matches the selected events. The review summary appears in GitLab.

<details>
<summary><b>Run from source instead</b></summary>

Clone the repository and configure `.env` as above. Skip the Docker Compose command, start Redis locally, and set these values in the root `.env` file.

```dotenv
REDIS_URL=redis://localhost:6379/0
VITE_DEV_PROXY_TARGET=http://localhost:8000
```

If you use Review Agent, install it in a separate Python 3.12 environment from the repository root.

```bash
python3.12 -m venv agent/.venv
agent/.venv/bin/python -m pip install "./agent[llm,python]"
```

The backend looks for `agent/.venv/bin/python` by default. Set `REVIEW_AGENT_PYTHON` if you use a different interpreter.

Start the Django backend with Python 3.11.

```bash
cd backend
python3.11 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

In another terminal, start the frontend from the repository root with Node.js 18 or later.

```bash
cd frontend
npm install
npm run dev
```

Once both services are running, follow the GitLab setup steps above.

</details>

See the [Docker deployment guide](docs/docker-deployment.md) and [FAQ](docs/QA.md) for more details.

## 💬 Community

We welcome issues and pull requests. If you find the project useful, give it a star ⭐

📮 *Email* **mixuxin@163.com**

📱 *WeChat* **isxuxin**

Join the discussion on AI for software development on WeChat.

<p>
  <img src="docs/img/xuxin.png" width="240" alt="WeChat contact QR code" />
</p>

## 🔗 References

**Research papers**

- [SmartCommit](https://doi.org/10.1145/3468264.3468551) (Shen et al., 2021) · Grouping related edits with graph partitioning
- [OpenCodeReview](https://arxiv.org/abs/2608.09290) (Li et al., 2026) · Rule-based dispatch, parallel review, and independent reflection
- [The Complexity Trap](https://arxiv.org/abs/2508.21433) (Lindenbauer et al., 2025) · Observation masking and summarization for agent context management
- [AACR-Bench](https://arxiv.org/abs/2601.19494) (Zhang et al., 2026) · Evaluating automated code review with repository context

**Engineering articles in Chinese**

- [How ByteDance combines LLMs and a knowledge base for code review](https://mp.weixin.qq.com/s?__biz=Mzg2ODQ1OTExOA==&mid=2247504479&idx=1&sn=1ec09afbb5b5b9b2aaf151994be5fd27&chksm=cea9655ef9deec48b17cbab05ddd1ab04c86736d8b469eaac6f5a707ca110ce4186e8985ff41&mpshare=1&scene=1&srcid=1011C8l5RmCM2EL4Rpl3wdRy&sharer_shareinfo=96d0a83631aaa25db87709baa250085d&sharer_shareinfo_first=96d0a83631aaa25db87709baa250085d#rd)
- [How Meituan visualizes the risks of code changes](https://tech.meituan.com/2023/09/22/construction-and-practice-of-code-change-risk-visualization-system.html)

## 👥 Contributors

<table align="center" style="display: block; width: max-content; max-width: 100%; margin-inline: auto; overflow-x: auto;">
  <tbody>
    <tr>
      <td align="center" valign="top" width="14.28%">
        <a href="https://github.com/mimo-x">
          <img src="https://avatars.githubusercontent.com/u/17410629?v=4" width="64" alt="mimo-x" style="border-radius: 50%;" /><br />
          <sub><b>mimo-x</b></sub>
        </a>
      </td>
      <td align="center" valign="top" width="14.28%">
        <a href="https://github.com/Robbings">
          <img src="https://avatars.githubusercontent.com/u/88301764?v=4" width="64" alt="Robbings" style="border-radius: 50%;" /><br />
          <sub><b>Robbings</b></sub>
        </a>
      </td>
      <td align="center" valign="top" width="14.28%">
        <a href="https://github.com/vstars1">
          <img src="https://avatars.githubusercontent.com/u/196412637?v=4" width="64" alt="vstars1" style="border-radius: 50%;" /><br />
          <sub><b>vstars1</b></sub>
        </a>
      </td>
      <td align="center" valign="top" width="14.28%">
        <a href="https://github.com/kexicui">
          <img src="https://avatars.githubusercontent.com/u/96035673?v=4" width="64" alt="kexicui" style="border-radius: 50%;" /><br />
          <sub><b>kexicui</b></sub>
        </a>
      </td>
      <td align="center" valign="top" width="14.28%">
        <a href="https://github.com/andaoai">
          <img src="https://avatars.githubusercontent.com/u/55041866?v=4" width="64" alt="andaoai" style="border-radius: 50%;" /><br />
          <sub><b>andaoai</b></sub>
        </a>
      </td>
      <td align="center" valign="top" width="14.28%">
        <a href="https://github.com/zhanghuaiwei">
          <img src="https://avatars.githubusercontent.com/u/264941437?v=4" width="64" alt="zhanghuaiwei" style="border-radius: 50%;" /><br />
          <sub><b>zhanghuaiwei</b></sub>
        </a>
      </td>
      <td align="center" valign="top" width="14.28%">
        <a href="https://github.com/chenhuping">
          <img src="https://avatars.githubusercontent.com/u/38783289?v=4" width="64" alt="chenhuping" style="border-radius: 50%;" /><br />
          <sub><b>chenhuping</b></sub>
        </a>
      </td>
    </tr>
  </tbody>
</table>

## ⭐ Star History

<p align="center">
  <a href="https://star-history.com/#mimo-x/Code-Review-GPT-Gitlab&Date"><img src="https://api.star-history.com/svg?repos=mimo-x/Code-Review-GPT-Gitlab&type=Date" width="660" style="max-width: 92%;" alt="Star History Chart"/></a>
</p>

## 📑 License

This project is licensed under the [MIT License](LICENSE).
