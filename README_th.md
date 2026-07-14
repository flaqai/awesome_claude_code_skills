# Awesome Claude Code Skills

> ดูแลโดย [Flaq.ai](https://flaq.ai) — แพลตฟอร์มสร้างสรรค์ AI-native สำหรับภาพ วิดีโอ และแชต

[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)
[![GitHub stars](https://img.shields.io/github/stars/flaqai/awesome_claude_code_skills?style=social)](https://github.com/flaqai/awesome_claude_code_skills)
[![Submit Skills via Issues](https://img.shields.io/badge/Submit%20Skills-via%20Issues-brightgreen.svg)](https://github.com/flaqai/awesome_claude_code_skills/issues/new?template=submit-skill.yml)

> รายการ Claude Code Skill แบบคัดสรรหลายภาษา สำหรับงานสร้างสรรค์ โค้ด อัตโนมัติ เอกสาร และ workflow เฉพาะอุตสาหกรรม

> Skill ถูกรวบรวมจาก directory และ repository สาธารณะเพื่อการค้นพบและการเรียนรู้ หากลิงก์เสียหรือต้องการให้ลบ โปรดเปิด issue

> **[คู่มือ Custom Skill →](GUIDE_th.md)** เรียนรู้วิธีสร้าง ปรับ และติดตั้ง Claude Code Skill ของคุณเอง

---

[![English](https://img.shields.io/badge/English-View-lightgrey)](README.md) [![简体中文](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-View-lightgrey)](README_zh.md) [![繁體中文](https://img.shields.io/badge/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-View-lightgrey)](README_tw.md) [![日本語](https://img.shields.io/badge/%E6%97%A5%E6%9C%AC%E8%AA%9E-View-lightgrey)](README_ja.md) [![한국어](https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-View-lightgrey)](README_ko.md) [![ไทย](https://img.shields.io/badge/%E0%B9%84%E0%B8%97%E0%B8%A2-Current-brightgreen)](README_th.md) [![Tiếng Việt](https://img.shields.io/badge/Ti%E1%BA%BFng%20Vi%E1%BB%87t-View-lightgrey)](README_vi.md) [![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-View-lightgrey)](README_id.md) [![Español](https://img.shields.io/badge/Espa%C3%B1ol-View-lightgrey)](README_es.md) [![Français](https://img.shields.io/badge/Fran%C3%A7ais-View-lightgrey)](README_fr.md) [![Deutsch](https://img.shields.io/badge/Deutsch-View-lightgrey)](README_de.md) [![Italiano](https://img.shields.io/badge/Italiano-View-lightgrey)](README_it.md) [![Português](https://img.shields.io/badge/Portugu%C3%AAs-View-lightgrey)](README_pt.md) [![Русский](https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-View-lightgrey)](README_ru.md) [![العربية](https://img.shields.io/badge/%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-View-lightgrey)](README_ar.md)

---

## สารบัญ

- [ทำไมต้องมีรายการนี้](#ทำไมต้องมีรายการนี้)
- [ดูตามหมวดหมู่](#ดูตามหมวดหมู่)
- [สถิติ](#สถิติ)
- [Skill แนะนำ](#skill-แนะนำ)
- [Skill ทั้งหมด](#skill-ทั้งหมด)
- [คู่มือ Custom Skill](#คู่มือ-custom-skill)
- [วิธีมีส่วนร่วม](#วิธีมีส่วนร่วม)
- [เกณฑ์การคัดเลือก](#เกณฑ์การคัดเลือก)
- [สัญญาอนุญาต](#สัญญาอนุญาต)
- [ขอบคุณ](#ขอบคุณ)
- [โปรเจกต์โอเพนซอร์สแนะนำ](#โปรเจกต์โอเพนซอร์สแนะนำ)

## ทำไมต้องมีรายการนี้

- Claude Code Skill มีประโยชน์ที่สุดเมื่อผู้ใช้หา workflow ที่เหมาะกับงานได้อย่างรวดเร็ว
- โปรเจกต์นี้คัดสรร Skill ที่ใช้ได้จริง จัดตาม use case และบันทึกลิงก์ แหล่งที่มา ตัวชี้วัดความนิยม และข้อควรระวังก่อนติดตั้ง

## ดูตามหมวดหมู่

- [เครื่องมือเอเจนต์](#เครื่องมือเอเจนต์) - สกิลพื้นฐานที่ช่วยให้ Claude Code ค้นหา ผสมผสาน หรือสร้าง Skill อื่น ๆ
- [การเขียนโค้ดและฟรอนต์เอนด์](#การเขียนโค้ดและฟรอนต์เอนด์) - Skill สำหรับฟรอนต์เอนด์ UI การ deploy การเข้าใจ repo และ workflow วิศวกรรม
- [งานสร้างสรรค์และสื่อ](#งานสร้างสรรค์และสื่อ) - Skill สร้างสรรค์สำหรับภาพ เสียง วิดีโอ ภาพการตลาด และการผลิตสื่อ
- [ระบบอัตโนมัติของเบราว์เซอร์และการทดสอบ](#ระบบอัตโนมัติของเบราว์เซอร์และการทดสอบ) - Skill สำหรับควบคุมเบราว์เซอร์ จับภาพหน้าจอ ตรวจ UI และตรวจสอบ interaction
- [เอกสารและงานนำเสนอ](#เอกสารและงานนำเสนอ) - Skill สำหรับ PDF สไลด์ รายงาน ข้อเสนอ และเอกสารที่มีโครงสร้าง
- [ข้อมูลและการแสดงผล](#ข้อมูลและการแสดงผล) - Skill สำหรับกราฟ คำอธิบายภาพ วิเคราะห์ และเล่าเรื่องด้วยข้อมูล
- [การตลาดและการเติบโต](#การตลาดและการเติบโต) - Skill สำหรับ SEO คอนเทนต์เปิดตัว แคมเปญ และ workflow การเติบโต
- [อุตสาหกรรมและการปฏิบัติตามข้อกำหนด](#อุตสาหกรรมและการปฏิบัติตามข้อกำหนด) - Skill เฉพาะทาง เช่น สุขภาพ accessibility ความปลอดภัย และ localization

## สถิติ

| Metric | Count |
|---|---:|
| จำนวน Skill | 48 |
| จำนวนหมวดหมู่ | 8 |
| อัปเดตล่าสุด | 2026-07-14 |

## Skill แนะนำ

- **[Using Superpowers](https://orangebot.ai/s/using-superpowers)**  
  Using Superpowers เป็น a coding and frontend skill focused on AI Agent, Engineering Collaboration, Tooling. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `AI Agent` `Engineering Collaboration` `Tooling`  
  แหล่งที่มา: OrangeBot · ความนิยม: Using Superpowers เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Using Superpowers เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Test-Driven Development](https://orangebot.ai/s/test-driven-development)**  
  Test-Driven Development เป็น a browser automation and testing skill focused on Coding, Testing, Quality Assurance. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Coding` `Testing` `Quality Assurance`  
  แหล่งที่มา: OrangeBot · ความนิยม: Test-Driven Development เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Test-Driven Development เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[XLSX](https://orangebot.ai/s/xlsx)**  
  XLSX เป็น a industry and compliance skill focused on Documents, Fintech, Data Analysis. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Documents` `Fintech` `Data Analysis`  
  แหล่งที่มา: OrangeBot · ความนิยม: XLSX เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: XLSX เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Webapp Testing](https://orangebot.ai/s/webapp-testing)**  
  Webapp Testing เป็น a browser automation and testing skill focused on Coding, Testing, Frontend. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Coding` `Testing` `Frontend`  
  แหล่งที่มา: OrangeBot · ความนิยม: Webapp Testing เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Webapp Testing เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[MCP Builder](https://skillsmp.com/zh/creators/anthropics/skills/skills-mcp-builder)**  
  MCP Builder เป็น a industry and compliance skill focused on Coding, AI Integration, DevOps. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Coding` `AI Integration` `DevOps`  
  แหล่งที่มา: OrangeBot · ความนิยม: MCP Builder เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: MCP Builder เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Vercel Composition Patterns](https://orangebot.ai/s/vercel-composition-patterns)**  
  Vercel Composition Patterns เป็น a documents and presentations skill focused on Coding, Frontend, Architecture. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Coding` `Frontend` `Architecture`  
  แหล่งที่มา: OrangeBot · ความนิยม: Vercel Composition Patterns เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Vercel Composition Patterns เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Epic Design](https://skills.cat/skills/alirezarezvani/claude-skills/epic-design)**  
  Epic Design เป็น a creative media skill focused on Creative, UI/UX, Frontend Motion. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Creative` `UI/UX` `Frontend Motion`  
  แหล่งที่มา: SkillsCat · ความนิยม: Epic Design เป็น High-visibility public listing from SkillsCat; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  ติดตั้ง: `npx skillscat add alirezarezvani/claude-skills/epic-design`  
  หมายเหตุ: Epic Design เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Algorithmic Art](https://orangebot.ai/s/algorithmic-art)**  
  Algorithmic Art เป็น a creative media skill focused on Creative, Coding, Media Design. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Creative` `Coding` `Media Design`  
  แหล่งที่มา: OrangeBot · ความนิยม: Algorithmic Art เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Algorithmic Art เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Web Artifacts Builder](https://orangebot.ai/s/web-artifacts-builder)**  
  Web Artifacts Builder เป็น a creative media skill focused on Frontend, UI/UX, Prototyping. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Frontend` `UI/UX` `Prototyping`  
  แหล่งที่มา: OrangeBot · ความนิยม: Web Artifacts Builder เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Web Artifacts Builder เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Claude API](https://orangebot.ai/s/claude-api)**  
  Claude API เป็น a industry and compliance skill focused on Coding, Claude API, AI Integration. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Coding` `Claude API` `AI Integration`  
  แหล่งที่มา: OrangeBot · ความนิยม: Claude API เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Claude API เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Firecrawl CLI](https://orangebot.ai/s/firecrawl)**  
  Firecrawl CLI เป็น a data and visualization skill focused on Research, Data Collection, Browser Automation. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Research` `Data Collection` `Browser Automation`  
  แหล่งที่มา: OrangeBot · ความนิยม: Firecrawl CLI เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Firecrawl CLI เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Handoff](https://skills.sh/mattpocock/skills/handoff)**  
  Handoff เป็น a agent tooling skill focused on AI Agent, Project Management, Engineering Productivity. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `AI Agent` `Project Management` `Engineering Productivity`  
  แหล่งที่มา: skills.sh · ความนิยม: Handoff เป็น High-visibility public listing from skills.sh; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Handoff เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Trail of Bits Security Skills](https://github.com/trailofbits/skills)**  
  Trail of Bits Security Skills เป็น a industry and compliance skill focused on Security, Coding, Compliance. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Security` `Coding` `Compliance`  
  แหล่งที่มา: GitHub trailofbits · ความนิยม: Trail of Bits Security Skills เป็น High-visibility public listing from GitHub trailofbits; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  ติดตั้ง: `npx skills add https://github.com/trailofbits/skills -a claude-code -g`  
  หมายเหตุ: Trail of Bits Security Skills เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Claude Scientific Skills](https://github.com/K-Dense-AI/claude-scientific-skills)**  
  Claude Scientific Skills เป็น a industry and compliance skill focused on Research, Healthcare, Data Analysis. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Research` `Healthcare` `Data Analysis`  
  แหล่งที่มา: GitHub K-Dense-AI · ความนิยม: Claude Scientific Skills เป็น High-visibility public listing from GitHub K-Dense-AI; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  ติดตั้ง: `npx skills add https://github.com/K-Dense-AI/claude-scientific-skills -a claude-code -g`  
  หมายเหตุ: Claude Scientific Skills เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

## Skill ทั้งหมด

### เครื่องมือเอเจนต์

สกิลพื้นฐานที่ช่วยให้ Claude Code ค้นหา ผสมผสาน หรือสร้าง Skill อื่น ๆ

- **[Handoff](https://skills.sh/mattpocock/skills/handoff)**  
  Handoff เป็น a agent tooling skill focused on AI Agent, Project Management, Engineering Productivity. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `AI Agent` `Project Management` `Engineering Productivity`  
  แหล่งที่มา: skills.sh · ความนิยม: Handoff เป็น High-visibility public listing from skills.sh; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Handoff เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Context Mode](https://github.com/mksglu/context-mode)**  
  Context Mode เป็น a agent tooling skill focused on AI Agent, Debugging, Engineering Productivity. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `AI Agent` `Debugging` `Engineering Productivity`  
  แหล่งที่มา: GitHub mksglu · ความนิยม: Context Mode เป็น High-visibility public listing from GitHub mksglu; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  ติดตั้ง: `npx skills add https://github.com/mksglu/context-mode -a claude-code -g`  
  หมายเหตุ: Context Mode เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

### การเขียนโค้ดและฟรอนต์เอนด์

Skill สำหรับฟรอนต์เอนด์ UI การ deploy การเข้าใจ repo และ workflow วิศวกรรม

- **[Using Superpowers](https://orangebot.ai/s/using-superpowers)**  
  Using Superpowers เป็น a coding and frontend skill focused on AI Agent, Engineering Collaboration, Tooling. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `AI Agent` `Engineering Collaboration` `Tooling`  
  แหล่งที่มา: OrangeBot · ความนิยม: Using Superpowers เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Using Superpowers เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Subagent-Driven Development](https://orangebot.ai/s/subagent-driven-development)**  
  Subagent-Driven Development เป็น a coding and frontend skill focused on AI Agent, Coding, Architecture. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `AI Agent` `Coding` `Architecture`  
  แหล่งที่มา: OrangeBot · ความนิยม: Subagent-Driven Development เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Subagent-Driven Development เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Using Git Worktrees](https://orangebot.ai/s/using-git-worktrees)**  
  Using Git Worktrees เป็น a coding and frontend skill focused on Coding, DevOps, Engineering Productivity. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Coding` `DevOps` `Engineering Productivity`  
  แหล่งที่มา: OrangeBot · ความนิยม: Using Git Worktrees เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Using Git Worktrees เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Dispatching Parallel Agents](https://orangebot.ai/s/dispatching-parallel-agents)**  
  Dispatching Parallel Agents เป็น a coding and frontend skill focused on AI Agent, Coding, Automation. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `AI Agent` `Coding` `Automation`  
  แหล่งที่มา: OrangeBot · ความนิยม: Dispatching Parallel Agents เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Dispatching Parallel Agents เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Finishing a Development Branch](https://orangebot.ai/s/finishing-a-development-branch)**  
  Finishing a Development Branch เป็น a coding and frontend skill focused on Coding, DevOps, Team Collaboration. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Coding` `DevOps` `Team Collaboration`  
  แหล่งที่มา: OrangeBot · ความนิยม: Finishing a Development Branch เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Finishing a Development Branch เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Vercel React Native Skills](https://orangebot.ai/s/vercel-react-native-skills)**  
  Vercel React Native Skills เป็น a coding and frontend skill focused on Mobile Development, Frontend, Performance. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Mobile Development` `Frontend` `Performance`  
  แหล่งที่มา: OrangeBot · ความนิยม: Vercel React Native Skills เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Vercel React Native Skills เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Andrej Karpathy Guidelines](https://github.com/multica-ai/andrej-karpathy-skills)**  
  Andrej Karpathy Guidelines เป็น a coding and frontend skill focused on Coding, AI Agent, Engineering Standards. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Coding` `AI Agent` `Engineering Standards`  
  แหล่งที่มา: GitHub multica-ai · ความนิยม: Andrej Karpathy Guidelines เป็น High-visibility public listing from GitHub multica-ai; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  ติดตั้ง: `npx skills add https://github.com/multica-ai/andrej-karpathy-skills -a claude-code -g`  
  หมายเหตุ: Andrej Karpathy Guidelines เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Get Shit Done](https://github.com/gsd-build/get-shit-done)**  
  Get Shit Done เป็น a coding and frontend skill focused on Project Management, Coding, Product. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Project Management` `Coding` `Product`  
  แหล่งที่มา: GitHub gsd-build · ความนิยม: Get Shit Done เป็น High-visibility public listing from GitHub gsd-build; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  ติดตั้ง: `npx skills add https://github.com/gsd-build/get-shit-done -a claude-code -g`  
  หมายเหตุ: Get Shit Done เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Caveman](https://skills.sh/juliusbrussee/caveman)**  
  Caveman เป็น a coding and frontend skill focused on AI Agent, Engineering Productivity, Cost Optimization. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `AI Agent` `Engineering Productivity` `Cost Optimization`  
  แหล่งที่มา: skills.sh · ความนิยม: Caveman เป็น High-visibility public listing from skills.sh; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Caveman เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Herdr](https://skills.cat/skills/ogulcancelik/herdr)**  
  Herdr เป็น a coding and frontend skill focused on AI Agent, DevOps, Automation. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `AI Agent` `DevOps` `Automation`  
  แหล่งที่มา: SkillsCat · ความนิยม: Herdr เป็น High-visibility public listing from SkillsCat; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Herdr เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

### งานสร้างสรรค์และสื่อ

Skill สร้างสรรค์สำหรับภาพ เสียง วิดีโอ ภาพการตลาด และการผลิตสื่อ

- **[Executing Plans](https://orangebot.ai/s/executing-plans)**  
  Executing Plans เป็น a creative media skill focused on Project Management, Coding, Product. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Project Management` `Coding` `Product`  
  แหล่งที่มา: OrangeBot · ความนิยม: Executing Plans เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Executing Plans เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Infsh CLI](https://orangebot.ai/s/infsh-cli)**  
  Infsh CLI เป็น a creative media skill focused on AIGC, AI Integration, Automation. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `AIGC` `AI Integration` `Automation`  
  แหล่งที่มา: OrangeBot · ความนิยม: Infsh CLI เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Infsh CLI เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Agent Tools](https://orangebot.ai/s/agent-tools)**  
  Agent Tools เป็น a creative media skill focused on AIGC, Automation, AI Agent. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `AIGC` `Automation` `AI Agent`  
  แหล่งที่มา: OrangeBot · ความนิยม: Agent Tools เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Agent Tools เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Epic Design](https://skills.cat/skills/alirezarezvani/claude-skills/epic-design)**  
  Epic Design เป็น a creative media skill focused on Creative, UI/UX, Frontend Motion. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Creative` `UI/UX` `Frontend Motion`  
  แหล่งที่มา: SkillsCat · ความนิยม: Epic Design เป็น High-visibility public listing from SkillsCat; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  ติดตั้ง: `npx skillscat add alirezarezvani/claude-skills/epic-design`  
  หมายเหตุ: Epic Design เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[P Image](https://orangebot.ai/s/p-image)**  
  P Image เป็น a creative media skill focused on Creative, AIGC, Media. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Creative` `AIGC` `Media`  
  แหล่งที่มา: OrangeBot · ความนิยม: P Image เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: P Image เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[ElevenLabs TTS](https://orangebot.ai/s/elevenlabs-tts)**  
  ElevenLabs TTS เป็น a creative media skill focused on Audio, Media, Education. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Audio` `Media` `Education`  
  แหล่งที่มา: OrangeBot · ความนิยม: ElevenLabs TTS เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: ElevenLabs TTS เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Algorithmic Art](https://orangebot.ai/s/algorithmic-art)**  
  Algorithmic Art เป็น a creative media skill focused on Creative, Coding, Media Design. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Creative` `Coding` `Media Design`  
  แหล่งที่มา: OrangeBot · ความนิยม: Algorithmic Art เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Algorithmic Art เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Web Artifacts Builder](https://orangebot.ai/s/web-artifacts-builder)**  
  Web Artifacts Builder เป็น a creative media skill focused on Frontend, UI/UX, Prototyping. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Frontend` `UI/UX` `Prototyping`  
  แหล่งที่มา: OrangeBot · ความนิยม: Web Artifacts Builder เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Web Artifacts Builder เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Theme Factory](https://orangebot.ai/s/theme-factory)**  
  Theme Factory เป็น a creative media skill focused on Design, Frontend, Brand. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Design` `Frontend` `Brand`  
  แหล่งที่มา: OrangeBot · ความนิยม: Theme Factory เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Theme Factory เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Brand Guidelines](https://orangebot.ai/s/brand-guidelines)**  
  Brand Guidelines เป็น a creative media skill focused on Brand, Design, Media. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Brand` `Design` `Media`  
  แหล่งที่มา: OrangeBot · ความนิยม: Brand Guidelines เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Brand Guidelines เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Slack GIF Creator](https://orangebot.ai/s/slack-gif-creator)**  
  Slack GIF Creator เป็น a creative media skill focused on Media, Team Collaboration, Content Creation. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Media` `Team Collaboration` `Content Creation`  
  แหล่งที่มา: OrangeBot · ความนิยม: Slack GIF Creator เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Slack GIF Creator เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Grill Me](https://orangebot.ai/s/grill-me)**  
  Grill Me เป็น a creative media skill focused on Product, Project Management, Coding. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Product` `Project Management` `Coding`  
  แหล่งที่มา: OrangeBot · ความนิยม: Grill Me เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Grill Me เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

### ระบบอัตโนมัติของเบราว์เซอร์และการทดสอบ

Skill สำหรับควบคุมเบราว์เซอร์ จับภาพหน้าจอ ตรวจ UI และตรวจสอบ interaction

- **[Test-Driven Development](https://orangebot.ai/s/test-driven-development)**  
  Test-Driven Development เป็น a browser automation and testing skill focused on Coding, Testing, Quality Assurance. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Coding` `Testing` `Quality Assurance`  
  แหล่งที่มา: OrangeBot · ความนิยม: Test-Driven Development เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Test-Driven Development เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Webapp Testing](https://orangebot.ai/s/webapp-testing)**  
  Webapp Testing เป็น a browser automation and testing skill focused on Coding, Testing, Frontend. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Coding` `Testing` `Frontend`  
  แหล่งที่มา: OrangeBot · ความนิยม: Webapp Testing เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Webapp Testing เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Verification Before Completion](https://orangebot.ai/s/verification-before-completion)**  
  Verification Before Completion เป็น a browser automation and testing skill focused on Testing, Coding, Quality Assurance. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Testing` `Coding` `Quality Assurance`  
  แหล่งที่มา: OrangeBot · ความนิยม: Verification Before Completion เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Verification Before Completion เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Unity MCP Orchestrator](https://skills.cat/skills/coplaydev/unity-mcp/unity-mcp-orchestrator)**  
  Unity MCP Orchestrator เป็น a browser automation and testing skill focused on Game Development, 3D Media, Automation. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Game Development` `3D Media` `Automation`  
  แหล่งที่มา: SkillsCat · ความนิยม: Unity MCP Orchestrator เป็น High-visibility public listing from SkillsCat; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  ติดตั้ง: `npx skillscat add coplaydev/unity-mcp/unity-mcp-orchestrator`  
  หมายเหตุ: Unity MCP Orchestrator เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

### เอกสารและงานนำเสนอ

Skill สำหรับ PDF สไลด์ รายงาน ข้อเสนอ และเอกสารที่มีโครงสร้าง

- **[Requesting Code Review](https://orangebot.ai/s/requesting-code-review)**  
  Requesting Code Review เป็น a documents and presentations skill focused on Coding, Code Review, Open Source. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Coding` `Code Review` `Open Source`  
  แหล่งที่มา: OrangeBot · ความนิยม: Requesting Code Review เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Requesting Code Review เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Receiving Code Review](https://orangebot.ai/s/receiving-code-review)**  
  Receiving Code Review เป็น a documents and presentations skill focused on Coding, Code Review, Team Collaboration. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Coding` `Code Review` `Team Collaboration`  
  แหล่งที่มา: OrangeBot · ความนิยม: Receiving Code Review เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Receiving Code Review เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Vercel Composition Patterns](https://orangebot.ai/s/vercel-composition-patterns)**  
  Vercel Composition Patterns เป็น a documents and presentations skill focused on Coding, Frontend, Architecture. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Coding` `Frontend` `Architecture`  
  แหล่งที่มา: OrangeBot · ความนิยม: Vercel Composition Patterns เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Vercel Composition Patterns เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Frontend Slides](https://orangebot.ai/s/frontend-slides)**  
  Frontend Slides เป็น a documents and presentations skill focused on Creative, Presentation Design, Frontend. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Creative` `Presentation Design` `Frontend`  
  แหล่งที่มา: OrangeBot · ความนิยม: Frontend Slides เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Frontend Slides เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Internal Comms](https://orangebot.ai/s/internal-comms)**  
  Internal Comms เป็น a documents and presentations skill focused on Enterprise, Content, Team Collaboration. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Enterprise` `Content` `Team Collaboration`  
  แหล่งที่มา: OrangeBot · ความนิยม: Internal Comms เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Internal Comms เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

### ข้อมูลและการแสดงผล

Skill สำหรับกราฟ คำอธิบายภาพ วิเคราะห์ และเล่าเรื่องด้วยข้อมูล

- **[Remotion Render](https://orangebot.ai/s/remotion-render)**  
  Remotion Render เป็น a data and visualization skill focused on Video, Coding, AIGC Production. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Video` `Coding` `AIGC Production`  
  แหล่งที่มา: OrangeBot · ความนิยม: Remotion Render เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Remotion Render เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Doc Coauthoring](https://orangebot.ai/s/doc-coauthoring)**  
  Doc Coauthoring เป็น a data and visualization skill focused on Documents, Knowledge Management, Enterprise. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Documents` `Knowledge Management` `Enterprise`  
  แหล่งที่มา: OrangeBot · ความนิยม: Doc Coauthoring เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Doc Coauthoring เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Firecrawl CLI](https://orangebot.ai/s/firecrawl)**  
  Firecrawl CLI เป็น a data and visualization skill focused on Research, Data Collection, Browser Automation. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Research` `Data Collection` `Browser Automation`  
  แหล่งที่มา: OrangeBot · ความนิยม: Firecrawl CLI เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Firecrawl CLI เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

### การตลาดและการเติบโต

Skill สำหรับ SEO คอนเทนต์เปิดตัว แคมเปญ และ workflow การเติบโต

- **[Twitter Automation](https://orangebot.ai/s/twitter-automation)**  
  Twitter Automation เป็น a marketing and growth skill focused on Marketing, Social Media, Automation. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Marketing` `Social Media` `Automation`  
  แหล่งที่มา: OrangeBot · ความนิยม: Twitter Automation เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Twitter Automation เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

### อุตสาหกรรมและการปฏิบัติตามข้อกำหนด

Skill เฉพาะทาง เช่น สุขภาพ accessibility ความปลอดภัย และ localization

- **[XLSX](https://orangebot.ai/s/xlsx)**  
  XLSX เป็น a industry and compliance skill focused on Documents, Fintech, Data Analysis. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Documents` `Fintech` `Data Analysis`  
  แหล่งที่มา: OrangeBot · ความนิยม: XLSX เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: XLSX เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[MCP Builder](https://skillsmp.com/zh/creators/anthropics/skills/skills-mcp-builder)**  
  MCP Builder เป็น a industry and compliance skill focused on Coding, AI Integration, DevOps. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Coding` `AI Integration` `DevOps`  
  แหล่งที่มา: OrangeBot · ความนิยม: MCP Builder เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: MCP Builder เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Writing Skills](https://orangebot.ai/s/writing-skills)**  
  Writing Skills เป็น a industry and compliance skill focused on AI Agent, Knowledge Engineering, Tooling. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `AI Agent` `Knowledge Engineering` `Tooling`  
  แหล่งที่มา: OrangeBot · ความนิยม: Writing Skills เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Writing Skills เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Azure AI](https://orangebot.ai/s/azure-ai)**  
  Azure AI เป็น a industry and compliance skill focused on Cloud, AI/ML, Enterprise. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Cloud` `AI/ML` `Enterprise`  
  แหล่งที่มา: OrangeBot · ความนิยม: Azure AI เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Azure AI เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Azure Deploy](https://orangebot.ai/s/azure-deploy)**  
  Azure Deploy เป็น a industry and compliance skill focused on DevOps, Cloud, Coding. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `DevOps` `Cloud` `Coding`  
  แหล่งที่มา: OrangeBot · ความนิยม: Azure Deploy เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Azure Deploy เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Azure Diagnostics](https://orangebot.ai/s/azure-diagnostics)**  
  Azure Diagnostics เป็น a industry and compliance skill focused on DevOps, Observability, Cloud. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `DevOps` `Observability` `Cloud`  
  แหล่งที่มา: OrangeBot · ความนิยม: Azure Diagnostics เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Azure Diagnostics เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Azure Observability](https://orangebot.ai/s/azure-observability)**  
  Azure Observability เป็น a industry and compliance skill focused on Observability, DevOps, Enterprise. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Observability` `DevOps` `Enterprise`  
  แหล่งที่มา: OrangeBot · ความนิยม: Azure Observability เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Azure Observability เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Claude API](https://orangebot.ai/s/claude-api)**  
  Claude API เป็น a industry and compliance skill focused on Coding, Claude API, AI Integration. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Coding` `Claude API` `AI Integration`  
  แหล่งที่มา: OrangeBot · ความนิยม: Claude API เป็น High-visibility public listing from OrangeBot; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  หมายเหตุ: Claude API เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[a11y-audit](https://skills.cat/skills/alirezarezvani/claude-skills/a11y-audit)**  
  a11y-audit เป็น a industry and compliance skill focused on Frontend, Compliance, UX. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Frontend` `Compliance` `UX`  
  แหล่งที่มา: SkillsCat · ความนิยม: a11y-audit เป็น High-visibility public listing from SkillsCat; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  ติดตั้ง: `npx skillscat add alirezarezvani/claude-skills/a11y-audit`  
  หมายเหตุ: a11y-audit เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Trail of Bits Security Skills](https://github.com/trailofbits/skills)**  
  Trail of Bits Security Skills เป็น a industry and compliance skill focused on Security, Coding, Compliance. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Security` `Coding` `Compliance`  
  แหล่งที่มา: GitHub trailofbits · ความนิยม: Trail of Bits Security Skills เป็น High-visibility public listing from GitHub trailofbits; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  ติดตั้ง: `npx skills add https://github.com/trailofbits/skills -a claude-code -g`  
  หมายเหตุ: Trail of Bits Security Skills เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

- **[Claude Scientific Skills](https://github.com/K-Dense-AI/claude-scientific-skills)**  
  Claude Scientific Skills เป็น a industry and compliance skill focused on Research, Healthcare, Data Analysis. It was selected for this Claude Code collection because the source research identified it as a high-visibility public skill with practical workflow value. สำหรับ Claude Code  
  แท็ก: `Research` `Healthcare` `Data Analysis`  
  แหล่งที่มา: GitHub K-Dense-AI · ความนิยม: Claude Scientific Skills เป็น High-visibility public listing from GitHub K-Dense-AI; the source research recorded strong usage, stars, downloads, or directory visibility for this skill. สำหรับ Claude Code  
  ติดตั้ง: `npx skills add https://github.com/K-Dense-AI/claude-scientific-skills -a claude-code -g`  
  หมายเหตุ: Claude Scientific Skills เป็น Review SKILL.md, license, API keys, network access, command execution, and file-write permissions before preinstalling. สำหรับ Claude Code

## คู่มือ Custom Skill

- **[คู่มือ Custom Skill →](GUIDE_th.md)** — เรียนรู้วิธีสร้าง ปรับ และติดตั้ง Claude Code Skill ของคุณเอง

## วิธีมีส่วนร่วม

- เปิด [Submit a Skill](https://github.com/flaqai/awesome_claude_code_skills/issues/new?template=submit-skill.yml) issue พร้อมลิงก์ที่เข้าถึงได้ คำอธิบายสั้น หมวดหมู่ แหล่งที่มา และหลักฐานความนิยม
- โปรดระบุหาก Skill ต้องใช้ API key การควบคุมเบราว์เซอร์ การรันคำสั่ง หรือเกี่ยวข้องกับการแพทย์ การเงิน กฎหมาย หรือสิทธิ์อ่อนไหวอื่น ๆ

## เกณฑ์การคัดเลือก

- ลิงก์ต้องเข้าถึงได้และไม่ใช่หน้า legacy error
- Skill ควรมีประโยชน์กับ Claude Code หรือดัดแปลงเป็น workflow ของ Claude Code ได้ง่าย
- รายการควรมี use case และแหล่งที่มาชัดเจน
- ให้ความสำคัญกับรายการที่มี usage/download/official/stars สูง
- โดเมนเสี่ยงและ dependency ภายนอกต้องระบุชัดเจน

## สัญญาอนุญาต

Repository นี้เผยแพร่ภายใต้ license ของ repo ชื่อ Skill และเนื้อหาที่ลิงก์เป็นของเจ้าของเดิม

## ขอบคุณ

ขอบคุณผู้สร้าง skill directory, maintainer open-source และชุมชน Claude Code ที่ทำให้ workflow ของ Agent ค้นหาได้ง่ายขึ้น

## โปรเจกต์โอเพนซอร์สแนะนำ

- [flaqai/Awesome_SEO_Writing_Skill](https://github.com/flaqai/Awesome_SEO_Writing_Skill)
- [flaqai/awesome_claude_code_skills](https://github.com/flaqai/awesome_claude_code_skills)
- [flaqai/awesome_codex_skills](https://github.com/flaqai/awesome_codex_skills)
- [flaqai/flaq-saas-template](https://github.com/flaqai/flaq-saas-template)

---

> README นี้สร้างจาก `data/skills.json` แก้ไขไฟล์ข้อมูลแล้วรัน `npm run generate:all`
