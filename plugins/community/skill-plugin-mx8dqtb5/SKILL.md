---
name: yanhuangdata-design-system
description: 使用炎凰数据官网抽取的品牌 tokens、语气、图像和布局规则生成中文 B2B 数据平台设计。
user-invocable: true
---

# 炎凰数据设计系统

## What is inside

这个技能包包含炎凰数据的结构化品牌源 `brand.json`、规范文档 `DESIGN.md`、执行指南 `BRAND.md`、`colors_and_type.css`、Logo 与官网大图素材、focused preview cards、`ui_kits/app/` 应用界面示例，以及由 Open Design finalize 派生的组件套件和示例页面。

This is a reusable Claude Design skill package: What is inside, Source context, When to use, How to use, and design-system highlights are grounded in the measured source site and preserved local assets.

## Source context

来源站点为 `https://www.yanhuangdata.com/zh-CN`。关键证据包括官网 CSS 变量、Tailwind 基础层、Ant Design 注入样式、官网 header Logo、OG 图、favicon、首屏 banner、产品管线图和功能插画。

源站实测主色为 `#ff792c`，基础字体为 `PingFang SC`，页面结构围绕产品优势、应用场景、用户评价和免费体验/商务报价 CTA 展开。

## When to use this skill

当用户要为炎凰数据生成落地页、产品页、演示文稿、仪表盘、表单、邮件或内部工具 UI 时使用。默认输出中文，保持 B2B 数据平台的专业、克制、技术可信语气。

## How to use

1. 先读取 `DESIGN.md` 和 `BRAND.md`，再读取 `brand.json`。
2. 使用 `#ffffff`、`#f5f5f5`、`#000000`、`#5a5859`、`#d9d9d9`、`#ff792c`、`#d95a1a` 这七个核心色。
3. 字体优先使用 `PingFang SC`，回退到系统 UI、Roboto、Helvetica Neue、Arial、Noto Sans SC。
4. 主视觉优先复用 `imagery/` 中的产品图和功能插画；Logo 优先用 `logos/yhp-logo-black-text.png`。
5. 使用居中容器、1px 边框、6px 基础圆角、轻投影和清晰网格；橙色只做小面积强调和操作入口。
6. 需要快速核对时打开 `preview/` 下的 focused cards；需要应用界面起点时打开 `ui_kits/app/index.html`。

## Design system highlights

- 主色：炎凰橙 `#ff792c`
- Active 强调：深炎凰橙 `#d95a1a`
- 定位：新一代异构数据即时分析平台
- 核心语汇：多源异构数据、读时建模、即时分析、数据接入、日志分析、可观测性、国产化生态
- 典型模块：首屏平台陈述、能力标签、产品管线图、应用场景网格、客户评价卡片、社区版/企业版 CTA

## Design System Highlights

Use a white, measured, B2B data-platform layout; keep orange as a sparse action/highlight color; use PingFang SC for Chinese UI; preserve real product screenshots and YHP logo assets; build from source-backed modules rather than generic SaaS placeholders.

## Provenance

Formalized by Open Design from candidate 444cc772-8c1f-4850-823e-1dbe905792d6.
