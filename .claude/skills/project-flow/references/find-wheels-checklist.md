# 寻找轮子 — 复用优先检查清单

> 用于 Phase 1.5。在写任何代码之前，先搜索现成方案。Buy > Fork > Build。

---

## 搜索维度（6 个，每个必须搜）

### 1. 整体方案
搜索是否有完整的开源项目/SaaS 直接覆盖 60%+ 需求：

```
搜索关键词模板:
- "[项目描述] open source project github"
- "[项目描述] SaaS platform 2026"
- "best open source [项目类型] 2026"
- "[项目类型] self-hosted github"
```

### 2. 身份认证
搜索现成的登录/注册/权限管理方案：

```
常见可复用方案:
- Auth0 / Clerk / Firebase Auth / Supabase Auth（SaaS）
- NextAuth.js / Lucia Auth（开源库）
- Keycloak（企业级开源 IAM）
```

### 3. 数据存储
搜索适合的数据存储方案：

```
常见可复用方案:
- Supabase / Firebase（自带数据库 + API 的后端服务）
- Airtable / Notion API（轻量级数据管理，适合简单 CRUD）
- n8n / Zapier（无代码集成平台）
```

### 4. 核心业务
每个 Must have 功能，搜索是否有现成的库/服务/API：

```
搜索关键词模板:
- "[功能描述] API service"
- "[功能描述] npm package"
- "[功能描述] open source library github"
- "[功能描述] SDK integration"
```

### 5. UI/前端
搜索现成的模板/组件库/页面脚手架：

```
常见可复用方案:
- shadcn/ui blocks / Tailwind UI / Flowbite（UI 组件 + 页面模板）
- Vercel Templates / Next.js Examples（项目脚手架）
- TDesign Starter（管理后台模板）
- Tabler / AdminLTE（开源后台模板）
```

### 6. 运维部署
搜索现成的部署/监控/日志方案：

```
常见可复用方案:
- Vercel / Netlify / Railway / Fly.io（全托管部署）
- Sentry / Logflare（错误追踪和日志）
- UptimeRobot / Better Stack（监控和告警）
- Plausible / Umami（开源分析）
```

---

## 评估矩阵模板

对每个候选方案填写：

| 候选方案 | 匹配度 | 许可证 | 活跃度 (⭐1-5) | 集成难度 | 定制空间 | 成本 | 结论 |
|----------|--------|--------|---------------|----------|----------|------|------|
| [名称]   | X%     | [许可证] | [1-5]       | 低/中/高  | 低/中/高  | $X/月 | BUY/FORK/SKIP |

### 结论判定规则

| 条件 | 结论 | 行动 |
|------|------|------|
| 匹配度 ≥80% + 许可证友好 + 活跃度 ≥4 | **BUY** | 直接使用，不自己开发 |
| 匹配度 60-80% + 许可证友好 + 活跃度 ≥3 | **FORK** | Fork 后定制化开发 |
| 匹配度 <60% 但某子功能可复用 | **IMPORT** | 作为依赖引入该子功能 |
| 匹配度 <40% 或无许可证/不活跃 | **SKIP** | 自己开发 |

---

## 许可证速查

| 许可证 | 可用性 | 注意事项 |
|--------|--------|----------|
| MIT | ✅ 完全可用 | 无限制 |
| Apache 2.0 | ✅ 完全可用 | 含专利授权 |
| BSD 2/3-Clause | ✅ 完全可用 | 无限制 |
| GPL v2/v3 | ⚠️ 谨慎 | 修改后必须开源。SaaS 内用通常安全（AGPL 才影响 SaaS） |
| AGPL | ❌ 避免 | 即使用在 SaaS 后端也要开源 |
| 无许可证 | ❌ 不可用 | 默认保留所有权利，法律上不能使用 |
| Business Source License (BSL) | ⚠️ 谨慎 | 通常有时间限制（如 MariaDB BSL 过期后变 GPL），需读具体条款 |

---

## 常见决策陷阱

| 陷阱 | 预防 |
|------|------|
| "别人写的代码质量不行" | 看 GitHub Issues 和 PR 质量而非 Star 数。成熟的社区项目经过了数百个生产环境的检验。 |
| "引入外部依赖 = 增加维护负担" | 自己写的代码也需要维护。外部依赖的维护由社区分摊，你自己写的只有你一个人维护。 |
| "Fork 后就和上游没关系了" | 选活跃维护的项目，定制部分尽量提 PR 回上游。定期 rebase 上游更新。 |
| "SaaS 太贵了，自己写零成本" | 算开发时间成本。$29/月的 SaaS = 省了至少 2 周开发时间 ≈ 省了数万元。 |
| "这个库太大，我只需要其中一个小功能" | 看是否支持 tree-shaking 或按需导入。很多库的"太大"是误传（实际打包后很小）。 |
