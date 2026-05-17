# Changelog

所有对 Skill 的重大变更都记录在此。

## [2.0.0] - 2026-05-13

### 新增
- **脚本工具链**：`scripts/generate_storyboard.py`（GPT Image 2 生图）、`scripts/generate_video.py`（Seedance 2.0 视频）、`scripts/jianying_draft.py`（剪映草稿自动化）
- **API 接入**：GPT Image 2 兼容 OpenAI `/v1/images/generations`，支持 LXJ/老张/Atlas Cloud/火山方舟等中转站
- **API 接入**：Seedance 2.0 三套提供商（火山引擎/MuAPI/Atlas Cloud），含异步轮询状态机
- **剪映自动化**：集成 pyjianyingdraft、CapCutMate（FastAPI 30+接口）、CapCutAPI 三套方案
- **新增场景**：美食类（food）、旅行类（travel）
- **新增风格**：watercolor/noir/studio/vintage，总计 10 种视觉风格
- **角色一致性**：MuAPI @character 工作流（create_character + consistent_video）
- **完整尺寸表**：5种画幅 × 3种质量（1K/2K/4K）
- **异步轮询**：状态机（queued→running→succeeded/failed/expired）+ 幂等性设计
- **b64_json 处理**：data URI 前缀去除 + padding 补齐
- **环境变量配置**：IMAGE_API_BASE_URL/KEY/MODEL + VIDEO_API_BASE_URL/KEY/MODEL/PROVIDER

### 变更
- SKILL.md 全面重写，从纯提示词文档升级为包含实际可执行脚本的工具链 Skill
- 场景模板从 6 → 8 个
- 风格变体从 7 → 10 个
- 工作流从 4 阶段扩展为 5 阶段（新增 Phase 5 剪映草稿自动化）

### 参考
- [pyJianYingDraft](https://github.com/GuanYixuan/pyJianYingDraft) — 剪映草稿 Python 库
- [capcut-mate](https://github.com/Hommy-master/capcut-mate) — FastAPI 剪映草稿自动化助手（30+ API）
- [CapCutAPI](https://gitee.com/yangshare/CapCutAPI) — 剪映 HTTP API 开源项目
- [seedance-2-api](https://github.com/Anil-matcha/Seedance-2.0-API) — Seedance 2.0 Python SDK（MuAPI）
- 老张 API — GPT Image 2 中转站文档（size/quality 参数兼容性）

## [1.0.0] - 2026-05-13

### 新增
- **六大场景模板**：广告/影视/科普/教程/产品/直播带货，每种场景独立提示词模板
- **GPT Image 2 宫格生图**：万能宫格模板 + 单镜头分镜图模板 + 风格变体切换
- **即梦 Seedance 2.0 视频生成**：三段式 motion_prompt、运镜指南、API 参数参考
- **剪映后处理规范**：操作清单、字幕规范、调色技巧
- **分镜表生成**：GPT 自动拆镜脚本，含质量检查标准
- **完整工作流**：5 阶段流水线（策划→脚本→生图→视频→剪辑）
- **提示词速查卡**（`references/prompt-cheatsheet.md`）
- **踩坑经验 & 最佳实践**（`references/best-practices.md`）

### 架构参考
- [drama-director-skill](https://github.com/kianaliang-dev/drama-director-skill) — 九宫格 + Seedance 单次直出
- [pillar/drama-skill](https://github.com/pillar/drama-skill) — 25 集自动化批量生成
- [draco-skills-collection](https://github.com/dracohu2025-cloud/draco-skills-collection) — Director 模块 + 多幕拼接
- 公众号文章(阿伦AI学习笔记) — 六大场景万能公式
- 木瓜AI (mooko.cn) — 四步工作流 + 提示词模板
- Atlas Cloud — API 参数 + 成本优化
