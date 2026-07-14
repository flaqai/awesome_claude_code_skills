# Awesome Claude Code Skills

> 由 [Flaq.ai](https://flaq.ai) 維護 — AI 原生創作平台，提供圖像、影片和對話生成服務。

[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)
[![GitHub stars](https://img.shields.io/github/stars/flaqai/awesome_claude_code_skills?style=social)](https://github.com/flaqai/awesome_claude_code_skills)
[![Submit Skills via Issues](https://img.shields.io/badge/Submit%20Skills-via%20Issues-brightgreen.svg)](https://github.com/flaqai/awesome_claude_code_skills/issues/new?template=submit-skill.yml)
[![提交中文 Skill](https://img.shields.io/badge/%E6%8F%90%E4%BA%A4%E4%B8%AD%E6%96%87%20Skill-via%20Issues-orange.svg)](https://github.com/flaqai/awesome_claude_code_skills/issues/new?template=submit-chinese-skill.yml)

> 精選、多語言、按場景分類的 Claude Code Skill 合集，幫助使用者快速找到適合創作、程式開發、自動化、文件與產業工作流的 Skill。

> Skill 來自公開目錄和開源倉庫，僅用於探索和學習。如果連結失效或需要移除，請提交 issue。

> 面向中文開發者：參見 [中文 Skill 專區](#中文-skill-專區)

> **[自訂 Skill 指南 →](GUIDE_tw.md)** 學習如何建立、改編並安裝你自己的 Claude Code Skill。

---

[![English](https://img.shields.io/badge/English-View-lightgrey)](README.md) [![简体中文](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-View-lightgrey)](README_zh.md) [![繁體中文](https://img.shields.io/badge/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-%E7%9B%AE%E5%89%8D-brightgreen)](README_tw.md) [![日本語](https://img.shields.io/badge/%E6%97%A5%E6%9C%AC%E8%AA%9E-View-lightgrey)](README_ja.md) [![한국어](https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-View-lightgrey)](README_ko.md) [![ไทย](https://img.shields.io/badge/%E0%B9%84%E0%B8%97%E0%B8%A2-View-lightgrey)](README_th.md) [![Tiếng Việt](https://img.shields.io/badge/Ti%E1%BA%BFng%20Vi%E1%BB%87t-View-lightgrey)](README_vi.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-View-lightgrey)](README_id.md) [![Español](https://img.shields.io/badge/Espa%C3%B1ol-View-lightgrey)](README_es.md) [![Français](https://img.shields.io/badge/Fran%C3%A7ais-View-lightgrey)](README_fr.md) [![Deutsch](https://img.shields.io/badge/Deutsch-View-lightgrey)](README_de.md) [![Italiano](https://img.shields.io/badge/Italiano-View-lightgrey)](README_it.md) [![Português](https://img.shields.io/badge/Portugu%C3%AAs-View-lightgrey)](README_pt.md) [![Русский](https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-View-lightgrey)](README_ru.md) [![العربية](https://img.shields.io/badge/%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-View-lightgrey)](README_ar.md)

---

## 目錄

- [為什麼做這個列表](#為什麼做這個列表)
- [按分類瀏覽](#按分類瀏覽)
- [統計](#統計)
- [精選 Skill](#精選-skill)
- [中文 Skill 專區](#中文-skill-專區)
- [全部 Skill](#全部-skill)
- [自訂 Skill 指南](#自訂-skill-指南)
- [如何貢獻](#如何貢獻)
- [收錄標準](#收錄標準)
- [授權](#授權)
- [致謝](#致謝)
- [推薦的開源專案](#推薦的開源專案)

## 為什麼做這個列表

- Claude Code Skill 的價值在於使用者能快速找到適合當前任務的工作流。
- 本專案精選實用 Skill，按用途分類，並記錄來源連結、熱度依據和預裝注意事項。

## 按分類瀏覽

- [Agent 工具鏈](#agent-工具鏈) - 幫助 Claude Code 查找、組合或建立其他 Skill 的基礎能力。
- [程式開發與前端](#程式開發與前端) - 前端、UI、部署、程式庫理解和工程工作流相關 Skill。
- [創作與媒體](#創作與媒體) - 涵蓋圖片、音訊、影片、行銷視覺和媒體製作的創作類 Skill。
- [瀏覽器自動化與測試](#瀏覽器自動化與測試) - 用於瀏覽器控制、截圖、UI 檢查和互動驗證的 Skill。
- [文件與簡報](#文件與簡報) - 用於 PDF、投影片、報告、提案和結構化文件的 Skill。
- [資料與視覺化](#資料與視覺化) - 用於圖表、視覺化說明、資料分析和資料敘事的 Skill。
- [行銷與成長](#行銷與成長) - 用於 SEO、文案、發布素材、活動和成長工作流的 Skill。
- [產業能力與合規](#產業能力與合規) - 醫療、可訪問性、安全、本地化和其他垂直領域 Skill。

## 統計

| Metric | Count |
|---|---:|
| Skill 總數 | 68 |
| 分類數 | 8 |
| 中文原生 Skill | 20 |
| 最後更新 | 2026-07-14 |

## 精選 Skill

- **[Using Superpowers](https://orangebot.ai/s/using-superpowers)**  
  Superpowers 框架的核心引导 Skill，教 Claude Code 在任务中优先识别、调用并遵循 Superpowers 技能链。它是 obra/superpowers 生态的入口能力，能把单次对话升级为「头脑风暴 → 写计划 → 子代理執行 → TDD → 程式碼審查」的完整工程流程。  
  標籤: `AI Agent` `Engineering Collaboration` `Tooling`  
  來源: OrangeBot · 熱度: OrangeBot 显示 39.1k weekly installs；`obra/superpowers` 仓库约 248.8k stars。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Test-Driven Development](https://orangebot.ai/s/test-driven-development)**  
  測試驱动開發 Skill，指导 Claude Code 在实现功能前先写失败測試、再写最小实现、最后重构。適合后端、前端、库開發和需要可回归验证的复杂改动。  
  標籤: `Coding` `Testing` `Quality Assurance`  
  來源: OrangeBot · 熱度: OrangeBot 显示 35.6k weekly installs；来源 `obra/superpowers` 约 248.8k stars。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[XLSX](https://orangebot.ai/s/xlsx)**  
  Excel 电子表格 Skill，用于建立、编辑、分析 `.xlsx` 文件，支持公式、格式化、資料分析和可视化。適合财务报表、运营看板、研究資料表和办公自動化。  
  標籤: `Documents` `Fintech` `Data Analysis`  
  來源: OrangeBot · 熱度: OrangeBot 显示 38.2k weekly installs；`anthropics/skills` 仓库约 159.2k stars。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Webapp Testing](https://orangebot.ai/s/webapp-testing)**  
  本地 Web 應用測試 Skill，使用 Playwright 在真实浏览器中打开页面、点击、截图并验证 UI。適合前端開發、SaaS 后台、营销落地页和 AIGC 工具界面的本地验收。  
  標籤: `Coding` `Testing` `Frontend`  
  來源: OrangeBot · 熱度: OrangeBot 显示 34.6k weekly installs；Anthropic 官方技能仓库高 star 条目。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[MCP Builder](https://skillsmp.com/zh/creators/anthropics/skills/skills-mcp-builder)**  
  MCP 服务器构建 Skill，指导 Claude Code 用 Python FastMCP 或 TypeScript MCP SDK 建立高品質 MCP 服务，把外部 API 和資料源接入 Agent。適合工具集成、企业内部系统和 AI 應用平台扩展。  
  標籤: `Coding` `AI Integration` `DevOps`  
  來源: OrangeBot · 熱度: OrangeBot 显示 28.4k weekly installs；SkillsMP 页面显示 157.2k stars、18.5k forks。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Vercel Composition Patterns](https://orangebot.ai/s/vercel-composition-patterns)**  
  React 组合模式 Skill，用 compound components、显式 variants 和状态提升替代 boolean prop 地狱。適合组件库设计、复杂 UI 重构和可维护前端架构。  
  標籤: `Coding` `Frontend` `Architecture`  
  來源: OrangeBot · 熱度: OrangeBot 显示 104.0k weekly installs、24.0k stars；Vercel 官方 agent-skills 高热度条目。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Epic Design](https://skills.cat/skills/alirezarezvani/claude-skills/epic-design)**  
  沉浸式网页视觉设计 Skill，用滚动叙事、视差深度、文字动画和 45+ 电影感交互技法构建 2.5D 网站，无需 WebGL。適合品牌落地页、产品发布页、Hero 区块和需要 Apple/Awwwards 级视觉体验的前端创作。  
  標籤: `Creative` `UI/UX` `Frontend Motion`  
  來源: SkillsCat · 熱度: SkillsCat 显示 21.5k token 热度；`alirezarezvani/claude-skills` 仓库约 21.5k stars。  
  安裝: `npx skillscat add alirezarezvani/claude-skills/epic-design`  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Algorithmic Art](https://orangebot.ai/s/algorithmic-art)**  
  算法艺术 Skill，使用 p5.js 建立生成艺术、流场和粒子系统，支持种子随机和参数探索。適合创意编程、视觉实验和数字艺术创作。  
  標籤: `Creative` `Coding` `Media Design`  
  來源: OrangeBot · 熱度: OrangeBot 显示 21.0k weekly installs；`anthropics/skills` 官方创意类高可见条目。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Web Artifacts Builder](https://orangebot.ai/s/web-artifacts-builder)**  
  Web Artifact 构建 Skill，用 React、Tailwind CSS 和 shadcn/ui 构建复杂 HTML artifact。適合快速原型、交互演示和 Claude 内嵌 Web 组件開發。  
  標籤: `Frontend` `UI/UX` `Prototyping`  
  來源: OrangeBot · 熱度: OrangeBot 显示 20.7k weekly installs；Anthropic 官方前端 artifact 工作流。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Claude API](https://orangebot.ai/s/claude-api)**  
  Claude API 参考 Skill，覆盖模型 ID、定价、流式、工具调用、MCP、Agent、缓存和 token 计数。適合接入 Claude/Anthropic 产品的開發者，避免使用过时 API 信息。  
  標籤: `Coding` `Claude API` `AI Integration`  
  來源: OrangeBot · 熱度: OrangeBot 显示 7.9k weekly installs；Anthropic 官方 API 参考技能。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Firecrawl CLI](https://orangebot.ai/s/firecrawl)**  
  Firecrawl CLI Skill，为 Claude Code 提供可靠的网页抓取、搜索和浏览器自動化能力，支持 scrape、search、crawl、map 和 interact。適合调研、竞品分析、資料抓取和内容聚合。  
  標籤: `Research` `Data Collection` `Browser Automation`  
  來源: OrangeBot · 熱度: OrangeBot 显示 19.9k weekly installs；`firecrawl/cli` 仓库约 508 stars；2026 年主流 Agent 网页資料能力之一。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Handoff](https://skills.sh/mattpocock/skills/handoff)**  
  Matt Pocock 的会话交接 Skill，把当前 Claude Code 会话压缩成结构化 markdown，便于在新会话或其他 Agent 中继续工作。適合长任务拆分、跨 Agent 協作和上下文接近上限时的干净退出。  
  標籤: `AI Agent` `Project Management` `Engineering Productivity`  
  來源: skills.sh · 熱度: `mattpocock/skills` 仓库约 159.9k stars；社区高频推荐的会话管理技能。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Trail of Bits Security Skills](https://github.com/trailofbits/skills)**  
  Trail of Bits 安全 Skill 集合，覆盖 CodeQL/Semgrep 静态分析、变体分析、程式碼审计和漏洞检测。適合安全评审、开源维护和上线前安全加固。  
  標籤: `Security` `Coding` `Compliance`  
  來源: GitHub trailofbits · 熱度: `trailofbits/skills` 仓库约 6.0k stars；awesome-claude-skills 重点推荐的安全技能生态。  
  安裝: `npx skills add https://github.com/trailofbits/skills -a claude-code -g`  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Claude Scientific Skills](https://github.com/K-Dense-AI/claude-scientific-skills)**  
  科学计算 Skill 合集，覆盖生物信息学、化学、医学统计、文献检索和科学資料库等专用工作流。適合科研、医疗資料分析和学术计算场景。  
  標籤: `Research` `Healthcare` `Data Analysis`  
  來源: GitHub K-Dense-AI · 熱度: `K-Dense-AI/claude-scientific-skills` 仓库约 30.4k stars；社区最大科学技能库之一。  
  安裝: `npx skills add https://github.com/K-Dense-AI/claude-scientific-skills -a claude-code -g`  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

## 中文 Skill 專區

面向中文開發者與中文工作流的原生 Skill，涵蓋文件排版、程式碼審查、寫作潤飾、學術研究、金融量化、產品規劃與 DevOps。

- **[Nature Reviewer](https://github.com/yuan1z0825/nature-skills/tree/main/skills/nature-reviewer)**  
  Nature 风格审稿人视角评估 Skill，生成 3 份审稿报告和 1 份交叉综合意见，支持中文触发词如「审稿人视角」「模拟审稿」「投稿前自审」。適合学术论文投稿前自审。  
  標籤: `Chinese-Native` `Academic Research` `Research` `Review`  
  來源: SkillsCat · 熱度: SkillsCat 显示 26.9k token 热度；`yuan1z0825/nature-skills` 仓库约 26,984 stars。  
  安裝: `npx skills add https://github.com/yuan1z0825/nature-skills --skill nature-reviewer -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需審查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skills.cat/skills/yuan1z0825/nature-skills/nature-reviewer to the public GitHub source for Chinese Hub compatibility.

- **[Marp Slides Creator](https://github.com/brycewang-stanford/auto-empirical-research-skills)**  
  专业 Marp 演示文稿制作助手，支持工作空间初始化、内容分析、slides 制作、多维度审阅、中文语言规范审阅和终稿确定。適合中文技術分享、课程讲义和汇报材料。  
  標籤: `Chinese-Native` `Documents` `Education` `Presentation Design`  
  來源: SkillsCat · 熱度: SkillsCat 显示 2.7k token 热度；同仓库约 2,712 stars。  
  安裝: `npx skills add https://github.com/brycewang-stanford/auto-empirical-research-skills --skill marp-slides-creator -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需審查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skills.cat/skills/brycewang-stanford/auto-empirical-research-skills/marp-slides-creator to the public GitHub source for Chinese Hub compatibility. Primary URL corrected from an inferred 404 path (https://github.com/brycewang-stanford/auto-empirical-research-skills/tree/main/skills/marp-slides-creator) to a verified public GitHub source.

- **[Refactor Advisor](https://github.com/laolaoshiren/claude-code-skills-zh/tree/main/skills/refactor-advisor)**  
  中文程式碼重构顾问 Skill，识别程式碼坏味道并给出可執行重构方案，覆盖过长函数、重复逻辑、命名问题和模块边界。適合老專案维护、技術债清理和 PR 前的结构优化。  
  標籤: `Chinese-Native` `Coding` `Code Quality` `Refactoring`  
  來源: SkillsMP · 熱度: SkillsMP 公开页可访问；`claude-code-skills-zh` 仓库约 572 stars，为中文開發者高频原创技能之一。  
  安裝: `npx skills add https://github.com/laolaoshiren/claude-code-skills-zh --skill refactor-advisor -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需審查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skillsmp.com/creators/laolaoshiren/claude-code-skills-zh/skills-refactor-advisor to the public GitHub source for Chinese Hub compatibility.

- **[Perf Profiler](https://github.com/laolaoshiren/claude-code-skills-zh/tree/main/skills/perf-profiler)**  
  中文性能分析 Skill，定位慢接口、慢任务和慢页面瓶颈，并按优先级给出优化建议。適合后端 API、前端渲染和資料处理场景的性能排查。  
  標籤: `Chinese-Native` `Coding` `Performance` `Debugging`  
  來源: SkillsMP · 熱度: 同仓库 `claude-code-skills-zh` 约 572 stars；README 列为最受关注原创技能之一。  
  安裝: `npx skills add https://github.com/laolaoshiren/claude-code-skills-zh --skill perf-profiler -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需審查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skillsmp.com/creators/laolaoshiren/claude-code-skills-zh/skills-perf-profiler to the public GitHub source for Chinese Hub compatibility.

- **[API Tester](https://github.com/laolaoshiren/claude-code-skills-zh/tree/main/skills/api-tester)**  
  中文 API 自動化測試 Skill，自动解析 OpenAPI/Swagger 规范并生成測試思路与用例草案。適合后端、全栈和集成測試场景。  
  標籤: `Chinese-Native` `Coding` `Testing` `API Integration`  
  來源: SkillsMP · 熱度: SkillsMP 公开页可访问；同仓库约 572 stars。  
  安裝: `npx skills add https://github.com/laolaoshiren/claude-code-skills-zh --skill api-tester -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需審查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skillsmp.com/creators/laolaoshiren/claude-code-skills-zh/skills-api-tester to the public GitHub source for Chinese Hub compatibility.

- **[Error Translator](https://github.com/laolaoshiren/claude-code-skills-zh/tree/main/skills/error-translator)**  
  中文编程错误翻译 Skill，将英文报错、堆栈和日志信息转为中文解释，并给出修复步骤。適合国内開發者快速理解框架与依赖报错。  
  標籤: `Chinese-Native` `Coding` `Debugging` `Developer Experience`  
  來源: SkillsMP · 熱度: SkillsMP 公开页可访问；同仓库约 572 stars。  
  安裝: `npx skills add https://github.com/laolaoshiren/claude-code-skills-zh --skill error-translator -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需審查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skillsmp.com/creators/laolaoshiren/claude-code-skills-zh/skills-error-translator to the public GitHub source for Chinese Hub compatibility.

- **[Security Audit](https://github.com/laolaoshiren/claude-code-skills-zh/tree/main/skills/security-audit)**  
  中文程式碼安全审计 Skill，扫描常见漏洞模式并输出中文修复建议，覆盖注入、敏感信息泄露、依赖风险和配置问题。適合上线前安全審查和开源專案维护。  
  標籤: `Chinese-Native` `Security` `Coding` `Compliance`  
  來源: SkillsMP · 熱度: SkillsMP 公开页可访问；同仓库约 572 stars。  
  安裝: `npx skills add https://github.com/laolaoshiren/claude-code-skills-zh --skill security-audit -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需審查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skillsmp.com/creators/laolaoshiren/claude-code-skills-zh/skills-security-audit to the public GitHub source for Chinese Hub compatibility.

- **[Article Writing](https://github.com/xu-xiang/everything-claude-code-zh/tree/main/skills/article-writing)**  
  中文文章写作 Skill，来自 `everything-claude-code-zh` 本地化集合，用于生成结构清晰的中文长文、技術博客和资讯稿件。强调去 AI 味、可读性和段落节奏。  
  標籤: `Chinese-Native` `Content` `Media Writing` `Technical Writing`  
  來源: SkillsMP · 熱度: SkillsMP 公开页可访问；`everything-claude-code-zh` 仓库约 1,598 stars。  
  安裝: `npx skills add https://github.com/xu-xiang/everything-claude-code-zh --skill article-writing -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需審查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skillsmp.com/creators/xu-xiang/everything-claude-code-zh/skills-article-writing to the public GitHub source for Chinese Hub compatibility.

- **[Market Research](https://github.com/xu-xiang/everything-claude-code-zh/tree/main/skills/market-research)**  
  中文市场研究 Skill，帮助 Claude Code 整理竞品、用户、行业趋势和调研结论，输出结构化中文研究报告。適合产品规划、融资材料和商业分析。  
  標籤: `Chinese-Native` `Business Analysis` `Product` `Research`  
  來源: SkillsMP · 熱度: SkillsMP 公开页可访问；同仓库约 1,598 stars。  
  安裝: `npx skills add https://github.com/xu-xiang/everything-claude-code-zh --skill market-research -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需審查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skillsmp.com/creators/xu-xiang/everything-claude-code-zh/skills-market-research to the public GitHub source for Chinese Hub compatibility.

- **[Content Engine](https://github.com/xu-xiang/everything-claude-code-zh/tree/main/skills/content-engine)**  
  中文内容生产引擎 Skill，用于批量策划、生成和迭代营销内容、产品文案与社媒素材。適合内容團隊、增长运营和品牌传播场景。  
  標籤: `Chinese-Native` `Marketing` `Content` `Growth`  
  來源: SkillsMP · 熱度: SkillsMP 公开页可访问；同仓库约 1,598 stars。  
  安裝: `npx skills add https://github.com/xu-xiang/everything-claude-code-zh --skill content-engine -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需審查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skillsmp.com/creators/xu-xiang/everything-claude-code-zh/skills-content-engine to the public GitHub source for Chinese Hub compatibility.

- **[Frontend Slides](https://github.com/xu-xiang/everything-claude-code-zh/tree/main/skills/frontend-slides)**  
  中文本地化 HTML 演示文稿 Skill，支持从零构建动画幻灯片、PPT 转 Web 演示和视口自适应规则。適合技術分享、产品发布和中文路演场景。  
  標籤: `Chinese-Native` `Presentation Design` `Frontend` `Content Creation`  
  來源: SkillsMP · 熱度: SkillsMP 公开页可访问；同仓库约 1,598 stars；源自 Anthropic 黑客松获胜者配置的 zh-CN 本地化版本。  
  安裝: `npx skills add https://github.com/xu-xiang/everything-claude-code-zh --skill frontend-slides -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需審查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skillsmp.com/creators/xu-xiang/everything-claude-code-zh/skills-frontend-slides to the public GitHub source for Chinese Hub compatibility.

- **[Commit ZH](https://github.com/BlackHole1/bh-skills)**  
  中文 Git 提交 Skill，生成 Conventional Commits 英文标题 + 中文正文的 commit message，并自动处理暂存与受保护分支。適合国内團隊统一提交规范。  
  標籤: `Chinese-Native` `Coding` `DevOps` `Engineering Standards`  
  來源: SkillsMP · 熱度: SkillsMP 公开页可访问；SkillsMP 中文 Claude Code 检索条目，支持 `/commit-zh` 显式调用。  
  安裝: `npx skills add https://github.com/blackhole1/bh-skills --skill commit-zh -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需審查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skillsmp.com/creators/blackhole1/bh-skills/commit-zh to the public GitHub source for Chinese Hub compatibility. Primary URL corrected from an inferred 404 path (https://github.com/blackhole1/bh-skills/tree/main/skills/commit-zh) to a verified public GitHub source.

- **[Create PR ZH](https://github.com/BlackHole1/bh-skills)**  
  中文 PR 建立 Skill，为当前分支生成英文 Conventional Commits 标题和全中文 Markdown 正文，支持更新已有 PR。適合中文團隊協作与开源贡献。  
  標籤: `Chinese-Native` `Coding` `Open Source` `DevOps`  
  來源: SkillsMP · 熱度: SkillsMP 公开页可访问；与 Commit ZH 配套，形成中文 Git 工作流闭环。  
  安裝: `npx skills add https://github.com/blackhole1/bh-skills --skill create-pr-zh -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需審查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skillsmp.com/creators/blackhole1/bh-skills/create-pr-zh to the public GitHub source for Chinese Hub compatibility. Primary URL corrected from an inferred 404 path (https://github.com/blackhole1/bh-skills/tree/main/skills/create-pr-zh) to a verified public GitHub source.

- **[Novel Claude AI](https://github.com/leenbj/novel-creator-skill)**  
  中文长篇小说全流程创作 Skill，覆盖脑洞引导、知识图谱、大纲管理、分镜写作、品質门禁、跨 Agent 审核和风格校准。適合网文、长篇故事和 IP 世界观构建。  
  標籤: `Chinese-Native` `Content` `Creative Writing` `AIGC Writing`  
  來源: GitHub leenbj · 熱度: `leenbj/novel-creator-skill` 仓库约 492 stars；SkillsMP 检索显示为中文小说创作高热度条目。  
  安裝: `npx skills add https://github.com/leenbj/novel-creator-skill -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需審查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。

- **[WeChat Article Skills](https://github.com/aiworkskills/wechat-article-skills)**  
  微信公众号 AI 运营 Skill 合集，覆盖选题、写稿、审稿、排版、配图和发布全流程，文件与触发词以中文为主。支持 Claude Code、Cursor 和 Claude Code。  
  標籤: `Chinese-Native` `Marketing` `Social Media` `Content Creation`  
  來源: GitHub aiworkskills · 熱度: `aiworkskills/wechat-article-skills` 仓库约 334 stars；`claude-code-skills-zh` 社区列表重点收录。  
  安裝: `npx skills add https://github.com/aiworkskills/wechat-article-skills --skill wechat-article-skills -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需審查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。

- **[Nature Paper to Patent](https://github.com/yuan1z0825/nature-skills/tree/main/skills/nature-paper-to-patent)**  
  将科学论文、技術报告、源码和图表转化为有据可查的中文发明专利草稿，输出权利要求书、说明书、摘要等 DOCX 文件。適合科研成果转化和知识产权布局。  
  標籤: `Chinese-Native` `Academic Research` `IP` `Enterprise`  
  來源: SkillsCat · 熱度: SkillsCat 显示 26.9k token 热度；同仓库约 26,984 stars。  
  安裝: `npx skills add https://github.com/yuan1z0825/nature-skills --skill nature-paper-to-patent -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需審查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skills.cat/skills/yuan1z0825/nature-skills/nature-paper-to-patent to the public GitHub source for Chinese Hub compatibility.

- **[OpenClaw Medical Skills](https://github.com/FreedomIntelligence/OpenClaw-Medical-Skills)**  
  OpenClaw 医疗 Skill 库的中文适配版，覆盖生物医学、临床文本、基因组学、药物发现、临床试验、医学影像和公共卫生等工作流。预装前需严格合规審查。  
  標籤: `Chinese-Native` `Healthcare` `AI Applications` `Research`  
  來源: SkillsCat · 熱度: SkillsCat 显示 26.6k token 热度；医疗垂直领域中文 Skill 高可见条目。  
  安裝: `npx skills add https://github.com/yuan1z0825/nature-skills --skill openclaw-medical-skills -a claude-code -g`  
  注意: 中文原生 Skill；预装前仍需審查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://skills.cat/skills/yuan1z0825/nature-skills/openclaw-medical-skills to the public GitHub source for Chinese Hub compatibility. Primary URL corrected from an inferred 404 path (https://github.com/yuan1z0825/nature-skills/tree/main/skills/openclaw-medical-skills) to a verified public GitHub source.

- **[Academic Paper](https://github.com/Imbad0202/academic-research-skills)**  
  12-Agent 学术论文写作流水线 Skill，支持 10 种模式（全文/大纲/修订/摘要/文献综述/格式转换等）、6 种论文类型、5 种引用格式和中英双语摘要。触发词含「写论文」「學術論文」「審查意見」。  
  標籤: `Chinese-Native` `Academic Research` `Education` `Documents`  
  來源: Skills Directory · 熱度: Skills Directory 公开页可访问，安全评分 A（100/100）。  
  注意: 中文原生 Skill；预装前仍需審查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://www.skillsdirectory.com/skills/imbad0202-academic-paper to the public GitHub source for Chinese Hub compatibility. Primary URL corrected from an inferred 404 path (https://github.com/imbad0202/academic-paper) to a verified public GitHub source.

- **[Create Skill File](https://github.com/Microck/ordinary-claude-skills)**  
  中文 Claude Agent Skill 编写规范 Skill，指导建立结构清晰、易于发现和執行的 `SKILL.md`，覆盖命名、frontmatter、触发词、目录组织和品質检查清单。適合團隊沉淀 Claude Code 工作流。  
  標籤: `Chinese-Native` `AI Agent` `Tooling` `Knowledge Engineering`  
  來源: Skills Directory · 熱度: Skills Directory 公开页可访问，安全评分 A（100/100）；正文以中文编写规范为主。  
  注意: 中文原生 Skill；预装前仍需審查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://www.skillsdirectory.com/skills/microck-create-skill-file to the public GitHub source for Chinese Hub compatibility. Primary URL corrected from an inferred 404 path (https://github.com/microck/awesome-claude-skills/tree/main/skills/create-skill-file) to a verified public GitHub source.

- **[Mystery Novel Conventions](https://github.com/Microck/ordinary-claude-skills)**  
  中文悬疑推理小说创作规范 Skill，提供类型规范、线索布置、公平游戏原则和结构模板。触发词含「悬疑」「侦探」「犯罪」「悬念叙事」。適合创意写作和类型小说策划。  
  標籤: `Chinese-Native` `Content` `Creative Writing` `Media`  
  來源: Skills Directory · 熱度: Skills Directory 公开页可访问，安全评分 A（100/100）。  
  注意: 中文原生 Skill；预装前仍需審查仓库许可证、脚本权限、外部 API、网络访问和文件写入行为。 Primary URL switched from directory listing https://www.skillsdirectory.com/skills/microck-mystery-novel-conventions to the public GitHub source for Chinese Hub compatibility. Primary URL corrected from an inferred 404 path (https://github.com/microck/awesome-claude-skills/tree/main/skills/mystery-novel-conventions) to a verified public GitHub source.

## 全部 Skill

### Agent 工具鏈

幫助 Claude Code 查找、組合或建立其他 Skill 的基礎能力。

- **[Handoff](https://skills.sh/mattpocock/skills/handoff)**  
  Matt Pocock 的会话交接 Skill，把当前 Claude Code 会话压缩成结构化 markdown，便于在新会话或其他 Agent 中继续工作。適合长任务拆分、跨 Agent 協作和上下文接近上限时的干净退出。  
  標籤: `AI Agent` `Project Management` `Engineering Productivity`  
  來源: skills.sh · 熱度: `mattpocock/skills` 仓库约 159.9k stars；社区高频推荐的会话管理技能。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Context Mode](https://github.com/mksglu/context-mode)**  
  Context Mode 会话恢复 Skill，过滤 shell 输出噪声并在 Claude 重置后恢复会话状态。適合长时运行任务、复杂调试和容易丢上下文的 Agent 会话。  
  標籤: `AI Agent` `Debugging` `Engineering Productivity`  
  來源: GitHub mksglu · 熱度: `mksglu/context-mode` 仓库约 18.7k stars；2026 年社区高频推荐的会话稳定性插件。  
  安裝: `npx skills add https://github.com/mksglu/context-mode -a claude-code -g`  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

### 程式開發與前端

前端、UI、部署、程式庫理解和工程工作流相關 Skill。

- **[Using Superpowers](https://orangebot.ai/s/using-superpowers)**  
  Superpowers 框架的核心引导 Skill，教 Claude Code 在任务中优先识别、调用并遵循 Superpowers 技能链。它是 obra/superpowers 生态的入口能力，能把单次对话升级为「头脑风暴 → 写计划 → 子代理執行 → TDD → 程式碼審查」的完整工程流程。  
  標籤: `AI Agent` `Engineering Collaboration` `Tooling`  
  來源: OrangeBot · 熱度: OrangeBot 显示 39.1k weekly installs；`obra/superpowers` 仓库约 248.8k stars。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Subagent-Driven Development](https://orangebot.ai/s/subagent-driven-development)**  
  子代理驱动開發 Skill，指导 Claude Code 把大任务拆给子代理并行处理，并汇总结果。適合大型重构、多模块功能和需要隔离上下文的复杂工程任务。  
  標籤: `AI Agent` `Coding` `Architecture`  
  來源: OrangeBot · 熱度: OrangeBot 显示 29.3k weekly installs；Superpowers 多代理编排能力中的核心技能。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Using Git Worktrees](https://orangebot.ai/s/using-git-worktrees)**  
  Git Worktree Skill，指导 Claude Code 用 worktree 并行開發多个分支或功能，减少上下文切换成本。適合并行修复、功能開發和大型发布准备。  
  標籤: `Coding` `DevOps` `Engineering Productivity`  
  來源: OrangeBot · 熱度: OrangeBot 显示 25.6k weekly installs；Superpowers 并行開發基础能力。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Dispatching Parallel Agents](https://orangebot.ai/s/dispatching-parallel-agents)**  
  并行代理调度 Skill，用于把独立子任务分发给多个 Agent 并协调结果汇总。適合大规模程式碼库分析、批量重构和可并行验证的工程任务。  
  標籤: `AI Agent` `Coding` `Automation`  
  來源: OrangeBot · 熱度: OrangeBot 显示 25.4k weekly installs；Superpowers 多代理调度技能。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Finishing a Development Branch](https://orangebot.ai/s/finishing-a-development-branch)**  
  開發分支收尾 Skill，指导 Claude Code 在功能完成后整理变更、运行验证、准备合并并处理遗留问题。適合 feature branch 工作流和发布前收尾。  
  標籤: `Coding` `DevOps` `Team Collaboration`  
  來源: OrangeBot · 熱度: OrangeBot 显示 23.6k weekly installs；Superpowers 分支闭环技能。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Vercel React Native Skills](https://orangebot.ai/s/vercel-react-native-skills)**  
  React Native / Expo 最佳实践 Skill，覆盖列表性能、动画、导航、UI 模式、状态管理和 monorepo 结构。適合移动應用、跨端产品和工具类 App 開發。  
  標籤: `Mobile Development` `Frontend` `Performance`  
  來源: OrangeBot · 熱度: OrangeBot 显示 73.4k weekly installs、24.0k stars。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Andrej Karpathy Guidelines](https://github.com/multica-ai/andrej-karpathy-skills)**  
  Andrej Karpathy 行为准则 Skill，把「先思考再编码、保持简单、做外科手术式修改、目标驱动執行」四条原则编码为 Claude Code 工作流。適合抑制 Agent 过度工程化和无关改动。  
  標籤: `Coding` `AI Agent` `Engineering Standards`  
  來源: GitHub multica-ai · 熱度: `multica-ai/andrej-karpathy-skills` 仓库约 189.1k stars；2026 年增长最快的 AI 编码行为规范仓库之一。  
  安裝: `npx skills add https://github.com/multica-ai/andrej-karpathy-skills -a claude-code -g`  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Get Shit Done](https://github.com/gsd-build/get-shit-done)**  
  GSD 规范驱动開發 Skill，提供轻量元提示、上下文工程和多阶段 spec-driven 工作流。適合中大型功能、跨文件重构和新專案启动前的结构化推进。  
  標籤: `Project Management` `Coding` `Product`  
  來源: GitHub gsd-build · 熱度: `gsd-build/get-shit-done` 仓库约 64.7k stars；awesome-claude-skills 重点收录專案。  
  安裝: `npx skills add https://github.com/gsd-build/get-shit-done -a claude-code -g`  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Caveman](https://skills.sh/juliusbrussee/caveman)**  
  Caveman Token 压缩 Skill，剥离叙述性废话，保留全部技術事实和程式碼块，平均减少约 65% 输出 token。適合长会话、高成本模型和多轮工程協作。  
  標籤: `AI Agent` `Engineering Productivity` `Cost Optimization`  
  來源: skills.sh · 熱度: `JuliusBrussee/caveman` 仓库约 86.3k stars；跨 Claude Code、Claude Code、Cursor 等 30+ Agent 可用。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Herdr](https://skills.cat/skills/ogulcancelik/herdr)**  
  Herdr 终端多路复用器控制 Skill，让 Claude Code 在 herdr 环境中建立 workspace/tab/pane、启动子 Agent、读取输出并等待状态变化。適合多 Agent 并行開發、日志观察和终端原生協作。  
  標籤: `AI Agent` `DevOps` `Automation`  
  來源: SkillsCat · 熱度: SkillsCat 显示 13.0k token 热度；`ogulcancelik/herdr` 仓库约 13.6k stars。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

### 創作與媒體

涵蓋圖片、音訊、影片、行銷視覺和媒體製作的創作類 Skill。

- **[Executing Plans](https://orangebot.ai/s/executing-plans)**  
  计划執行 Skill，用于把已确认的实施计划拆成可執行步骤并逐条推进，强调证据收集和阶段验收。与 Writing Plans 搭配，覆盖从设计到落地的后半段流程。  
  標籤: `Project Management` `Coding` `Product`  
  來源: OrangeBot · 熱度: OrangeBot 显示 33.7k weekly installs；Superpowers 核心工作流技能之一。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Infsh CLI](https://orangebot.ai/s/infsh-cli)**  
  inference.sh CLI Skill，通过命令行调用 150+ AI 模型完成圖片、影片、文本生成和自動化任务。適合需要统一接入多模型的 AIGC 工作流和云端推理场景。  
  標籤: `AIGC` `AI Integration` `Automation`  
  來源: OrangeBot · 熱度: OrangeBot 显示 108.5k weekly installs；`inferen-sh/skills` 仓库约 591 stars。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Agent Tools](https://orangebot.ai/s/agent-tools)**  
  Agent 工具集 Skill，整合 inference.sh 生态中的圖片、影片、文本和自動化能力，让 Claude Code 以统一 CLI 方式调度多模型任务。適合内容生产、运营自動化和多媒体生成流水线。  
  標籤: `AIGC` `Automation` `AI Agent`  
  來源: OrangeBot · 熱度: OrangeBot 显示 109.1k weekly installs、235 stars。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Epic Design](https://skills.cat/skills/alirezarezvani/claude-skills/epic-design)**  
  沉浸式网页视觉设计 Skill，用滚动叙事、视差深度、文字动画和 45+ 电影感交互技法构建 2.5D 网站，无需 WebGL。適合品牌落地页、产品发布页、Hero 区块和需要 Apple/Awwwards 级视觉体验的前端创作。  
  標籤: `Creative` `UI/UX` `Frontend Motion`  
  來源: SkillsCat · 熱度: SkillsCat 显示 21.5k token 热度；`alirezarezvani/claude-skills` 仓库约 21.5k stars。  
  安裝: `npx skillscat add alirezarezvani/claude-skills/epic-design`  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[P Image](https://orangebot.ai/s/p-image)**  
  P-Image 优化圖片模型 Skill，通过 inference.sh CLI 生成和编辑图像。適合需要高性价比圖片生成的运营、设计和内容團隊。  
  標籤: `Creative` `AIGC` `Media`  
  來源: OrangeBot · 熱度: OrangeBot 显示 108.5k weekly installs、235 stars。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[ElevenLabs TTS](https://orangebot.ai/s/elevenlabs-tts)**  
  ElevenLabs 文本转语音 Skill，支持 22+ 音色和 32 种语言，適合旁白、课程配音、广告音频和多媒体内容生产。  
  標籤: `Audio` `Media` `Education`  
  來源: OrangeBot · 熱度: OrangeBot 显示 51.9k weekly installs、235 stars。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Algorithmic Art](https://orangebot.ai/s/algorithmic-art)**  
  算法艺术 Skill，使用 p5.js 建立生成艺术、流场和粒子系统，支持种子随机和参数探索。適合创意编程、视觉实验和数字艺术创作。  
  標籤: `Creative` `Coding` `Media Design`  
  來源: OrangeBot · 熱度: OrangeBot 显示 21.0k weekly installs；`anthropics/skills` 官方创意类高可见条目。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Web Artifacts Builder](https://orangebot.ai/s/web-artifacts-builder)**  
  Web Artifact 构建 Skill，用 React、Tailwind CSS 和 shadcn/ui 构建复杂 HTML artifact。適合快速原型、交互演示和 Claude 内嵌 Web 组件開發。  
  標籤: `Frontend` `UI/UX` `Prototyping`  
  來源: OrangeBot · 熱度: OrangeBot 显示 20.7k weekly installs；Anthropic 官方前端 artifact 工作流。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Theme Factory](https://orangebot.ai/s/theme-factory)**  
  主题工厂 Skill，为 artifact、页面和演示材料生成统一主题、配色和排版方案。適合品牌页面、产品原型和内容展示的一致性设计。  
  標籤: `Design` `Frontend` `Brand`  
  來源: OrangeBot · 熱度: OrangeBot 显示 20.1k weekly installs；Anthropic 官方设计主题技能。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Brand Guidelines](https://orangebot.ai/s/brand-guidelines)**  
  品牌规范 Skill，應用 Anthropic 官方品牌色、字体和视觉规范到各类 artifact。適合需要统一视觉语言的企业内容和设计交付。  
  標籤: `Brand` `Design` `Media`  
  來源: OrangeBot · 熱度: OrangeBot 显示 19.0k weekly installs；Anthropic 官方品牌风格技能。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Slack GIF Creator](https://orangebot.ai/s/slack-gif-creator)**  
  Slack GIF 制作 Skill，生成适配 Slack 大小限制的动图。適合團隊沟通、产品发布氛围和活动运营素材。  
  標籤: `Media` `Team Collaboration` `Content Creation`  
  來源: OrangeBot · 熱度: OrangeBot 显示 16.1k weekly installs；Anthropic 官方轻量媒体技能。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Grill Me](https://orangebot.ai/s/grill-me)**  
  Matt Pocock 的计划质询 Skill，在写程式碼前对用户方案进行逐条追问，澄清假设、依赖和决策分支，并给出推荐答案推动会话前进。適合复杂功能设计、重构规划和产品方案确认。  
  標籤: `Product` `Project Management` `Coding`  
  來源: OrangeBot · 熱度: OrangeBot 显示 10.8k weekly installs；`mattpocock/skills` 仓库约 159.9k stars。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

### 瀏覽器自動化與測試

用於瀏覽器控制、截圖、UI 檢查和互動驗證的 Skill。

- **[Test-Driven Development](https://orangebot.ai/s/test-driven-development)**  
  測試驱动開發 Skill，指导 Claude Code 在实现功能前先写失败測試、再写最小实现、最后重构。適合后端、前端、库開發和需要可回归验证的复杂改动。  
  標籤: `Coding` `Testing` `Quality Assurance`  
  來源: OrangeBot · 熱度: OrangeBot 显示 35.6k weekly installs；来源 `obra/superpowers` 约 248.8k stars。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Webapp Testing](https://orangebot.ai/s/webapp-testing)**  
  本地 Web 應用測試 Skill，使用 Playwright 在真实浏览器中打开页面、点击、截图并验证 UI。適合前端開發、SaaS 后台、营销落地页和 AIGC 工具界面的本地验收。  
  標籤: `Coding` `Testing` `Frontend`  
  來源: OrangeBot · 熱度: OrangeBot 显示 34.6k weekly installs；Anthropic 官方技能仓库高 star 条目。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Verification Before Completion](https://orangebot.ai/s/verification-before-completion)**  
  完成前验证 Skill，要求 Claude Code 在宣称任务完成前收集证据、运行检查并确认结果。適合减少「看起来完成但实际未验证」的常见 Agent 失误。  
  標籤: `Testing` `Coding` `Quality Assurance`  
  來源: OrangeBot · 熱度: OrangeBot 显示 27.4k weekly installs；Superpowers 品質门禁技能。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Unity MCP Orchestrator](https://skills.cat/skills/coplaydev/unity-mcp/unity-mcp-orchestrator)**  
  Unity MCP 编排 Skill，通过 MCP 工具和资源控制 Unity Editor，支持建立/修改 GameObject、编辑脚本、管理场景和运行測試。適合游戏開發、3D 交互原型和 Unity 自動化。  
  標籤: `Game Development` `3D Media` `Automation`  
  來源: SkillsCat · 熱度: SkillsCat 显示 12.2k token 热度；`CoplayDev/unity-mcp` 仓库约 12.2k stars。  
  安裝: `npx skillscat add coplaydev/unity-mcp/unity-mcp-orchestrator`  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

### 文件與簡報

用於 PDF、投影片、報告、提案和結構化文件的 Skill。

- **[Requesting Code Review](https://orangebot.ai/s/requesting-code-review)**  
  程式碼審查请求 Skill，帮助 Claude Code 在提交 PR 前整理变更摘要、风险点、測試覆盖和審查重点。適合團隊協作、开源维护和高品質交付流程。  
  標籤: `Coding` `Code Review` `Open Source`  
  來源: OrangeBot · 熱度: OrangeBot 显示 34.0k weekly installs；Superpowers 工程協作技能链中的高频环节。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Receiving Code Review](https://orangebot.ai/s/receiving-code-review)**  
  接收程式碼審查 Skill，帮助 Claude Code 逐条理解審查意见、判断合理性、修改程式碼并生成回应说明。適合 PR 往返、團隊评审和开源協作。  
  標籤: `Coding` `Code Review` `Team Collaboration`  
  來源: OrangeBot · 熱度: OrangeBot 显示 27.2k weekly installs；与 Requesting Code Review 形成完整審查闭环。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Vercel Composition Patterns](https://orangebot.ai/s/vercel-composition-patterns)**  
  React 组合模式 Skill，用 compound components、显式 variants 和状态提升替代 boolean prop 地狱。適合组件库设计、复杂 UI 重构和可维护前端架构。  
  標籤: `Coding` `Frontend` `Architecture`  
  來源: OrangeBot · 熱度: OrangeBot 显示 104.0k weekly installs、24.0k stars；Vercel 官方 agent-skills 高热度条目。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Frontend Slides](https://orangebot.ai/s/frontend-slides)**  
  前端演示文稿 Skill，支持从零构建动画丰富的 HTML 幻灯片、将 PowerPoint 转为 Web 演示，或增强现有 deck 的布局与动效。强调单视口无滚动、键盘/触控导航和 prefers-reduced-motion 可访问性，適合技術分享、产品发布和创意展示。  
  標籤: `Creative` `Presentation Design` `Frontend`  
  來源: OrangeBot · 熱度: OrangeBot 公开页可访问；`zarazhangrui/frontend-slides` 仓库约 24.8k stars。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Internal Comms](https://orangebot.ai/s/internal-comms)**  
  内部沟通 Skill，用于撰写状态报告、领导层更新、專案周报、FAQ 和事件通报。適合企业協作、产品團隊和运营沟通。  
  標籤: `Enterprise` `Content` `Team Collaboration`  
  來源: OrangeBot · 熱度: OrangeBot 显示 17.1k weekly installs；Anthropic 官方内部沟通模板技能。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

### 資料與視覺化

用於圖表、視覺化說明、資料分析和資料敘事的 Skill。

- **[Remotion Render](https://orangebot.ai/s/remotion-render)**  
  Remotion 渲染 Skill，把 React/Remotion 组件程式碼渲染为影片文件，支持 CLI 和 Python SDK。適合程序化影片、产品演示和資料可视化短片。  
  標籤: `Video` `Coding` `AIGC Production`  
  來源: OrangeBot · 熱度: OrangeBot 显示 109.1k weekly installs、235 stars。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Doc Coauthoring](https://orangebot.ai/s/doc-coauthoring)**  
  文件共创 Skill，指导 Claude Code 与用户協作撰写长文件、技術方案、研究报告和产品说明。適合知识工作、咨询交付和复杂文件写作。  
  標籤: `Documents` `Knowledge Management` `Enterprise`  
  來源: OrangeBot · 熱度: OrangeBot 显示 20.2k weekly installs；Anthropic 官方文件協作技能。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Firecrawl CLI](https://orangebot.ai/s/firecrawl)**  
  Firecrawl CLI Skill，为 Claude Code 提供可靠的网页抓取、搜索和浏览器自動化能力，支持 scrape、search、crawl、map 和 interact。適合调研、竞品分析、資料抓取和内容聚合。  
  標籤: `Research` `Data Collection` `Browser Automation`  
  來源: OrangeBot · 熱度: OrangeBot 显示 19.9k weekly installs；`firecrawl/cli` 仓库约 508 stars；2026 年主流 Agent 网页資料能力之一。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

### 行銷與成長

用於 SEO、文案、發布素材、活動和成長工作流的 Skill。

- **[Twitter Automation](https://orangebot.ai/s/twitter-automation)**  
  X（Twitter）自動化 Skill，支持发帖、点赞、私信和 AI 媒体内容发布。適合社媒运营、品牌增长和内容分发自動化。  
  標籤: `Marketing` `Social Media` `Automation`  
  來源: OrangeBot · 熱度: OrangeBot 显示 109.3k weekly installs、235 stars。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

### 產業能力與合規

醫療、可訪問性、安全、本地化和其他垂直領域 Skill。

- **[XLSX](https://orangebot.ai/s/xlsx)**  
  Excel 电子表格 Skill，用于建立、编辑、分析 `.xlsx` 文件，支持公式、格式化、資料分析和可视化。適合财务报表、运营看板、研究資料表和办公自動化。  
  標籤: `Documents` `Fintech` `Data Analysis`  
  來源: OrangeBot · 熱度: OrangeBot 显示 38.2k weekly installs；`anthropics/skills` 仓库约 159.2k stars。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[MCP Builder](https://skillsmp.com/zh/creators/anthropics/skills/skills-mcp-builder)**  
  MCP 服务器构建 Skill，指导 Claude Code 用 Python FastMCP 或 TypeScript MCP SDK 建立高品質 MCP 服务，把外部 API 和資料源接入 Agent。適合工具集成、企业内部系统和 AI 應用平台扩展。  
  標籤: `Coding` `AI Integration` `DevOps`  
  來源: OrangeBot · 熱度: OrangeBot 显示 28.4k weekly installs；SkillsMP 页面显示 157.2k stars、18.5k forks。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Writing Skills](https://orangebot.ai/s/writing-skills)**  
  Skill 写作 Skill，教 Claude Code 如何编写、迭代和优化 `SKILL.md`，包括触发条件、示例、脚本边界和安全注意事项。適合團隊沉淀工作流和构建自定义技能库。  
  標籤: `AI Agent` `Knowledge Engineering` `Tooling`  
  來源: OrangeBot · 熱度: OrangeBot 显示 26.5k weekly installs；Superpowers 元技能能力。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Azure AI](https://orangebot.ai/s/azure-ai)**  
  Azure AI 服务集成 Skill，覆盖 AI Search、Speech、OpenAI 和多语言 SDK，支持搜索、语音转写、语音合成和语义检索。適合企业 AI 應用、知识库和语音产品。  
  標籤: `Cloud` `AI/ML` `Enterprise`  
  來源: OrangeBot · 熱度: OrangeBot 显示 103.7k weekly installs、163 stars；Microsoft 官方 Azure 技能生态。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Azure Deploy](https://orangebot.ai/s/azure-deploy)**  
  Azure 部署 Skill，使用 azd 和 Terraform 執行部署，并带错误恢复与部署后验证。適合云原生應用、企业系统和全球化服务发布。  
  標籤: `DevOps` `Cloud` `Coding`  
  來源: OrangeBot · 熱度: OrangeBot 显示 103.3k weekly installs、163 stars。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Azure Diagnostics](https://orangebot.ai/s/azure-diagnostics)**  
  Azure 诊断 Skill，用于排查 Container Apps、Function Apps 和 AKS 问题，结合 MCP 工具做 AI 辅助诊断。適合生产运维、SRE 和云故障排查。  
  標籤: `DevOps` `Observability` `Cloud`  
  來源: OrangeBot · 熱度: OrangeBot 显示 103.2k weekly installs、163 stars。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Azure Observability](https://orangebot.ai/s/azure-observability)**  
  Azure 可观测性 Skill，访问 Azure Monitor 指标、Application Insights APM 和 Log Analytics KQL 查询。適合监控告警、性能分析和线上问题定位。  
  標籤: `Observability` `DevOps` `Enterprise`  
  來源: OrangeBot · 熱度: OrangeBot 显示 102.2k weekly installs、163 stars。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Claude API](https://orangebot.ai/s/claude-api)**  
  Claude API 参考 Skill，覆盖模型 ID、定价、流式、工具调用、MCP、Agent、缓存和 token 计数。適合接入 Claude/Anthropic 产品的開發者，避免使用过时 API 信息。  
  標籤: `Coding` `Claude API` `AI Integration`  
  來源: OrangeBot · 熱度: OrangeBot 显示 7.9k weekly installs；Anthropic 官方 API 参考技能。  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[a11y-audit](https://skills.cat/skills/alirezarezvani/claude-skills/a11y-audit)**  
  无障碍审计 Skill，扫描并修复 WCAG 2.2 Level A/AA 违规项，支持 React、Next.js、Vue、Angular、Svelte 和原生 HTML，并可生成合规报告。適合前端上线前審查和 CI/CD 无障碍门禁。  
  標籤: `Frontend` `Compliance` `UX`  
  來源: SkillsCat · 熱度: SkillsCat 显示 21.5k token 热度；`alirezarezvani/claude-skills` 仓库约 21.5k stars。  
  安裝: `npx skillscat add alirezarezvani/claude-skills/a11y-audit`  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Trail of Bits Security Skills](https://github.com/trailofbits/skills)**  
  Trail of Bits 安全 Skill 集合，覆盖 CodeQL/Semgrep 静态分析、变体分析、程式碼审计和漏洞检测。適合安全评审、开源维护和上线前安全加固。  
  標籤: `Security` `Coding` `Compliance`  
  來源: GitHub trailofbits · 熱度: `trailofbits/skills` 仓库约 6.0k stars；awesome-claude-skills 重点推荐的安全技能生态。  
  安裝: `npx skills add https://github.com/trailofbits/skills -a claude-code -g`  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

- **[Claude Scientific Skills](https://github.com/K-Dense-AI/claude-scientific-skills)**  
  科学计算 Skill 合集，覆盖生物信息学、化学、医学统计、文献检索和科学資料库等专用工作流。適合科研、医疗資料分析和学术计算场景。  
  標籤: `Research` `Healthcare` `Data Analysis`  
  來源: GitHub K-Dense-AI · 熱度: `K-Dense-AI/claude-scientific-skills` 仓库约 30.4k stars；社区最大科学技能库之一。  
  安裝: `npx skills add https://github.com/K-Dense-AI/claude-scientific-skills -a claude-code -g`  
  注意: 预装前需審查 SKILL.md、许可证、外部 API Key、网络访问、命令執行和文件写入权限。

## 自訂 Skill 指南

- **[自訂 Skill 指南 →](GUIDE_tw.md)** — 學習如何建立、改編並安裝你自己的 Claude Code Skill。

## 如何貢獻

- 透過 [Submit a Skill](https://github.com/flaqai/awesome_claude_code_skills/issues/new?template=submit-skill.yml) Issue 提交，請提供可訪問連結、簡短介紹、分類、來源平台和熱度依據。
- 中文原生 Skill 請使用 [Submit a Chinese-Native Skill](https://github.com/flaqai/awesome_claude_code_skills/issues/new?template=submit-chinese-skill.yml) 專用模板。
- 如果 Skill 需要 API Key、瀏覽器控制、命令執行，或涉及醫療/金融/法律等敏感場景，請明確標註。

## 收錄標準

- 連結必須可訪問，不能是 legacy 錯誤頁。
- Skill 應該對 Claude Code 有用，或容易改造成 Claude Code 工作流。
- 條目需要有清晰用途和來源平台。
- 優先收錄高使用量、高下載量、官方精選或高 stars 條目。
- 高風險領域和外部服務依賴必須明確標註。

## 授權

本倉庫依照倉庫授權發布。Skill 名稱和連結內容歸各自所有者所有。

## 致謝

感謝各類 Skill 目錄、開源維護者和 Claude Code 社群，讓可復用 Agent 工作流更容易被發現。

## 推薦的開源專案

- [flaqai/Awesome_SEO_Writing_Skill](https://github.com/flaqai/Awesome_SEO_Writing_Skill)
- [flaqai/awesome_claude_code_skills](https://github.com/flaqai/awesome_claude_code_skills)
- [flaqai/awesome_codex_skills](https://github.com/flaqai/awesome_codex_skills)
- [flaqai/flaq-saas-template](https://github.com/flaqai/flaq-saas-template)

---

> 本文檔由 `data/skills.json` 生成。請編輯資料檔後執行 `npm run generate:all`。
