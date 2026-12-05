# Useful Tools — 实用单页网页工具箱

纯前端、开箱即用的个人实用 HTML 工具集合。所有数据处理均在当前浏览器本地完成，无需安装客户端，不上传任何业务模板、配置或隐私内容。

🌐 **在线访问首页**：https://seanhi8.github.io/Useful-tools/

---

## 工具总览

| 工具名称 | 在线使用 | 源码文件 | 核心用途 |
| --- | --- | --- | --- |
| **CFN IAM Studio** | [立即打开](https://seanhi8.github.io/Useful-tools/cfn-iam-studio.html) | [`cfn-iam-studio.html`](./cfn-iam-studio.html) | AWS IAM Role / Policy 可视化增删改查配置、CloudFormation YAML 生成与既有权限范围中文解析 |
| **CFN-Lint Web** | [立即打开](https://seanhi8.github.io/Useful-tools/cfn-lint-web.html) | [`cfn-lint-web.html`](./cfn-lint-web.html) | 基于 Pyodide (WebAssembly) 在浏览器本地运行官方 `cfn-lint` 校验 CloudFormation 模板 |
| **JSON 整形 & 自动修复工具** | [立即打开](https://seanhi8.github.io/Useful-tools/json-formatter.html) | [`json-formatter.html`](./json-formatter.html) | JSON 美化、压缩、反转义、智能语法纠错、代码/树形双视图浏览 |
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
- **数据安全**：除 `cfn-lint-web.html` 首次初始化从 CDN 加载 Pyodide/cfn-lint 运行时包、首页 `index.html` 调用 GitHub API 获取仓库文件清单外，所有用户输入内容（模板、IAM 策略、JSON、会议链接）均仅在浏览器本地内存中处理，不会上传至任何服务器。
