# 部署前检查清单

> 用于 Phase 7（部署上线）。分三个部分：代码质量、产品完整性、安全。Agent 逐项检查并报告结果。

---

## Part 1: 代码质量

```
□ 全量测试通过（附测试摘要：X 个测试，Y 个通过，0 个失败）
□ 代码 lint 无错误（运行 lint 命令，确认输出为空或只有 warnings）
□ 构建成功（运行 build 命令，确认 exit code = 0）
□ 环境变量/密钥配置完整
  - 检查方式：grep 所有代码中的 process.env / import.meta.env
  - 确认每个环境变量在 .env.production 或部署平台中已配置
  - 确认没有默认值/fallback 值是真实密钥
□ 数据库迁移脚本已准备
  - 运行迁移脚本到空数据库测试能成功
□ 回滚方案已确认
  - Vercel: 每次部署自动生成可一键回滚的 previous deployment
  - Railway: Settings → Deployments → Rollback
  - 微信云开发: 云函数版本管理支持回退
  - 手动部署: 保留上一个版本的构建产物或 Docker image tag
```

## Part 2: 产品完整性（Agent 容易遗漏的非功能项）

```
□ favicon 已设置
  - 检查方式: 打开 <域名>/favicon.ico → 确认返回图标文件（非 404）
□ Open Graph 标签已配置
  - 检查方式: 查看页面 <head> 中是否有 og:title, og:description, og:image
  - 测试: 在微信/Telegram/iMessage 中粘贴链接 → 确认有标题+描述+缩略图
□ 页面 <title> 每个页面独立设置
  - 检查方式: 遍历所有页面，确认 <title> 内容不同且描述准确
□ 移动端响应式已适配
  - 检查方式: 浏览器 DevTools 切换到 375px (iPhone) 宽度，逐页检查
□ 图片有 alt 文本
  - 检查方式: grep <img 标签，确认有 alt 属性
□ 没有占位文字残留
  - 搜索关键词: 'xxxx', 'TODO', 'FIXME', 'test', 'Lorem ipsum', 'placeholder', '{{', '占位'
  - 确认 0 匹配
□ 没有 console 报错
  - 打开浏览器 Console，确认没有红色报错
  - 确认没有黄色的 warning（特别关注 React key warning、deprecated API）
□ 没有死链接（404）
  - 检查方式: 点击所有导航链接、footer 链接，确认没有链到 404 页面
□ 404 页面已就绪
  - 访问一个不存在 URL → 确认显示自定义 404 页面（非浏览器默认或空白）
□ sitemap.xml 和 robots.txt 已生成（非必须，但对 SEO 重要）
```

## Part 3: 安全

参照 `references/security-checklist.md` 中 Phase 7 部分。

## 常见部署平台回滚方式

| 平台 | 回滚方式 |
|------|----------|
| Vercel | 在 Deployments 列表中选择上一个成功的部署 → "Promote to Production" |
| Railway | Settings → Deployments → 点击上一个部署的 "Rollback" |
| Netlify | Deploys → 选择上一个部署 → "Publish deploy" |
| Cloudflare Pages | 在 Deployments 列表中选择上一个 → "Rollback to this deployment" |
| 微信云开发 | 云函数 → 版本管理 → 选择上一个版本回退 |

---

## 检查结果模板

Agent 在部署前应输出此格式：

```
## 部署前检查报告

### 代码质量: ✅ 全部通过
- 全量测试: 47/47 通过
- Lint: 0 errors, 0 warnings
- 构建: 成功 (exit 0)
- 环境变量: 8/8 已配置
- 数据库迁移: 成功
- 回滚方案: Vercel 一键回滚

### 产品完整性: ✅ 全部通过
- favicon: ✅
- OG 标签: ✅
- 页面 title: ✅ (5 个页面独立设置)
- 移动端: ✅ (375px 适配)
- 图片 alt: ✅
- 占位文字: ✅ (0 残留)
- Console: ✅ (0 报错)
- 死链接: ✅ (0 个)
- 404 页面: ✅
- sitemap/robots: ✅

### 安全: ✅ 全部通过
- HTTPS: ✅
- CSP: ✅
- Debug 关闭: ✅
- 错误页面: ✅ (不暴露堆栈)

### 结论: 可以部署到 Staging
```
