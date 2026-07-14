# Awesome Claude Code Skills

> 由 [Flaq.ai](https://flaq.ai) 维护 — AI 原生创作平台，提供图像、视频和对话生成服务。

[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)
[![GitHub stars](https://img.shields.io/github/stars/flaqai/awesome_claude_code_skills?style=social)](https://github.com/flaqai/awesome_claude_code_skills)
[![Submit Skills via Issues](https://img.shields.io/badge/Submit%20Skills-via%20Issues-brightgreen.svg)](https://github.com/flaqai/awesome_claude_code_skills/issues/new?template=submit-skill.yml)
[![提交中文 Skill](https://img.shields.io/badge/%E6%8F%90%E4%BA%A4%E4%B8%AD%E6%96%87%20Skill-via%20Issues-orange.svg)](https://github.com/flaqai/awesome_claude_code_skills/issues/new?template=submit-chinese-skill.yml)

> 一个精选、多语言、按场景分类的 Claude Code Skill 合集，帮助用户快速找到适合创作、编程、自动化、文档和行业工作流的 Skill。

> Skill 来自公开目录和开源仓库，仅用于发现和学习。如果链接失效或需要移除，请提交 issue。

> 面向中文开发者：参见 [中文 Skill 专区](#中文-skill-专区)

> **[自定义 Skill 指南 →](GUIDE_zh.md)** 学习如何创建、改编并安装你自己的 Claude Code Skill。

---

[![English](https://img.shields.io/badge/English-View-lightgrey)](README.md) [![简体中文](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-%E5%BD%93%E5%89%8D-brightgreen)](README_zh.md) [![繁體中文](https://img.shields.io/badge/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-View-lightgrey)](README_tw.md) [![日本語](https://img.shields.io/badge/%E6%97%A5%E6%9C%AC%E8%AA%9E-View-lightgrey)](README_ja.md) [![한국어](https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-View-lightgrey)](README_ko.md) [![ไทย](https://img.shields.io/badge/%E0%B9%84%E0%B8%97%E0%B8%A2-View-lightgrey)](README_th.md) [![Tiếng Việt](https://img.shields.io/badge/Ti%E1%BA%BFng%20Vi%E1%BB%87t-View-lightgrey)](README_vi.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-View-lightgrey)](README_id.md) [![Español](https://img.shields.io/badge/Espa%C3%B1ol-View-lightgrey)](README_es.md) [![Français](https://img.shields.io/badge/Fran%C3%A7ais-View-lightgrey)](README_fr.md) [![Deutsch](https://img.shields.io/badge/Deutsch-View-lightgrey)](README_de.md) [![Italiano](https://img.shields.io/badge/Italiano-View-lightgrey)](README_it.md) [![Português](https://img.shields.io/badge/Portugu%C3%AAs-View-lightgrey)](README_pt.md) [![Русский](https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-View-lightgrey)](README_ru.md) [![العربية](https://img.shields.io/badge/%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-View-lightgrey)](README_ar.md)

---

## 目录

- [为什么做这个列表](#为什么做这个列表)
- [按分类浏览](#按分类浏览)
- [统计](#统计)
- [精选 Skill](#精选-skill)
- [中文 Skill 专区](#中文-skill-专区)
- [全部 Skill](#全部-skill)
- [自定义 Skill 指南](#自定义-skill-指南)
- [如何贡献](#如何贡献)
- [收录标准](#收录标准)
- [许可证](#许可证)
- [致谢](#致谢)
- [推荐的开源项目](#推荐的开源项目)

## 为什么做这个列表

- Claude Code Skill 的价值在于用户能快速找到适合当前任务的工作流。
- 本项目会精选实用 Skill，按用途分类，并记录来源链接、热度依据和预装注意事项。

## 按分类浏览

- [Agent 工具链](#agent-工具链) - 帮助 Claude Code 查找、组合或创建其他 Skill 的基础能力。
- [编程与前端](#编程与前端) - 前端、UI、部署、仓库理解和工程工作流相关 Skill。
- [艺术创作与媒体](#艺术创作与媒体) - 覆盖图片、音频、视频、营销视觉和媒体生产的创作类 Skill。
- [浏览器自动化与测试](#浏览器自动化与测试) - 用于浏览器控制、截图、UI 检查和交互验证的 Skill。
- [文档与演示](#文档与演示) - 用于 PDF、幻灯片、报告、提案和结构化文档的 Skill。
- [数据与可视化](#数据与可视化) - 用于图表、可视化说明、数据分析和数据叙事的 Skill。
- [营销与增长](#营销与增长) - 用于 SEO、文案、发布素材、活动和增长工作流的 Skill。
- [行业能力与合规](#行业能力与合规) - 医疗、可访问性、安全、本地化和其他行业垂直 Skill。

## 统计

| Metric | Count |
|---|---:|
| Skill 总数 | 68 |
| 分类数 | 8 |
| 中文原生 Skill | 20 |
| 最后更新 | 2026-07-14 |

## 精选 Skill

- **[Using Superpowers](https://orangebot.ai/s/using-superpowers)**  
  Superpowers 框架的核心引导 Skill，教 Claude Code 在任务中优先识别、调用并遵循 Superpowers 技能链。它是 obra/superpowers 生态的入口能力，能把单次对话升级为「头脑风暴 → 写计划 → 子代理执行 → TDD → 代码审查」的完整工程流程。  
  标签: `AI Agent` `Engineering Collaboration` `Tooling`  
  来源: OrangeBot · 热度: OrangeBot 显示 39.1k weekly installs；`obra/superpowers` 仓库约 248.8k stars。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Test-Driven Development](https://orangebot.ai/s/test-driven-development)**  
  测试驱动开发 Skill，指导 Claude Code 在实现功能前先写失败测试、再写最小实现、最后重构。适合后端、前端、库开发和需要可回归验证的复杂改动。  
  标签: `Coding` `Testing` `Quality Assurance`  
  来源: OrangeBot · 热度: OrangeBot 显示 35.6k weekly installs；来源 `obra/superpowers` 约 248.8k stars。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[XLSX](https://orangebot.ai/s/xlsx)**  
  Excel 电子表格 Skill，用于创建、编辑、分析 `.xlsx` 文件，支持公式、格式化、数据分析和可视化。适合财务报表、运营看板、研究数据表和办公自动化。  
  标签: `Documents` `Fintech` `Data Analysis`  
  来源: OrangeBot · 热度: OrangeBot 显示 38.2k weekly installs；`anthropics/skills` 仓库约 159.2k stars。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Webapp Testing](https://orangebot.ai/s/webapp-testing)**  
  本地 Web 应用测试 Skill，使用 Playwright 在真实浏览器中打开页面、点击、截图并验证 UI。适合前端开发、SaaS 后台、营销落地页和 AIGC 工具界面的本地验收。  
  标签: `Coding` `Testing` `Frontend`  
  来源: OrangeBot · 热度: OrangeBot 显示 34.6k weekly installs；Anthropic 官方技能仓库高 star 条目。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[MCP Builder](https://skillsmp.com/zh/creators/anthropics/skills/skills-mcp-builder)**  
  MCP 服务器构建 Skill，指导 Claude Code 用 Python FastMCP 或 TypeScript MCP SDK 创建高质量 MCP 服务，把外部 API 和数据源接入 Agent。适合工具集成、企业内部系统和 AI 应用平台扩展。  
  标签: `Coding` `AI Integration` `DevOps`  
  来源: OrangeBot · 热度: OrangeBot 显示 28.4k weekly installs；SkillsMP 页面显示 157.2k stars、18.5k forks。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Vercel Composition Patterns](https://orangebot.ai/s/vercel-composition-patterns)**  
  React 组合模式 Skill，用 compound components、显式 variants 和状态提升替代 boolean prop 地狱。适合组件库设计、复杂 UI 重构和可维护前端架构。  
  标签: `Coding` `Frontend` `Architecture`  
  来源: OrangeBot · 热度: OrangeBot 显示 104.0k weekly installs、24.0k stars；Vercel 官方 agent-skills 高热度条目。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Epic Design](https://skills.cat/skills/alirezarezvani/claude-skills/epic-design)**  
  沉浸式网页视觉设计 Skill，用滚动叙事、视差深度、文字动画和 45+ 电影感交互技法构建 2.5D 网站，无需 WebGL。适合品牌落地页、产品发布页、Hero 区块和需要 Apple/Awwwards 级视觉体验的前端创作。  
  标签: `Creative` `UI/UX` `Frontend Motion`  
  来源: SkillsCat · 热度: SkillsCat 显示 21.5k token 热度；`alirezarezvani/claude-skills` 仓库约 21.5k stars。  
  安装: `npx skillscat add alirezarezvani/claude-skills/epic-design`  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Algorithmic Art](https://orangebot.ai/s/algorithmic-art)**  
  算法艺术 Skill，使用 p5.js 创建生成艺术、流场和粒子系统，支持种子随机和参数探索。适合创意编程、视觉实验和数字艺术创作。  
  标签: `Creative` `Coding` `Media Design`  
  来源: OrangeBot · 热度: OrangeBot 显示 21.0k weekly installs；`anthropics/skills` 官方创意类高可见条目。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Web Artifacts Builder](https://orangebot.ai/s/web-artifacts-builder)**  
  Web Artifact 构建 Skill，用 React、Tailwind CSS 和 shadcn/ui 构建复杂 HTML artifact。适合快速原型、交互演示和 Claude 内嵌 Web 组件开发。  
  标签: `Frontend` `UI/UX` `Prototyping`  
  来源: OrangeBot · 热度: OrangeBot 显示 20.7k weekly installs；Anthropic 官方前端 artifact 工作流。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Claude API](https://orangebot.ai/s/claude-api)**  
  Claude API 参考 Skill，覆盖模型 ID、定价、流式、工具调用、MCP、Agent、缓存和 token 计数。适合接入 Claude/Anthropic 产品的开发者，避免使用过时 API 信息。  
  标签: `Coding` `Claude API` `AI Integration`  
  来源: OrangeBot · 热度: OrangeBot 显示 7.9k weekly installs；Anthropic 官方 API 参考技能。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Firecrawl CLI](https://orangebot.ai/s/firecrawl)**  
  Firecrawl CLI Skill，为 Claude Code 提供可靠的网页抓取、搜索和浏览器自动化能力，支持 scrape、search、crawl、map 和 interact。适合调研、竞品分析、数据抓取和内容聚合。  
  标签: `Research` `Data Collection` `Browser Automation`  
  来源: OrangeBot · 热度: OrangeBot 显示 19.9k weekly installs；`firecrawl/cli` 仓库约 508 stars；2026 年主流 Agent 网页数据能力之一。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Handoff](https://skills.sh/mattpocock/skills/handoff)**  
  Matt Pocock 的会话交接 Skill，把当前 Claude Code 会话压缩成结构化 markdown，便于在新会话或其他 Agent 中继续工作。适合长任务拆分、跨 Agent 协作和上下文接近上限时的干净退出。  
  标签: `AI Agent` `Project Management` `Engineering Productivity`  
  来源: skills.sh · 热度: `mattpocock/skills` 仓库约 159.9k stars；社区高频推荐的会话管理技能。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Trail of Bits Security Skills](https://github.com/trailofbits/skills)**  
  Trail of Bits 安全 Skill 集合，覆盖 CodeQL/Semgrep 静态分析、变体分析、代码审计和漏洞检测。适合安全评审、开源维护和上线前安全加固。  
  标签: `Security` `Coding` `Compliance`  
  来源: GitHub trailofbits · 热度: `trailofbits/skills` 仓库约 6.0k stars；awesome-claude-skills 重点推荐的安全技能生态。  
  安装: `npx skills add https://github.com/trailofbits/skills -a claude-code -g`  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Claude Scientific Skills](https://github.com/K-Dense-AI/claude-scientific-skills)**  
  科学计算 Skill 合集，覆盖生物信息学、化学、医学统计、文献检索和科学数据库等专用工作流。适合科研、医疗数据分析和学术计算场景。  
  标签: `Research` `Healthcare` `Data Analysis`  
  来源: GitHub K-Dense-AI · 热度: `K-Dense-AI/claude-scientific-skills` 仓库约 30.4k stars；社区最大科学技能库之一。  
  安装: `npx skills add https://github.com/K-Dense-AI/claude-scientific-skills -a claude-code -g`  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

## 中文 Skill 专区

面向中文开发者与中文工作流的原生 Skill，覆盖文档排版、代码审查、写作润色、学术科研、金融量化、产品规划与 DevOps 等场景。

- **[Nature Reviewer](https://github.com/yuan1z0825/nature-skills/tree/main/skills/nature-reviewer)**  
  Nature 风格审稿人视角评估 Skill，生成 3 份审稿报告和 1 份交叉综合意见，支持中文触发词如「审稿人视角」「模拟审稿」「投稿前自审」。适合学术论文投稿前自审。  
  标签: `Chinese-Native` `Academic Research` `Research` `Review`  
  来源: SkillsCat · 热度: SkillsCat 显示 26.9k token 热度；`yuan1z0825/nature-skills` 仓库约 26,984 stars。  
  安装: `npx skills add https://github.com/yuan1z0825/nature-skills --skill nature-reviewer -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需审查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skills.cat/skills/yuan1z0825/nature-skills/nature-reviewer to the public GitHub source for Chinese Hub compatibility.

- **[Marp Slides Creator](https://github.com/brycewang-stanford/auto-empirical-research-skills)**  
  专业 Marp 演示文稿制作助手，支持工作空间初始化、内容分析、slides 制作、多维度审阅、中文语言规范审阅和终稿确定。适合中文技术分享、课程讲义和汇报材料。  
  标签: `Chinese-Native` `Documents` `Education` `Presentation Design`  
  来源: SkillsCat · 热度: SkillsCat 显示 2.7k token 热度；同仓库约 2,712 stars。  
  安装: `npx skills add https://github.com/brycewang-stanford/auto-empirical-research-skills --skill marp-slides-creator -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需审查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skills.cat/skills/brycewang-stanford/auto-empirical-research-skills/marp-slides-creator to the public GitHub source for Chinese Hub compatibility. Primary URL corrected from an inferred 404 path (https://github.com/brycewang-stanford/auto-empirical-research-skills/tree/main/skills/marp-slides-creator) to a verified public GitHub source.

- **[Refactor Advisor](https://github.com/laolaoshiren/claude-code-skills-zh/tree/main/skills/refactor-advisor)**  
  中文代码重构顾问 Skill，识别代码坏味道并给出可执行重构方案，覆盖过长函数、重复逻辑、命名问题和模块边界。适合老项目维护、技术债清理和 PR 前的结构优化。  
  标签: `Chinese-Native` `Coding` `Code Quality` `Refactoring`  
  来源: SkillsMP · 热度: SkillsMP 公开页可访问；`claude-code-skills-zh` 仓库约 572 stars，为中文开发者高频原创技能之一。  
  安装: `npx skills add https://github.com/laolaoshiren/claude-code-skills-zh --skill refactor-advisor -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需审查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skillsmp.com/creators/laolaoshiren/claude-code-skills-zh/skills-refactor-advisor to the public GitHub source for Chinese Hub compatibility.

- **[Perf Profiler](https://github.com/laolaoshiren/claude-code-skills-zh/tree/main/skills/perf-profiler)**  
  中文性能分析 Skill，定位慢接口、慢任务和慢页面瓶颈，并按优先级给出优化建议。适合后端 API、前端渲染和数据处理场景的性能排查。  
  标签: `Chinese-Native` `Coding` `Performance` `Debugging`  
  来源: SkillsMP · 热度: 同仓库 `claude-code-skills-zh` 约 572 stars；README 列为最受关注原创技能之一。  
  安装: `npx skills add https://github.com/laolaoshiren/claude-code-skills-zh --skill perf-profiler -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需审查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skillsmp.com/creators/laolaoshiren/claude-code-skills-zh/skills-perf-profiler to the public GitHub source for Chinese Hub compatibility.

- **[API Tester](https://github.com/laolaoshiren/claude-code-skills-zh/tree/main/skills/api-tester)**  
  中文 API 自动化测试 Skill，自动解析 OpenAPI/Swagger 规范并生成测试思路与用例草案。适合后端、全栈和集成测试场景。  
  标签: `Chinese-Native` `Coding` `Testing` `API Integration`  
  来源: SkillsMP · 热度: SkillsMP 公开页可访问；同仓库约 572 stars。  
  安装: `npx skills add https://github.com/laolaoshiren/claude-code-skills-zh --skill api-tester -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需审查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skillsmp.com/creators/laolaoshiren/claude-code-skills-zh/skills-api-tester to the public GitHub source for Chinese Hub compatibility.

- **[Error Translator](https://github.com/laolaoshiren/claude-code-skills-zh/tree/main/skills/error-translator)**  
  中文编程错误翻译 Skill，将英文报错、堆栈和日志信息转为中文解释，并给出修复步骤。适合国内开发者快速理解框架与依赖报错。  
  标签: `Chinese-Native` `Coding` `Debugging` `Developer Experience`  
  来源: SkillsMP · 热度: SkillsMP 公开页可访问；同仓库约 572 stars。  
  安装: `npx skills add https://github.com/laolaoshiren/claude-code-skills-zh --skill error-translator -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需审查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skillsmp.com/creators/laolaoshiren/claude-code-skills-zh/skills-error-translator to the public GitHub source for Chinese Hub compatibility.

- **[Security Audit](https://github.com/laolaoshiren/claude-code-skills-zh/tree/main/skills/security-audit)**  
  中文代码安全审计 Skill，扫描常见漏洞模式并输出中文修复建议，覆盖注入、敏感信息泄露、依赖风险和配置问题。适合上线前安全审查和开源项目维护。  
  标签: `Chinese-Native` `Security` `Coding` `Compliance`  
  来源: SkillsMP · 热度: SkillsMP 公开页可访问；同仓库约 572 stars。  
  安装: `npx skills add https://github.com/laolaoshiren/claude-code-skills-zh --skill security-audit -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需审查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skillsmp.com/creators/laolaoshiren/claude-code-skills-zh/skills-security-audit to the public GitHub source for Chinese Hub compatibility.

- **[Article Writing](https://github.com/xu-xiang/everything-claude-code-zh/tree/main/skills/article-writing)**  
  中文文章写作 Skill，来自 `everything-claude-code-zh` 本地化集合，用于生成结构清晰的中文长文、技术博客和资讯稿件。强调去 AI 味、可读性和段落节奏。  
  标签: `Chinese-Native` `Content` `Media Writing` `Technical Writing`  
  来源: SkillsMP · 热度: SkillsMP 公开页可访问；`everything-claude-code-zh` 仓库约 1,598 stars。  
  安装: `npx skills add https://github.com/xu-xiang/everything-claude-code-zh --skill article-writing -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需审查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skillsmp.com/creators/xu-xiang/everything-claude-code-zh/skills-article-writing to the public GitHub source for Chinese Hub compatibility.

- **[Market Research](https://github.com/xu-xiang/everything-claude-code-zh/tree/main/skills/market-research)**  
  中文市场研究 Skill，帮助 Claude Code 整理竞品、用户、行业趋势和调研结论，输出结构化中文研究报告。适合产品规划、融资材料和商业分析。  
  标签: `Chinese-Native` `Business Analysis` `Product` `Research`  
  来源: SkillsMP · 热度: SkillsMP 公开页可访问；同仓库约 1,598 stars。  
  安装: `npx skills add https://github.com/xu-xiang/everything-claude-code-zh --skill market-research -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需审查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skillsmp.com/creators/xu-xiang/everything-claude-code-zh/skills-market-research to the public GitHub source for Chinese Hub compatibility.

- **[Content Engine](https://github.com/xu-xiang/everything-claude-code-zh/tree/main/skills/content-engine)**  
  中文内容生产引擎 Skill，用于批量策划、生成和迭代营销内容、产品文案与社媒素材。适合内容团队、增长运营和品牌传播场景。  
  标签: `Chinese-Native` `Marketing` `Content` `Growth`  
  来源: SkillsMP · 热度: SkillsMP 公开页可访问；同仓库约 1,598 stars。  
  安装: `npx skills add https://github.com/xu-xiang/everything-claude-code-zh --skill content-engine -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需审查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skillsmp.com/creators/xu-xiang/everything-claude-code-zh/skills-content-engine to the public GitHub source for Chinese Hub compatibility.

- **[Frontend Slides](https://github.com/xu-xiang/everything-claude-code-zh/tree/main/skills/frontend-slides)**  
  中文本地化 HTML 演示文稿 Skill，支持从零构建动画幻灯片、PPT 转 Web 演示和视口自适应规则。适合技术分享、产品发布和中文路演场景。  
  标签: `Chinese-Native` `Presentation Design` `Frontend` `Content Creation`  
  来源: SkillsMP · 热度: SkillsMP 公开页可访问；同仓库约 1,598 stars；源自 Anthropic 黑客松获胜者配置的 zh-CN 本地化版本。  
  安装: `npx skills add https://github.com/xu-xiang/everything-claude-code-zh --skill frontend-slides -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需审查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skillsmp.com/creators/xu-xiang/everything-claude-code-zh/skills-frontend-slides to the public GitHub source for Chinese Hub compatibility.

- **[Commit ZH](https://github.com/BlackHole1/bh-skills)**  
  中文 Git 提交 Skill，生成 Conventional Commits 英文标题 + 中文正文的 commit message，并自动处理暂存与受保护分支。适合国内团队统一提交规范。  
  标签: `Chinese-Native` `Coding` `DevOps` `Engineering Standards`  
  来源: SkillsMP · 热度: SkillsMP 公开页可访问；SkillsMP 中文 Claude Code 检索条目，支持 `/commit-zh` 显式调用。  
  安装: `npx skills add https://github.com/blackhole1/bh-skills --skill commit-zh -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需审查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skillsmp.com/creators/blackhole1/bh-skills/commit-zh to the public GitHub source for Chinese Hub compatibility. Primary URL corrected from an inferred 404 path (https://github.com/blackhole1/bh-skills/tree/main/skills/commit-zh) to a verified public GitHub source.

- **[Create PR ZH](https://github.com/BlackHole1/bh-skills)**  
  中文 PR 创建 Skill，为当前分支生成英文 Conventional Commits 标题和全中文 Markdown 正文，支持更新已有 PR。适合中文团队协作与开源贡献。  
  标签: `Chinese-Native` `Coding` `Open Source` `DevOps`  
  来源: SkillsMP · 热度: SkillsMP 公开页可访问；与 Commit ZH 配套，形成中文 Git 工作流闭环。  
  安装: `npx skills add https://github.com/blackhole1/bh-skills --skill create-pr-zh -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需审查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skillsmp.com/creators/blackhole1/bh-skills/create-pr-zh to the public GitHub source for Chinese Hub compatibility. Primary URL corrected from an inferred 404 path (https://github.com/blackhole1/bh-skills/tree/main/skills/create-pr-zh) to a verified public GitHub source.

- **[Novel Claude AI](https://github.com/leenbj/novel-creator-skill)**  
  中文长篇小说全流程创作 Skill，覆盖脑洞引导、知识图谱、大纲管理、分镜写作、质量门禁、跨 Agent 审核和风格校准。适合网文、长篇故事和 IP 世界观构建。  
  标签: `Chinese-Native` `Content` `Creative Writing` `AIGC Writing`  
  来源: GitHub leenbj · 热度: `leenbj/novel-creator-skill` 仓库约 492 stars；SkillsMP 检索显示为中文小说创作高热度条目。  
  安装: `npx skills add https://github.com/leenbj/novel-creator-skill -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需审查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。

- **[WeChat Article Skills](https://github.com/aiworkskills/wechat-article-skills)**  
  微信公众号 AI 运营 Skill 合集，覆盖选题、写稿、审稿、排版、配图和发布全流程，文档与触发词以中文为主。支持 Claude Code、Cursor 和 Claude Code。  
  标签: `Chinese-Native` `Marketing` `Social Media` `Content Creation`  
  来源: GitHub aiworkskills · 热度: `aiworkskills/wechat-article-skills` 仓库约 334 stars；`claude-code-skills-zh` 社区列表重点收录。  
  安装: `npx skills add https://github.com/aiworkskills/wechat-article-skills --skill wechat-article-skills -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需审查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。

- **[Nature Paper to Patent](https://github.com/yuan1z0825/nature-skills/tree/main/skills/nature-paper-to-patent)**  
  将科学论文、技术报告、源码和图表转化为有据可查的中文发明专利草稿，输出权利要求书、说明书、摘要等 DOCX 文件。适合科研成果转化和知识产权布局。  
  标签: `Chinese-Native` `Academic Research` `IP` `Enterprise`  
  来源: SkillsCat · 热度: SkillsCat 显示 26.9k token 热度；同仓库约 26,984 stars。  
  安装: `npx skills add https://github.com/yuan1z0825/nature-skills --skill nature-paper-to-patent -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需审查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skills.cat/skills/yuan1z0825/nature-skills/nature-paper-to-patent to the public GitHub source for Chinese Hub compatibility.

- **[OpenClaw Medical Skills](https://github.com/FreedomIntelligence/OpenClaw-Medical-Skills)**  
  OpenClaw 医疗 Skill 库的中文适配版，覆盖生物医学、临床文本、基因组学、药物发现、临床试验、医学影像和公共卫生等工作流。预装前需严格合规审查。  
  标签: `Chinese-Native` `Healthcare` `AI Applications` `Research`  
  来源: SkillsCat · 热度: SkillsCat 显示 26.6k token 热度；医疗垂直领域中文 Skill 高可见条目。  
  安装: `npx skills add https://github.com/yuan1z0825/nature-skills --skill openclaw-medical-skills -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需审查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skills.cat/skills/yuan1z0825/nature-skills/openclaw-medical-skills to the public GitHub source for Chinese Hub compatibility. Primary URL corrected from an inferred 404 path (https://github.com/yuan1z0825/nature-skills/tree/main/skills/openclaw-medical-skills) to a verified public GitHub source.

- **[Academic Paper](https://github.com/Imbad0202/academic-research-skills)**  
  12-Agent 学术论文写作流水线 Skill，支持 10 种模式（全文/大纲/修订/摘要/文献综述/格式转换等）、6 种论文类型、5 种引用格式和中英双语摘要。触发词含「写论文」「學術論文」「審查意見」。  
  标签: `Chinese-Native` `Academic Research` `Education` `Documents`  
  来源: Skills Directory · 热度: Skills Directory 公开页可访问，安全评分 A（100/100）。  
  注意: 中文原生 Skill；预装前仍需审查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://www.skillsdirectory.com/skills/imbad0202-academic-paper to the public GitHub source for Chinese Hub compatibility. Primary URL corrected from an inferred 404 path (https://github.com/imbad0202/academic-paper) to a verified public GitHub source.

- **[Create Skill File](https://github.com/Microck/ordinary-claude-skills)**  
  中文 Claude Agent Skill 编写规范 Skill，指导创建结构清晰、易于发现和执行的 `SKILL.md`，覆盖命名、frontmatter、触发词、目录组织和质量检查清单。适合团队沉淀 Claude Code 工作流。  
  标签: `Chinese-Native` `AI Agent` `Tooling` `Knowledge Engineering`  
  来源: Skills Directory · 热度: Skills Directory 公开页可访问，安全评分 A（100/100）；正文以中文编写规范为主。  
  注意: 中文原生 Skill；预装前仍需审查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://www.skillsdirectory.com/skills/microck-create-skill-file to the public GitHub source for Chinese Hub compatibility. Primary URL corrected from an inferred 404 path (https://github.com/microck/awesome-claude-skills/tree/main/skills/create-skill-file) to a verified public GitHub source.

- **[Mystery Novel Conventions](https://github.com/Microck/ordinary-claude-skills)**  
  中文悬疑推理小说创作规范 Skill，提供类型规范、线索布置、公平游戏原则和结构模板。触发词含「悬疑」「侦探」「犯罪」「悬念叙事」。适合创意写作和类型小说策划。  
  标签: `Chinese-Native` `Content` `Creative Writing` `Media`  
  来源: Skills Directory · 热度: Skills Directory 公开页可访问，安全评分 A（100/100）。  
  注意: 中文原生 Skill；预装前仍需审查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://www.skillsdirectory.com/skills/microck-mystery-novel-conventions to the public GitHub source for Chinese Hub compatibility. Primary URL corrected from an inferred 404 path (https://github.com/microck/awesome-claude-skills/tree/main/skills/mystery-novel-conventions) to a verified public GitHub source.

## 全部 Skill

### Agent 工具链

帮助 Claude Code 查找、组合或创建其他 Skill 的基础能力。

- **[Handoff](https://skills.sh/mattpocock/skills/handoff)**  
  Matt Pocock 的会话交接 Skill，把当前 Claude Code 会话压缩成结构化 markdown，便于在新会话或其他 Agent 中继续工作。适合长任务拆分、跨 Agent 协作和上下文接近上限时的干净退出。  
  标签: `AI Agent` `Project Management` `Engineering Productivity`  
  来源: skills.sh · 热度: `mattpocock/skills` 仓库约 159.9k stars；社区高频推荐的会话管理技能。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Context Mode](https://github.com/mksglu/context-mode)**  
  Context Mode 会话恢复 Skill，过滤 shell 输出噪声并在 Claude 重置后恢复会话状态。适合长时运行任务、复杂调试和容易丢上下文的 Agent 会话。  
  标签: `AI Agent` `Debugging` `Engineering Productivity`  
  来源: GitHub mksglu · 热度: `mksglu/context-mode` 仓库约 18.7k stars；2026 年社区高频推荐的会话稳定性插件。  
  安装: `npx skills add https://github.com/mksglu/context-mode -a claude-code -g`  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

### 编程与前端

前端、UI、部署、仓库理解和工程工作流相关 Skill。

- **[Using Superpowers](https://orangebot.ai/s/using-superpowers)**  
  Superpowers 框架的核心引导 Skill，教 Claude Code 在任务中优先识别、调用并遵循 Superpowers 技能链。它是 obra/superpowers 生态的入口能力，能把单次对话升级为「头脑风暴 → 写计划 → 子代理执行 → TDD → 代码审查」的完整工程流程。  
  标签: `AI Agent` `Engineering Collaboration` `Tooling`  
  来源: OrangeBot · 热度: OrangeBot 显示 39.1k weekly installs；`obra/superpowers` 仓库约 248.8k stars。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Subagent-Driven Development](https://orangebot.ai/s/subagent-driven-development)**  
  子代理驱动开发 Skill，指导 Claude Code 把大任务拆给子代理并行处理，并汇总结果。适合大型重构、多模块功能和需要隔离上下文的复杂工程任务。  
  标签: `AI Agent` `Coding` `Architecture`  
  来源: OrangeBot · 热度: OrangeBot 显示 29.3k weekly installs；Superpowers 多代理编排能力中的核心技能。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Using Git Worktrees](https://orangebot.ai/s/using-git-worktrees)**  
  Git Worktree Skill，指导 Claude Code 用 worktree 并行开发多个分支或功能，减少上下文切换成本。适合并行修复、功能开发和大型发布准备。  
  标签: `Coding` `DevOps` `Engineering Productivity`  
  来源: OrangeBot · 热度: OrangeBot 显示 25.6k weekly installs；Superpowers 并行开发基础能力。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Dispatching Parallel Agents](https://orangebot.ai/s/dispatching-parallel-agents)**  
  并行代理调度 Skill，用于把独立子任务分发给多个 Agent 并协调结果汇总。适合大规模代码库分析、批量重构和可并行验证的工程任务。  
  标签: `AI Agent` `Coding` `Automation`  
  来源: OrangeBot · 热度: OrangeBot 显示 25.4k weekly installs；Superpowers 多代理调度技能。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Finishing a Development Branch](https://orangebot.ai/s/finishing-a-development-branch)**  
  开发分支收尾 Skill，指导 Claude Code 在功能完成后整理变更、运行验证、准备合并并处理遗留问题。适合 feature branch 工作流和发布前收尾。  
  标签: `Coding` `DevOps` `Team Collaboration`  
  来源: OrangeBot · 热度: OrangeBot 显示 23.6k weekly installs；Superpowers 分支闭环技能。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Vercel React Native Skills](https://orangebot.ai/s/vercel-react-native-skills)**  
  React Native / Expo 最佳实践 Skill，覆盖列表性能、动画、导航、UI 模式、状态管理和 monorepo 结构。适合移动应用、跨端产品和工具类 App 开发。  
  标签: `Mobile Development` `Frontend` `Performance`  
  来源: OrangeBot · 热度: OrangeBot 显示 73.4k weekly installs、24.0k stars。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Andrej Karpathy Guidelines](https://github.com/multica-ai/andrej-karpathy-skills)**  
  Andrej Karpathy 行为准则 Skill，把「先思考再编码、保持简单、做外科手术式修改、目标驱动执行」四条原则编码为 Claude Code 工作流。适合抑制 Agent 过度工程化和无关改动。  
  标签: `Coding` `AI Agent` `Engineering Standards`  
  来源: GitHub multica-ai · 热度: `multica-ai/andrej-karpathy-skills` 仓库约 189.1k stars；2026 年增长最快的 AI 编码行为规范仓库之一。  
  安装: `npx skills add https://github.com/multica-ai/andrej-karpathy-skills -a claude-code -g`  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Get Shit Done](https://github.com/gsd-build/get-shit-done)**  
  GSD 规范驱动开发 Skill，提供轻量元提示、上下文工程和多阶段 spec-driven 工作流。适合中大型功能、跨文件重构和新项目启动前的结构化推进。  
  标签: `Project Management` `Coding` `Product`  
  来源: GitHub gsd-build · 热度: `gsd-build/get-shit-done` 仓库约 64.7k stars；awesome-claude-skills 重点收录项目。  
  安装: `npx skills add https://github.com/gsd-build/get-shit-done -a claude-code -g`  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Caveman](https://skills.sh/juliusbrussee/caveman)**  
  Caveman Token 压缩 Skill，剥离叙述性废话，保留全部技术事实和代码块，平均减少约 65% 输出 token。适合长会话、高成本模型和多轮工程协作。  
  标签: `AI Agent` `Engineering Productivity` `Cost Optimization`  
  来源: skills.sh · 热度: `JuliusBrussee/caveman` 仓库约 86.3k stars；跨 Claude Code、Claude Code、Cursor 等 30+ Agent 可用。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Herdr](https://skills.cat/skills/ogulcancelik/herdr)**  
  Herdr 终端多路复用器控制 Skill，让 Claude Code 在 herdr 环境中创建 workspace/tab/pane、启动子 Agent、读取输出并等待状态变化。适合多 Agent 并行开发、日志观察和终端原生协作。  
  标签: `AI Agent` `DevOps` `Automation`  
  来源: SkillsCat · 热度: SkillsCat 显示 13.0k token 热度；`ogulcancelik/herdr` 仓库约 13.6k stars。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

### 艺术创作与媒体

覆盖图片、音频、视频、营销视觉和媒体生产的创作类 Skill。

- **[Executing Plans](https://orangebot.ai/s/executing-plans)**  
  计划执行 Skill，用于把已确认的实施计划拆成可执行步骤并逐条推进，强调证据收集和阶段验收。与 Writing Plans 搭配，覆盖从设计到落地的后半段流程。  
  标签: `Project Management` `Coding` `Product`  
  来源: OrangeBot · 热度: OrangeBot 显示 33.7k weekly installs；Superpowers 核心工作流技能之一。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Infsh CLI](https://orangebot.ai/s/infsh-cli)**  
  inference.sh CLI Skill，通过命令行调用 150+ AI 模型完成图片、视频、文本生成和自动化任务。适合需要统一接入多模型的 AIGC 工作流和云端推理场景。  
  标签: `AIGC` `AI Integration` `Automation`  
  来源: OrangeBot · 热度: OrangeBot 显示 108.5k weekly installs；`inferen-sh/skills` 仓库约 591 stars。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Agent Tools](https://orangebot.ai/s/agent-tools)**  
  Agent 工具集 Skill，整合 inference.sh 生态中的图片、视频、文本和自动化能力，让 Claude Code 以统一 CLI 方式调度多模型任务。适合内容生产、运营自动化和多媒体生成流水线。  
  标签: `AIGC` `Automation` `AI Agent`  
  来源: OrangeBot · 热度: OrangeBot 显示 109.1k weekly installs、235 stars。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Epic Design](https://skills.cat/skills/alirezarezvani/claude-skills/epic-design)**  
  沉浸式网页视觉设计 Skill，用滚动叙事、视差深度、文字动画和 45+ 电影感交互技法构建 2.5D 网站，无需 WebGL。适合品牌落地页、产品发布页、Hero 区块和需要 Apple/Awwwards 级视觉体验的前端创作。  
  标签: `Creative` `UI/UX` `Frontend Motion`  
  来源: SkillsCat · 热度: SkillsCat 显示 21.5k token 热度；`alirezarezvani/claude-skills` 仓库约 21.5k stars。  
  安装: `npx skillscat add alirezarezvani/claude-skills/epic-design`  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[P Image](https://orangebot.ai/s/p-image)**  
  P-Image 优化图片模型 Skill，通过 inference.sh CLI 生成和编辑图像。适合需要高性价比图片生成的运营、设计和内容团队。  
  标签: `Creative` `AIGC` `Media`  
  来源: OrangeBot · 热度: OrangeBot 显示 108.5k weekly installs、235 stars。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[ElevenLabs TTS](https://orangebot.ai/s/elevenlabs-tts)**  
  ElevenLabs 文本转语音 Skill，支持 22+ 音色和 32 种语言，适合旁白、课程配音、广告音频和多媒体内容生产。  
  标签: `Audio` `Media` `Education`  
  来源: OrangeBot · 热度: OrangeBot 显示 51.9k weekly installs、235 stars。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Algorithmic Art](https://orangebot.ai/s/algorithmic-art)**  
  算法艺术 Skill，使用 p5.js 创建生成艺术、流场和粒子系统，支持种子随机和参数探索。适合创意编程、视觉实验和数字艺术创作。  
  标签: `Creative` `Coding` `Media Design`  
  来源: OrangeBot · 热度: OrangeBot 显示 21.0k weekly installs；`anthropics/skills` 官方创意类高可见条目。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Web Artifacts Builder](https://orangebot.ai/s/web-artifacts-builder)**  
  Web Artifact 构建 Skill，用 React、Tailwind CSS 和 shadcn/ui 构建复杂 HTML artifact。适合快速原型、交互演示和 Claude 内嵌 Web 组件开发。  
  标签: `Frontend` `UI/UX` `Prototyping`  
  来源: OrangeBot · 热度: OrangeBot 显示 20.7k weekly installs；Anthropic 官方前端 artifact 工作流。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Theme Factory](https://orangebot.ai/s/theme-factory)**  
  主题工厂 Skill，为 artifact、页面和演示材料生成统一主题、配色和排版方案。适合品牌页面、产品原型和内容展示的一致性设计。  
  标签: `Design` `Frontend` `Brand`  
  来源: OrangeBot · 热度: OrangeBot 显示 20.1k weekly installs；Anthropic 官方设计主题技能。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Brand Guidelines](https://orangebot.ai/s/brand-guidelines)**  
  品牌规范 Skill，应用 Anthropic 官方品牌色、字体和视觉规范到各类 artifact。适合需要统一视觉语言的企业内容和设计交付。  
  标签: `Brand` `Design` `Media`  
  来源: OrangeBot · 热度: OrangeBot 显示 19.0k weekly installs；Anthropic 官方品牌风格技能。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Slack GIF Creator](https://orangebot.ai/s/slack-gif-creator)**  
  Slack GIF 制作 Skill，生成适配 Slack 大小限制的动图。适合团队沟通、产品发布氛围和活动运营素材。  
  标签: `Media` `Team Collaboration` `Content Creation`  
  来源: OrangeBot · 热度: OrangeBot 显示 16.1k weekly installs；Anthropic 官方轻量媒体技能。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Grill Me](https://orangebot.ai/s/grill-me)**  
  Matt Pocock 的计划质询 Skill，在写代码前对用户方案进行逐条追问，澄清假设、依赖和决策分支，并给出推荐答案推动会话前进。适合复杂功能设计、重构规划和产品方案确认。  
  标签: `Product` `Project Management` `Coding`  
  来源: OrangeBot · 热度: OrangeBot 显示 10.8k weekly installs；`mattpocock/skills` 仓库约 159.9k stars。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

### 浏览器自动化与测试

用于浏览器控制、截图、UI 检查和交互验证的 Skill。

- **[Test-Driven Development](https://orangebot.ai/s/test-driven-development)**  
  测试驱动开发 Skill，指导 Claude Code 在实现功能前先写失败测试、再写最小实现、最后重构。适合后端、前端、库开发和需要可回归验证的复杂改动。  
  标签: `Coding` `Testing` `Quality Assurance`  
  来源: OrangeBot · 热度: OrangeBot 显示 35.6k weekly installs；来源 `obra/superpowers` 约 248.8k stars。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Webapp Testing](https://orangebot.ai/s/webapp-testing)**  
  本地 Web 应用测试 Skill，使用 Playwright 在真实浏览器中打开页面、点击、截图并验证 UI。适合前端开发、SaaS 后台、营销落地页和 AIGC 工具界面的本地验收。  
  标签: `Coding` `Testing` `Frontend`  
  来源: OrangeBot · 热度: OrangeBot 显示 34.6k weekly installs；Anthropic 官方技能仓库高 star 条目。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Verification Before Completion](https://orangebot.ai/s/verification-before-completion)**  
  完成前验证 Skill，要求 Claude Code 在宣称任务完成前收集证据、运行检查并确认结果。适合减少「看起来完成但实际未验证」的常见 Agent 失误。  
  标签: `Testing` `Coding` `Quality Assurance`  
  来源: OrangeBot · 热度: OrangeBot 显示 27.4k weekly installs；Superpowers 质量门禁技能。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Unity MCP Orchestrator](https://skills.cat/skills/coplaydev/unity-mcp/unity-mcp-orchestrator)**  
  Unity MCP 编排 Skill，通过 MCP 工具和资源控制 Unity Editor，支持创建/修改 GameObject、编辑脚本、管理场景和运行测试。适合游戏开发、3D 交互原型和 Unity 自动化。  
  标签: `Game Development` `3D Media` `Automation`  
  来源: SkillsCat · 热度: SkillsCat 显示 12.2k token 热度；`CoplayDev/unity-mcp` 仓库约 12.2k stars。  
  安装: `npx skillscat add coplaydev/unity-mcp/unity-mcp-orchestrator`  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

### 文档与演示

用于 PDF、幻灯片、报告、提案和结构化文档的 Skill。

- **[Requesting Code Review](https://orangebot.ai/s/requesting-code-review)**  
  代码审查请求 Skill，帮助 Claude Code 在提交 PR 前整理变更摘要、风险点、测试覆盖和审查重点。适合团队协作、开源维护和高质量交付流程。  
  标签: `Coding` `Code Review` `Open Source`  
  来源: OrangeBot · 热度: OrangeBot 显示 34.0k weekly installs；Superpowers 工程协作技能链中的高频环节。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Receiving Code Review](https://orangebot.ai/s/receiving-code-review)**  
  接收代码审查 Skill，帮助 Claude Code 逐条理解审查意见、判断合理性、修改代码并生成回应说明。适合 PR 往返、团队评审和开源协作。  
  标签: `Coding` `Code Review` `Team Collaboration`  
  来源: OrangeBot · 热度: OrangeBot 显示 27.2k weekly installs；与 Requesting Code Review 形成完整审查闭环。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Vercel Composition Patterns](https://orangebot.ai/s/vercel-composition-patterns)**  
  React 组合模式 Skill，用 compound components、显式 variants 和状态提升替代 boolean prop 地狱。适合组件库设计、复杂 UI 重构和可维护前端架构。  
  标签: `Coding` `Frontend` `Architecture`  
  来源: OrangeBot · 热度: OrangeBot 显示 104.0k weekly installs、24.0k stars；Vercel 官方 agent-skills 高热度条目。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Frontend Slides](https://orangebot.ai/s/frontend-slides)**  
  前端演示文稿 Skill，支持从零构建动画丰富的 HTML 幻灯片、将 PowerPoint 转为 Web 演示，或增强现有 deck 的布局与动效。强调单视口无滚动、键盘/触控导航和 prefers-reduced-motion 可访问性，适合技术分享、产品发布和创意展示。  
  标签: `Creative` `Presentation Design` `Frontend`  
  来源: OrangeBot · 热度: OrangeBot 公开页可访问；`zarazhangrui/frontend-slides` 仓库约 24.8k stars。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Internal Comms](https://orangebot.ai/s/internal-comms)**  
  内部沟通 Skill，用于撰写状态报告、领导层更新、项目周报、FAQ 和事件通报。适合企业协作、产品团队和运营沟通。  
  标签: `Enterprise` `Content` `Team Collaboration`  
  来源: OrangeBot · 热度: OrangeBot 显示 17.1k weekly installs；Anthropic 官方内部沟通模板技能。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

### 数据与可视化

用于图表、可视化说明、数据分析和数据叙事的 Skill。

- **[Remotion Render](https://orangebot.ai/s/remotion-render)**  
  Remotion 渲染 Skill，把 React/Remotion 组件代码渲染为视频文件，支持 CLI 和 Python SDK。适合程序化视频、产品演示和数据可视化短片。  
  标签: `Video` `Coding` `AIGC Production`  
  来源: OrangeBot · 热度: OrangeBot 显示 109.1k weekly installs、235 stars。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Doc Coauthoring](https://orangebot.ai/s/doc-coauthoring)**  
  文档共创 Skill，指导 Claude Code 与用户协作撰写长文档、技术方案、研究报告和产品说明。适合知识工作、咨询交付和复杂文档写作。  
  标签: `Documents` `Knowledge Management` `Enterprise`  
  来源: OrangeBot · 热度: OrangeBot 显示 20.2k weekly installs；Anthropic 官方文档协作技能。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Firecrawl CLI](https://orangebot.ai/s/firecrawl)**  
  Firecrawl CLI Skill，为 Claude Code 提供可靠的网页抓取、搜索和浏览器自动化能力，支持 scrape、search、crawl、map 和 interact。适合调研、竞品分析、数据抓取和内容聚合。  
  标签: `Research` `Data Collection` `Browser Automation`  
  来源: OrangeBot · 热度: OrangeBot 显示 19.9k weekly installs；`firecrawl/cli` 仓库约 508 stars；2026 年主流 Agent 网页数据能力之一。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

### 营销与增长

用于 SEO、文案、发布素材、活动和增长工作流的 Skill。

- **[Twitter Automation](https://orangebot.ai/s/twitter-automation)**  
  X（Twitter）自动化 Skill，支持发帖、点赞、私信和 AI 媒体内容发布。适合社媒运营、品牌增长和内容分发自动化。  
  标签: `Marketing` `Social Media` `Automation`  
  来源: OrangeBot · 热度: OrangeBot 显示 109.3k weekly installs、235 stars。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

### 行业能力与合规

医疗、可访问性、安全、本地化和其他行业垂直 Skill。

- **[XLSX](https://orangebot.ai/s/xlsx)**  
  Excel 电子表格 Skill，用于创建、编辑、分析 `.xlsx` 文件，支持公式、格式化、数据分析和可视化。适合财务报表、运营看板、研究数据表和办公自动化。  
  标签: `Documents` `Fintech` `Data Analysis`  
  来源: OrangeBot · 热度: OrangeBot 显示 38.2k weekly installs；`anthropics/skills` 仓库约 159.2k stars。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[MCP Builder](https://skillsmp.com/zh/creators/anthropics/skills/skills-mcp-builder)**  
  MCP 服务器构建 Skill，指导 Claude Code 用 Python FastMCP 或 TypeScript MCP SDK 创建高质量 MCP 服务，把外部 API 和数据源接入 Agent。适合工具集成、企业内部系统和 AI 应用平台扩展。  
  标签: `Coding` `AI Integration` `DevOps`  
  来源: OrangeBot · 热度: OrangeBot 显示 28.4k weekly installs；SkillsMP 页面显示 157.2k stars、18.5k forks。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Writing Skills](https://orangebot.ai/s/writing-skills)**  
  Skill 写作 Skill，教 Claude Code 如何编写、迭代和优化 `SKILL.md`，包括触发条件、示例、脚本边界和安全注意事项。适合团队沉淀工作流和构建自定义技能库。  
  标签: `AI Agent` `Knowledge Engineering` `Tooling`  
  来源: OrangeBot · 热度: OrangeBot 显示 26.5k weekly installs；Superpowers 元技能能力。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Azure AI](https://orangebot.ai/s/azure-ai)**  
  Azure AI 服务集成 Skill，覆盖 AI Search、Speech、OpenAI 和多语言 SDK，支持搜索、语音转写、语音合成和语义检索。适合企业 AI 应用、知识库和语音产品。  
  标签: `Cloud` `AI/ML` `Enterprise`  
  来源: OrangeBot · 热度: OrangeBot 显示 103.7k weekly installs、163 stars；Microsoft 官方 Azure 技能生态。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Azure Deploy](https://orangebot.ai/s/azure-deploy)**  
  Azure 部署 Skill，使用 azd 和 Terraform 执行部署，并带错误恢复与部署后验证。适合云原生应用、企业系统和全球化服务发布。  
  标签: `DevOps` `Cloud` `Coding`  
  来源: OrangeBot · 热度: OrangeBot 显示 103.3k weekly installs、163 stars。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Azure Diagnostics](https://orangebot.ai/s/azure-diagnostics)**  
  Azure 诊断 Skill，用于排查 Container Apps、Function Apps 和 AKS 问题，结合 MCP 工具做 AI 辅助诊断。适合生产运维、SRE 和云故障排查。  
  标签: `DevOps` `Observability` `Cloud`  
  来源: OrangeBot · 热度: OrangeBot 显示 103.2k weekly installs、163 stars。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Azure Observability](https://orangebot.ai/s/azure-observability)**  
  Azure 可观测性 Skill，访问 Azure Monitor 指标、Application Insights APM 和 Log Analytics KQL 查询。适合监控告警、性能分析和线上问题定位。  
  标签: `Observability` `DevOps` `Enterprise`  
  来源: OrangeBot · 热度: OrangeBot 显示 102.2k weekly installs、163 stars。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Claude API](https://orangebot.ai/s/claude-api)**  
  Claude API 参考 Skill，覆盖模型 ID、定价、流式、工具调用、MCP、Agent、缓存和 token 计数。适合接入 Claude/Anthropic 产品的开发者，避免使用过时 API 信息。  
  标签: `Coding` `Claude API` `AI Integration`  
  来源: OrangeBot · 热度: OrangeBot 显示 7.9k weekly installs；Anthropic 官方 API 参考技能。  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[a11y-audit](https://skills.cat/skills/alirezarezvani/claude-skills/a11y-audit)**  
  无障碍审计 Skill，扫描并修复 WCAG 2.2 Level A/AA 违规项，支持 React、Next.js、Vue、Angular、Svelte 和原生 HTML，并可生成合规报告。适合前端上线前审查和 CI/CD 无障碍门禁。  
  标签: `Frontend` `Compliance` `UX`  
  来源: SkillsCat · 热度: SkillsCat 显示 21.5k token 热度；`alirezarezvani/claude-skills` 仓库约 21.5k stars。  
  安装: `npx skillscat add alirezarezvani/claude-skills/a11y-audit`  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Trail of Bits Security Skills](https://github.com/trailofbits/skills)**  
  Trail of Bits 安全 Skill 集合，覆盖 CodeQL/Semgrep 静态分析、变体分析、代码审计和漏洞检测。适合安全评审、开源维护和上线前安全加固。  
  标签: `Security` `Coding` `Compliance`  
  来源: GitHub trailofbits · 热度: `trailofbits/skills` 仓库约 6.0k stars；awesome-claude-skills 重点推荐的安全技能生态。  
  安装: `npx skills add https://github.com/trailofbits/skills -a claude-code -g`  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

- **[Claude Scientific Skills](https://github.com/K-Dense-AI/claude-scientific-skills)**  
  科学计算 Skill 合集，覆盖生物信息学、化学、医学统计、文献检索和科学数据库等专用工作流。适合科研、医疗数据分析和学术计算场景。  
  标签: `Research` `Healthcare` `Data Analysis`  
  来源: GitHub K-Dense-AI · 热度: `K-Dense-AI/claude-scientific-skills` 仓库约 30.4k stars；社区最大科学技能库之一。  
  安装: `npx skills add https://github.com/K-Dense-AI/claude-scientific-skills -a claude-code -g`  
  注意: 预装前需审查 SKILL.md、许可证、外部 API Key、网络访问、命令执行和文件写入权限。

## 自定义 Skill 指南

- **[自定义 Skill 指南 →](GUIDE_zh.md)** — 学习如何创建、改编并安装你自己的 Claude Code Skill。

## 如何贡献

- 通过 [Submit a Skill](https://github.com/flaqai/awesome_claude_code_skills/issues/new?template=submit-skill.yml) Issue 提交，请提供可访问链接、简短简介、分类、来源平台和热度依据。
- 中文原生 Skill 请使用 [Submit a Chinese-Native Skill](https://github.com/flaqai/awesome_claude_code_skills/issues/new?template=submit-chinese-skill.yml) 专用模板。
- 如果 Skill 需要 API Key、浏览器控制、命令执行，或涉及医疗/金融/法律等敏感场景，请明确标注。

## 收录标准

- 链接必须可访问，不能是 legacy 错误页。
- Skill 应该对 Claude Code 有用，或容易改造成 Claude Code 工作流。
- 条目需要有清晰用途和来源平台。
- 优先收录高使用量、高下载量、官方精选或高 stars 条目。
- 高风险领域和外部服务依赖必须明确标注。

## 许可证

本仓库遵循仓库许可证发布。Skill 名称和链接内容归各自所有者所有。

## 致谢

感谢各类 Skill 目录、开源维护者和 Claude Code 社区，让可复用 Agent 工作流更容易被发现。

## 推荐的开源项目

- [flaqai/Awesome_SEO_Writing_Skill](https://github.com/flaqai/Awesome_SEO_Writing_Skill)
- [flaqai/awesome_claude_code_skills](https://github.com/flaqai/awesome_claude_code_skills)
- [flaqai/awesome_codex_skills](https://github.com/flaqai/awesome_codex_skills)
- [flaqai/flaq-saas-template](https://github.com/flaqai/flaq-saas-template)

---

> 本文档由 `data/skills.json` 生成。请编辑数据文件后运行 `npm run generate:all`。
