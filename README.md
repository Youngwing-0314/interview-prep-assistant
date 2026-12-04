# AI Interview Prep Assistant

一个帮我准备技术面试的工具：记录 LeetCode 刷题，用 AI 找出薄弱题型、推荐下一题、模拟面试追问。

## 功能
- 记录刷题：题名、题型、难度、用时、卡在哪
- AI 分析：找出薄弱题型，生成报告
- 推荐下一题 + 进度图表
- 模拟面试：AI 针对我的解法追问

## 技术栈（暂定，等 TRACKER-96 确认）
- 后端：FastAPI + PostgreSQL
- 前端：React
- 登录：Supabase
- CI：GitHub Actions
- 部署：Render（后端）、Vercel（前端）

## 里程碑（约 12 周，两周一个 sprint）
1. Foundations：定技术栈、设计文档、项目骨架
2. Data & backend：CRUD、数据库表、单元测试
3. AI integration：错题分析、薄弱点报告
4. 推荐和进度图表
5. 模拟面试：AI 追问
6. 上线：部署、README、demo 视频

## 开发流程
- 任务在 Tracker 上管理，epic 是 TRACKER-89
- 分支名：TRACKER-<编号>-简短描述
- 每个改动开 PR，由 mentor review 后合并
