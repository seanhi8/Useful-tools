# Useful Tools — 实用单页网页工具箱

纯前端、开箱即用的个人实用 HTML 工具集合。所有数据处理均在当前浏览器本地完成，无需安装客户端，不上传任何业务模板、配置或隐私内容。

🌐 **在线访问首页**：https://seanhi8.github.io/Useful-tools/

---

## 工具总览

| 工具名称 | 在线使用 | 源码文件 | 核心用途 |
| --- | --- | --- | --- |
| **CFN IAM Studio** | [立即打开](https://seanhi8.github.io/Useful-tools/cfn-iam-studio.html) | [`cfn-iam-studio.html`](./cfn-iam-studio.html) | AWS IAM Role / Policy 可视化增删改查配置、CloudFormation YAML 生成与既有权限范围中文解析 |
| **CFN-Lint Web** | [立即打开](https://seanhi8.github.io/Useful-tools/cfn-lint-web.html) | [`cfn-lint-web.html`](./cfn-lint-web.html) | 基于 Pyodide (WebAssembly) 在浏览器本地运行官方 `cfn-lint` 校验 CloudFormation 模板 |
| **多语言代码逐行解释器** | [立即打开](https://seanhi8.github.io/Useful-tools/code-line-explainer.html) | [`code-line-explainer.html`](./code-line-explainer.html) | 支持 Python / Java / JavaScript / Node.js 拖放即解析、行对齐实时编辑、静态错误红字高亮与可选 AI 深度解释 |
| **AWS CloudWatch 警报时间溯源与日志排查助手** | [立即打开](https://seanhi8.github.io/Useful-tools/cw-alarm-tracer.html) | [`cw-alarm-tracer.html`](./cw-alarm-tracer.html) | 解析 CloudWatch SNS 警报 JSON、消除评估滞后偏差、生成 Logs Insights / CLI 查询并离线定位日志首条异常 |
| **AWS EC2 Ansible CI/CD 配置生成器** | [立即打开](https://seanhi8.github.io/Useful-tools/ec2-ansible-cicd-generator.html) | [`ec2-ansible-cicd-generator.html`](./ec2-ansible-cicd-generator.html) | 可视化生成 CodeBuild + SSM + Ansible 全套 6 个仓库配置文件，内置 10 套场景预设并支持一键打包 ZIP |
| **JSON 整形 & 自动修复工具** | [立即打开](https://seanhi8.github.io/Useful-tools/json-formatter.html) | [`json-formatter.html`](./json-formatter.html) | JSON 美化、压缩、反转义、智能语法纠错、代码/树形双视图浏览 |
| **AWS S3 Bucket Policy 生成器** | [立即打开](https://seanhi8.github.io/Useful-tools/s3-policy-generator.html) | [`s3-policy-generator.html`](./s3-policy-generator.html) | 可视化构建、双向编辑与实时校验 S3 存储桶策略，内置 19 套场景模板、81 项分组 S3 权限与安全/防自锁检测 |
| **AWS SSM Change Calendar 生成器** | [立即打开](https://seanhi8.github.io/Useful-tools/ssm-change-calendar.html) | [`ssm-change-calendar.html`](./ssm-change-calendar.html) | 可视化配置 `AWS::SSM::Document (ChangeCalendar)` 与 iCalendar (`.ics`)，支持日历预览、变更状态模拟与中/日双语 |
| **Teams 会议二维码生成器** | [立即打开](https://seanhi8.github.io/Useful-tools/teams-qr-generator.html) | [`teams-qr-generator.html`](./teams-qr-generator.html) | 解析 Microsoft Teams 会议邀请文本并生成可下载、可复制、可全屏投屏的扫码入会卡片 |

> 💡 首页 [`index.html`](./index.html) 会通过 GitHub API **自动扫描仓库中的 `.html` 文件**并渲染导航卡片；向仓库新增 HTML 工具后会自动展示。

---

## 各工具详细功能

### 1.CFN IAM Studio（[`cfn-iam-studio.html`](./cfn-iam-studio.html)）
面向 AWS 架构与开发运维的 IAM 角色/策略制作与审查工具：
- **可视化构建 & CFN YAML 生成**：支持生成 `AWS::IAM::Role`（内联策略）、`Role + 独立 ManagedPolicy`、`仅 ManagedPolicy` 三种模板，内置 **67 项 AWS 常用服务**分组搜索与增删改查（CRUD）权限矩阵。
- **AWS 最佳实践自动处理**：S3 自动区分存储桶级与对象级 ARN；`ecr:GetAuthorizationToken`、`ec2:Describe*` 等仅支持 `Resource: "*"` 的操作自动拆分独立语句，并提供重复 `Sid` / 空策略 / 高权限策略提醒。
- **完整信任关系与托管策略**：内置 44 项 AWS 服务主体、自定义 `Principal.Service` / `Principal.AWS`、`sts:TagSession`（EKS Pod Identity）、GitHub Actions OIDC / EKS IRSA / Cognito / SAML 2.0 联邦身份预设，以及 33 项常用 AWS 托管策略。
- **既有权限解析器**：支持粘贴 CloudFormation YAML（含 `!Sub` / `!Ref` / `!GetAtt` / `!Join`）、CloudFormation JSON 或 IAM Policy JSON，输出中文权限全景矩阵、信任主体释义与高危越权告警。

### 2.CFN-Lint Web（[`cfn-lint-web.html`](./cfn-lint-web.html)）
纯浏览器本地运行的 AWS CloudFormation 官方静态检查工具：
- **本地 WebAssembly 运行**：通过 Pyodide 在浏览器沙箱内加载并执行官方 `cfn-lint`，模板内容不离开本机。
- **灵活的校验配置**：支持拖拽/上传 `.yaml` / `.yml` / `.json` 文件或直接粘贴代码；支持选择目标 AWS Region（东京、大阪、美东、美西、爱尔兰、新加坡）与自定义忽略规则 ID（如 `W2001,W3005`）。
- **高效排查与导出**：按 Error (E) / Warning (W) / Info (I) 分级统计与一键筛选，点击任意告警行自动跳转高亮对应源码行，支持导出 CSV 报告及 **简体中文 / 日本語** 切换。

### 3.`{}` JSON 整形 & 自动修复工具（[`json-formatter.html`](./json-formatter.html)）
离线可用、支持容错纠错的 JSON 处理工作台：
- **智能自动修复**：自动修正单引号、未加引号的键名、多余的尾随逗号或缺失逗号、`//` 与 `/* */` 注释、Python 风格的 `True` / `False` / `None`、未闭合的括号或引号，以及 Markdown 代码块 / JSONP 包裹，并清晰列出每一处修复详情。
- **丰富的编辑与浏览能力**：支持展开美化（2 空格 / 4 空格 / Tab）、压缩单行、反转义（解包转义 JSON 字符串）、递归按键排序、代码视图与可搜索/全部展开折叠的树形视图、一键回填修复结果。
- **便捷交互**：支持本地文件打开与全局拖拽、内置错误/压缩/转义示例、深色/浅色主题及 **简体中文 / 日本語** 切换。

### 4.Teams 会议二维码生成器（[`teams-qr-generator.html`](./teams-qr-generator.html)）
方便线下会议室大屏展示或移动端快速扫码入会的 Microsoft Teams 辅助工具：
- **智能提取邀请信息**：直接粘贴整段 Teams 会议邀请文本或链接，自动识别入会 URL、会议主题、会议 ID 与密码。
- **自定义会议卡片**：支持自定义时间/备注、二维码纠错等级（L/M/Q）与 5 款主题配色（Teams 紫、Fluent 蓝等），实时预览高颜值会议卡片。
- **多方式分享与隐私保护**：支持下载 PNG 会议卡片、一键复制卡片图片到剪贴板、仅下载纯二维码、**全屏投屏扫码模式（Esc 退出）**；支持会话内历史记录（关闭页面自动清除）及 **简体中文 / 日本語** 切换。

### 5.多语言代码逐行解释器（[`code-line-explainer.html`](./code-line-explainer.html)）
面向日常代码阅读、教学与快速排错的多语言逐行中文解析工具：
- **多语言自动识别与本地解析**：支持 **Python / Java / JavaScript / Node.js**，拖入或选择 `.py` / `.java` / `.js` / `.mjs` / `.cjs` / `.ts` 文件自动识别语言并生成逐行中文解释，离线可用。
- **双栏联动与行内直接编辑**：左右双栏自动对齐行高并支持同步滚动；点击右侧任意解释行自动高亮定位左侧对应代码行；行对齐视图下可直接点击代码行编辑（支持 `Enter` 自动缩进、`Tab`、多行纯文本粘贴）并实时刷新解释。
- **错误红字高亮与 AI 深度解释**：内置静态语法错误检测，在右侧解释行最右端红字高亮提示；支持一键复制完整代码、导出 Markdown 报告，并可选接入兼容 OpenAI 格式的大模型 API（Key 默认仅存当前会话）进行上下文深度解析。

### 6.AWS EC2 Ansible CI/CD 配置生成器（[`ec2-ansible-cicd-generator.html`](./ec2-ansible-cicd-generator.html)）
面向 AWS 运维自动化的 **CodeBuild + SSM + Ansible** 全套配置可视化工作台：
- **全套 6 文件同步生成**：可视化配置并实时预览 `aws_ec2.yml`（动态清单）、`ansible.cfg`、`setup_ec2.yml`（Playbook 剧本）、`buildspec.yml`（CodeBuild 构建规范）、`requirements.yml` 与 `requirements.txt`，附带 Git 仓库目录结构、IAM 权限指引与本地调试命令参考。
- **10 套常用场景预设**：内置标准 Web 服务器（AL2023 + Nginx）、Docker 容器宿主机、Ubuntu 应用节点、Java / SpringBoot、Node.js API、HAProxy 负载均衡、CloudWatch 监控采集、运维诊断跳板机、安全加固基线与最小化补丁更新预设。
- **灵活预览与一键打包**：左右分栏支持拖拽分割条自由调整比例，支持单文件下载与**一键打包下载完整 ZIP 仓库**。

### 7.AWS SSM Change Calendar 生成器（[`ssm-change-calendar.html`](./ssm-change-calendar.html)）
用于制作与验证 AWS Systems Manager Change Calendar 变更窗口的 CloudFormation 模板工具：
- **多场景快速模板**：支持 `DEFAULT_OPEN`（平时允许、指定时段封网）与 `DEFAULT_CLOSED`（平时禁止、仅窗口期允许）两种模式，内置生产节假日/大促封网、每周维护窗口、工作日 09:00-18:00、周末部署冻结 4 套常用场景模板。
- **多视图实时输出与状态模拟**：实时生成并预览 **CFN YAML**、**CFN JSON**、**iCalendar (`.ics`, RFC 5545)** 及部署验证 CLI 命令，提供**日历预览 & 任意时间点状态模拟**，直观校验变更窗口是否生效。
- **既有模板导入与双语支持**：支持导入现有 `.ics` / CloudFormation YAML / JSON 文件反向编辑、一键下载模板，并支持 **简体中文 / 日本語** 切换。

### 8.AWS CloudWatch 警报时间溯源与日志排查助手（[`cw-alarm-tracer.html`](./cw-alarm-tracer.html)）
面向 AWS 线上故障应急排查的 CloudWatch 警报溯源与日志定位工具：
- **警报 JSON 智能解析与时间轴推算**：兼容 CloudWatch 警报正文、完整 SNS Envelope 及 Lambda SNS Event，自动提取 `NewStateReason` 中最早异常数据点（或按 `Period × EvaluationPeriods` 兜底推算），消除警报评估滞后偏差，绘制按真实时间比例分布的溯源时间轴并支持点击定位左侧 JSON 原文。
- **Logs Insights 与 CLI 一键生成**：根据推算出的精确 UTC 时间窗口、目标日志组、维度过滤条件与自定义报错正则，自动生成 CloudWatch Logs Insights 查询语句、AWS CLI `start-query` / 一键轮询脚本及直达 AWS 控制台链接。
- **离线多格式日志分析与双语支持**：支持直接粘贴纯文本/多行堆栈、NDJSON、AWS CLI `get-query-results` JSON、控制台导出的 JSON 数组或 CSV，自动合并多行堆栈、按时间升序归类窗口并高亮置顶「最早命中异常日志」，支持自定义对照时区及 **简体中文 / 日本語** 切换。

### 9.AWS S3 Bucket Policy 生成器（[`s3-policy-generator.html`](./s3-policy-generator.html)）
纯本地离线运行的 AWS S3 存储桶策略可视化构建与校验工作台：
- **19 套常用场景模板与全量权限库**：按公开与 CDN（静态网站、CloudFront OAC、Referer 防盗链）、网络安全（强制 HTTPS、IP 白/黑名单、VPC / VPCE 限制）、数据加密合规（SSE-S3 / SSE-KMS 双 Deny 强制加密、禁公开 ACL、强制桶拥有者完全控制权）及跨账号/服务日志（ALB、CloudTrail、S3 访问日志）分组提供模板；内置 **81 项 S3 Bucket Policy 权限**（6 大分组、实时搜索、分组全选）及 `s3:*` 与自定义 Action 支持。
- **可视化 Principal / Condition 与双向 JSON 编辑**：主体值按类型提供常用下拉预设与自定义输入；条件限制提供带中文说明的分组运算符与 15 项常用 Condition Key 下拉预设；右侧 JSON 编辑区支持直接编辑与粘贴，实时双向同步至左侧表单，并提供格式化、压缩、一键复制与下载 `.json`。
- **AWS 规则与安全风险实时校验**：自动检查 20 KB 策略体积上限、桶级/对象级 ARN 匹配、空 Principal、重复 `Sid`、`Bool/Null` 合法值、`Allow + NotPrincipal` 危险组合、公开写入风险以及 IP/VPC 限制策略的**防自锁告警**。

---

## 如何继续添加新工具

1. 将新的独立 `.html` 文件放入仓库根目录或子目录并提交到 `main` 分支，首页会自动发现并展示。
2. *(可选)* 如需为其定制中文标题、简介、图标和标签，可在 [`index.html`](./index.html) 顶部的 `TOOL_META` 中添加对应条目：

```js
const TOOL_META = {
  'my-new-tool.html': {
    title: '工具名称',
    desc: '一句话介绍工具用途。',
    icon: '🔧',
    tags: ['标签1', '标签2']
  }
};
```

---

## 部署与隐私说明

- **GitHub Pages**：仓库根目录放置空文件 [`.nojekyll`](./.nojekyll) 可跳过 Jekyll 构建以加快发布并避免模板语法报错；在 `Settings -> Pages` 选择 `main` / `/ (root)` 即可自动上线。
- **数据安全**：除 `cfn-lint-web.html` 首次初始化从 CDN 加载 Pyodide/cfn-lint 运行时包、首页 `index.html` 调用 GitHub API 获取仓库文件清单，以及 `code-line-explainer.html` 在用户主动配置并点击“AI 深度解释”时直连用户指定的模型接口外，所有用户输入内容（模板、IAM/S3 策略、SNS 警报与日志、源码、JSON、会议链接、变更日历）均仅在浏览器本地内存中处理，不会上传至任何服务器。
