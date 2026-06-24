---
title: '自建博客完整指南：从 Halo 到 Astro'
description: '记录从 Docker 部署 Halo、申请免费域名，到最终迁移到 Astro + Vercel 静态站的完整过程。'
pubDate: '2026-06-24'
tags: ['Docker', '博客', '折腾']
---

## 写在前面

本文记录了一次完整的建站折腾之旅：

1. 🐳 Docker 部署 Halo
2. 🌐 申请 eu.org 免费域名
3. 📡 配置 deSEC DNS
4. ⚡ 最终迁移到 **Astro + Vercel** 静态站

最终选择了 Astro + Vercel，因为：**不需要管服务器、不需要固定 IP、零运维。**

## 为什么选择 Astro + Vercel

| 对比项 | Halo（自建） | Astro + Vercel |
|--------|------------|----------------|
| 服务器 | 需要自家 NAS | Vercel 托管 |
| 公网 IP | 需要（或 Tunnel） | 不需要 |
| SSL | 手动配置 | 自动 |
| 维护 | 定期备份、更新 | 推代码就行 |
| 费用 | 电费 + 域名 | 免费 |

## 技术栈

- **框架**: [Astro](https://astro.build) — 现代静态站点生成器
- **托管**: [Vercel](https://vercel.com) — 全球 CDN 部署
- **域名**: `betweenbytes.cn.eu.org` — 免费 eu.org 子域名
- **DNS**: deSEC.io — 免费 DNS 托管
- **编辑器**: VS Code + Markdown

## 站点结构

```
src/
├── content/blog/    ← Markdown 文章
├── layouts/         ← 页面布局
├── pages/           ← 页面
│   ├── index.astro  ← 首页
│   ├── about.astro  ← 关于
│   └── blog/        ← 博客列表
└── components/      ← 可复用组件
```

写文章就是在 `content/blog/` 下新建 `.md` 文件，推送到 GitHub 后自动部署。

## 后续计划

- [ ] 添加更多文章
- [ ] 自定义主题样式
- [ ] 接入评论系统
- [ ] 配置 RSS

---

*本文由 Hermes Agent 协作生成 · 字节之间 © 2026*
