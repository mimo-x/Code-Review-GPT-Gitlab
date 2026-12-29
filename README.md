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
  <b>中文</b> · <a href="./README_EN.md">English</a> · <a href="https://tqz0rsrhsvf.feishu.cn/docx/FlgzdMrj0oYOg2xXY7EcrsZZnjb?from=from_copylink">官方文档</a>
</p>

## 📚 项目描述

> 一个利用 Agent 帮助我们在 GitLab 上进行 Code Review、提升研发效能的项目 💪🏻 自研基于代码变更图的多 Agent 审查系统，问题定位更准更全 🎁

**这个项目有什么特点？✨**

🐶 针对 **GitLab** 定制，评论定位到行（计划支持 GitHub、Gitee、Bitbucket 等）

🤖 自研 **Review Agent**，基于代码变更图，多 Agent 分工调查、交叉核验。

🐱 支持 **多款大模型和 Harness**，主流接口均已适配，审查引擎可切换为 **Claude Code**，其他 Harness 正在火速适配中 🚀

🦊 支持 **私有化 LLM**，针对小模型优化，9B 模型也有很好的效果！

🦁 我们将一直关注研发效能领域 **最新的 Code Review 动态**，持续融入这个项目

## 🧠 Review Agent

我们自研了一套基于**代码变更图（ChangeGraph）的仓库级多 Agent 审查系统**，通过图结构组织审查任务，结合多 Agent 并行调查与「发散—收敛」机制，深入挖掘复杂代码变更中的潜在缺陷。

<p align="center">
  <a href="docs/img/readme/review-agent.png"><img src="docs/img/readme/review-agent.png" width="720" style="max-width: 92%;" alt="Review Agent 架构图：基于变更图的任务调度、多 Agent 并行调查与结果聚合"/></a>
</p>

**🕸️ 基于代码变更图的审查**

结合 AST 与符号依赖关系构建支持多种编程语言的符号级代码变更图（ChangeGraph），充分利用代码结构信息。

- **图驱动的任务调度**　将跨文件的关联变更聚类为审查簇，根据变更风险与复杂度分配调查预算。
- **图驱动的代码探索**　提供符号查询、调用链追踪、引用分析等工具，支持 Agent 沿依赖关系探索变更的影响范围。

**🔍 多 Agent 并行调查**

多个 Agent 在独立上下文中并行审查不同变更簇，每个 Agent 均具备自主调查、工具调用与记忆管理能力。

- **多路候选采样**　通过多次独立采样拓宽审查视角，合并候选疑点后深入调查。
- **上下文管理**　结合工具观察遮蔽与结构化工作记忆，保留关键证据与调查进度。
- **可追溯的审查结论**　每条发现均需锚定源码片段并引用工具证据，支持调查过程中的修正与撤回。

**🎯 发散—收敛的审查机制**

通过多路采样与并行调查扩大问题覆盖范围，再经过证据核验、语义去重与全局终审，合并同根因问题，校准严重程度，减少重复和低价值评论。

**支持三种审查力度**

| 档位 | 特点 |
| :--- | :--- |
| **日常（推荐）** | 聚焦合并前必须修复的问题，速度快、成本低 |
| **加强** | 增加调查轮次与预算，深入核查调用链和边界条件 |
| **专家** | 引入多路候选采样，进一步扩大审查覆盖范围，Token 消耗与耗时更高 |

## 🏗️ 平台架构

平台采用分层解耦的架构设计，以统一的审查流水线为核心，将代码托管平台、审查引擎、模型服务与结果发布相互解耦，支持不同审查方案的灵活接入与扩展。

<p align="center">
  <a href="docs/img/readme/architecture.png"><img src="docs/img/readme/architecture.png" width="500" style="max-width: 92%;" alt="平台架构"/></a>
</p>

**⚡ 并行审查流水线**

支持多个 MR 并行审查，统一处理事件匹配、审查范围控制与工作区管理。通过本地仓库镜像复用代码资源，按提交版本创建独立工作区，为 Agent 提供完整、隔离的仓库上下文。

**🧩 可插拔审查引擎**

通过统一的审查接口抽象不同的审查方式，支持在管理后台一键切换引擎，并根据引擎声明动态生成配置界面。

| 审查引擎 | 特点 | 状态 |
| :--- | :--- | :---: |
| **Review Agent** | 自研基于代码变更图的多 Agent 审查系统 | ✅ |
| **Single-pass LLM** | 单次模型调用，低延迟、低成本 | ✅ |
| **Claude Code** | 在独立代码工作区中执行 Claude Code 审查 | ✅ |
| **Codex、OpenCode 等** | 更多第三方 Agent 框架 | 🚧 规划中 |

**🌐 统一模型服务**

通过模型路由与供应商适配层统一接入 OpenAI、Anthropic、Gemini、DeepSeek 等模型服务，支持私有化模型部署与灵活切换。

**📣 多轮审查与结果发布**

基于问题指纹追踪多轮审查结果，复用历史讨论并原地更新审查总结，避免重复评论。重要问题直接定位至代码行，审查摘要可同步推送至钉钉、飞书、企业微信等渠道。

## 🖥️ 管理后台

<p align="center">
  <b>选择审查引擎和档位</b>
</p>

<p align="center">
  <a href="docs/img/readme/engine-config.gif"><img src="docs/img/readme/engine-config.gif" width="660" style="max-width: 92%;" alt="选择审查引擎和档位"/></a>
</p>

<p align="center">
  <b>接入项目：开启审查、选择触发事件、定制提示词</b>
</p>

<p align="center">
  <a href="docs/img/readme/project-setup.gif"><img src="docs/img/readme/project-setup.gif" width="660" style="max-width: 92%;" alt="接入项目"/></a>
</p>

<table align="center" style="display: table; width: auto; max-width: 92%; margin-inline: auto;">
  <tr>
    <td align="center" width="50%" valign="top">
      <a href="docs/img/readme/prompt.png"><img src="docs/img/readme/prompt.png" width="270" style="max-width: 88.25%;" alt="审查提示词"/></a><br/>
      <sub>按事件定制审查提示词</sub>
    </td>
    <td align="center" width="50%" valign="top">
      <a href="docs/img/readme/events.png"><img src="docs/img/readme/events.png" width="306" alt="触发事件"/></a><br/>
      <sub>选择触发审查的 Webhook 事件</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <a href="docs/img/readme/models.png"><img src="docs/img/readme/models.png" width="306" alt="模型配置"/></a><br/>
      <sub>模型配置：多家供应商与私有部署</sub>
    </td>
    <td align="center" valign="top">
      <a href="docs/img/readme/logs.png"><img src="docs/img/readme/logs.png" width="306" alt="日志监控"/></a><br/>
      <sub>Webhook 日志监控</sub>
    </td>
  </tr>
</table>

## 🚀 快速开始

### Docker Compose

推荐使用 Docker Compose 部署，镜像已包含 Review Agent 的运行环境。

```bash
git clone https://github.com/mimo-x/Code-Review-GPT-Gitlab.git
cd Code-Review-GPT-Gitlab
cp .env.example .env
```

在 `.env` 中设置后台账号 `DEFAULT_USERNAME` 和密码 `DEFAULT_PASSWORD`。如需英文评论，设置 `REVIEW_OUTPUT_LANGUAGE=en`。

```bash
docker compose up -d
```

### 完成第一次审查

打开 [localhost:3000](http://localhost:3000)，登录管理后台。

1. 在 **配置管理 → GitLab 配置** 中填写地址和访问令牌。切换到 **审查引擎**，选择引擎，配置默认模型或 Claude CLI 并保存。
2. 打开 **Webhook 事件**。如果规则列表为空，点击 **初始化默认规则**。
3. 在 GitLab 项目的 **Settings → Webhooks** 中填入 GitLab 可访问的地址，例如 `http://<server>:8000/api/webhook/gitlab/`。勾选 **Merge request events**，保存并发送一次测试事件，项目就会出现在管理后台。
4. 在 **项目管理** 中打开项目，点击 **开启审查**（默认关闭）。在 **Webhook 事件** 中勾选 **MR 创建** 或 **MR 更新**（可多选）并 **保存**。

按所选规则创建或更新一个 MR，即可在 GitLab 中查看审查结果。

<details>
<summary><b>源码运行</b></summary>

按上面的步骤克隆仓库并配置 `.env`，跳过 Docker Compose 启动命令。启动本地 Redis，并在根目录的 `.env` 中更新以下两项。

```dotenv
REDIS_URL=redis://localhost:6379/0
VITE_DEV_PROXY_TARGET=http://localhost:8000
```

如需使用 Review Agent，在项目根目录下用 Python 3.12 创建独立环境并安装依赖。

```bash
python3.12 -m venv agent/.venv
agent/.venv/bin/python -m pip install "./agent[llm,python]"
```

后端默认使用 `agent/.venv/bin/python`。如需指定其他解释器，设置 `REVIEW_AGENT_PYTHON`。

使用 Python 3.11 启动 Django 后端。

```bash
cd backend
python3.11 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

另开一个终端，在项目根目录下使用 Node.js 18 或更高版本启动前端。

```bash
cd frontend
npm install
npm run dev
```

前后端启动后，按上面的步骤接入 GitLab 项目。

</details>

更多部署细节见 [Docker 部署文档](docs/docker-deployment.md) 和 [常见问题](docs/QA.md)。

## 💬 交流
👏🏻 很高兴你能向我们提出一些问题和修改建议（Issue，PR）, 欢迎 **star 项目 ⭐️** 

📮 *Email*：**mixuxin@163.com** 

📱 *wx*：**isxuxin**

👨‍👨‍👦‍👦 如果有任何使用问题，欢迎来这里交流（<span style="background-image: linear-gradient(to right, #ff9900, #ff66cc);-webkit-background-clip: text;color: transparent;font-weight: bold;">AI 研发效能领域</span>） 👋
<p float="left">
  <img src="docs/img/xuxin.png" width="240" />
</p>



## 🔗 参考文献

**研究论文**

- [SmartCommit](https://doi.org/10.1145/3468264.3468551)（Shen 等，2021）· 基于图划分的代码变更分组
- [OpenCodeReview](https://arxiv.org/abs/2608.09290)（Li 等，2026）· 规则调度、并行代码审查与独立反思
- [The Complexity Trap](https://arxiv.org/abs/2508.21433)（Lindenbauer 等，2025）· Agent 上下文管理中的观察遮蔽与模型摘要
- [AACR-Bench](https://arxiv.org/abs/2601.19494)（Zhang 等，2026）· 仓库级自动代码审查评测

**工程实践**

- [(字节)基于大模型 + 知识库的 Code Review 实践](https://mp.weixin.qq.com/s?__biz=Mzg2ODQ1OTExOA==&mid=2247504479&idx=1&sn=1ec09afbb5b5b9b2aaf151994be5fd27&chksm=cea9655ef9deec48b17cbab05ddd1ab04c86736d8b469eaac6f5a707ca110ce4186e8985ff41&mpshare=1&scene=1&srcid=1011C8l5RmCM2EL4Rpl3wdRy&sharer_shareinfo=96d0a83631aaa25db87709baa250085d&sharer_shareinfo_first=96d0a83631aaa25db87709baa250085d#rd)
- [(美团)代码变更风险可视化系统建设与实践](https://tech.meituan.com/2023/09/22/construction-and-practice-of-code-change-risk-visualization-system.html)

## 👥 贡献者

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

本项目基于 [MIT License](LICENSE) 开源。
