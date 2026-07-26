# 华神地板 · 常州市华人机房装饰材料有限公司官网

> 常州市华人机房装饰材料有限公司（华神地板 HRFLOOR）品牌形象展示型官网，面向国内 B 端经销商/工程商与 C 端个人装修用户。

- **线上访问**：https://chen01-git.github.io/huaren-floor/
- **品牌主体**：常州市华人机房装饰材料有限公司
- **品牌名称**：华神地板（HRFLOOR）
- **成立时间**：2002 年
- **设计风格**：高端质感工业风 + 黑灰金商务

---

## 一、项目简介

本项目为常州市华人机房装饰材料有限公司的官方网站，定位为品牌形象展示型门户，承接品牌展示、产品浏览、案例参考与销售线索收集。

### 核心特性

- **5 大页面**：首页、关于我们、产品中心、工程案例、联系我们
- **响应式设计**：适配桌面、平板、移动端三端
- **高端视觉**：黑灰金商务色系 + 衬线字体 + 噪点纹理
- **丰富交互**：滚动渐入动画、数字计数、轮播、表单验证、Modal 详情
- **SEO 友好**：语义化 HTML、独立 meta、Open Graph
- **GitHub Pages 部署**：支持 SPA 路由 fallback

---

## 二、技术栈

| 类别 | 选型 |
|------|------|
| 框架 | React 18 + TypeScript |
| 构建 | Vite 6 |
| 样式 | Tailwind CSS 3 |
| 路由 | React Router DOM 7 |
| 状态 | Zustand 5 |
| 图标 | lucide-react |
| 字体 | Google Fonts（Playfair Display / Cormorant Garamond / Montserrat / Noto Serif SC / Noto Sans SC） |
| 部署 | GitHub Pages（gh-pages 分支） |

---

## 三、项目结构

```
常州华人机房装饰材料/
├── .trae/documents/                 # 产品需求与技术架构文档
│   ├── PRD.md                       # 产品需求文档
│   └── TechnicalArchitecture.md     # 技术架构文档
├── public/                          # 静态资源（构建时复制到 dist）
│   ├── 404.html                     # GitHub Pages SPA 路由 fallback
│   ├── .nojekyll                    # 禁用 Jekyll 处理
│   └── favicon.svg                  # 站点图标
├── src/
│   ├── components/                  # 通用组件
│   │   ├── Navbar.tsx               # 顶部导航（响应式、滚动隐藏、移动端汉堡菜单）
│   │   ├── Footer.tsx               # 页脚（公司信息、快捷链接、备案号）
│   │   ├── Layout.tsx               # 页面布局（Navbar + main + Footer）
│   │   ├── ScrollReveal.tsx         # 滚动渐入动画（IntersectionObserver）
│   │   ├── Counter.tsx              # 数字滚动计数器
│   │   └── SectionTitle.tsx         # 章节标题组件
│   ├── pages/                       # 页面组件
│   │   ├── Home.tsx                 # 首页（9 大模块）
│   │   ├── About.tsx                # 关于我们（6 大模块）
│   │   ├── Products.tsx             # 产品中心（5 大模块）
│   │   ├── Cases.tsx                # 工程案例（3 大模块）
│   │   └── Contact.tsx              # 联系我们（4 大模块）
│   ├── data/                        # 静态数据（集中管理，便于维护）
│   │   ├── company.ts               # 公司信息、认证、历程、优势、评价
│   │   ├── products.ts              # 产品列表、应用场景、产品特色
│   │   └── cases.ts                 # 工程案例、风格分类
│   ├── lib/
│   │   └── utils.ts                 # 工具函数（cn 类名合并）
│   ├── App.tsx                      # 根组件 + 路由配置
│   ├── main.tsx                     # 应用入口
│   └── index.css                    # 全局样式 + Tailwind 指令 + 自定义组件类
├── index.html                       # HTML 入口（含 SEO meta、字体、SPA 恢复脚本）
├── tailwind.config.js               # Tailwind 配置（黑灰金设计系统）
├── vite.config.ts                   # Vite 配置（base path: /huaren-floor/）
├── tsconfig.json                    # TypeScript 配置
├── postcss.config.js                # PostCSS 配置
├── eslint.config.js                 # ESLint 配置
└── package.json                     # 依赖与脚本
```

---

## 四、页面内容详情

### 1. 首页（Home）

| 模块 | 内容 |
|------|------|
| Hero 主视觉 | 全屏背景图 + 品牌 slogan「以匠心造好地板」+ CTA 按钮 |
| 核心数据 | 24 年制造 / 30 国出口 / 100 名团队 / 80 万㎡月产能（计数动画） |
| 应用场景入口 | 5 大场景卡片（客厅/卧室/厨房/卫生间/商业空间） |
| 企业优势 | 环保材质 / 质量认证 / 产能保障 / 全球出口 |
| 产品特色 | 100% 防水 / 0 甲醛 / 商用级耐磨 / 锁扣免胶安装 |
| 资质认证墙 | CE / Floorscore / BV / LEED / ISO 9001 / ISO 14001 |
| 精选案例 | 6 个精选案例缩略图 |
| 客户评价 | 4 条客户评价轮播（经销商/业主/承包商/设计师） |
| CTA | 行动召唤「让华神地板陪伴您的每一个空间」 |

### 2. 关于我们（About）

- Hero 主视觉
- 公司简介（成立 2002 年，24 年制造沉淀）
- 愿景与信念（双卡片对照）
- 24 年发展里程碑（6 个节点时间轴）
- 企业实力（厂房/产能/团队/出口数据）
- CTA

### 3. 产品中心（Products）

- Hero 主视觉
- 产品特色（4 大特性）
- 按场景推荐（5 场景切换：客厅/卧室/厨房/卫生间/商业）
- 全部产品矩阵（5 品类筛选：SPC/LVT/强化/墙板/MGO）
- 产品对比表（8 项指标横向对比）
- CTA

### 4. 工程案例（Cases）

- Hero 主视觉
- 案例网格（9 种风格筛选：现代/极简/经典/美式/乡村/英式/人字拼/双拼色/墙板）
- 案例详情 Modal（点击查看大图与详情）
- CTA

### 5. 联系我们（Contact）

- Hero 主视觉
- 三种联系方式卡片（电话/邮箱/地址）
- 询盘表单（姓名/手机/需求类型/留言，含手机号验证，mailto 提交）
- 微信二维码区
- 地图位置区

---

## 五、本地开发

### 环境要求

- Node.js 18+
- npm 9+（或 pnpm / yarn）

### 安装与启动

```bash
# 安装依赖
npm install

# 启动开发服务器（默认 http://localhost:5173）
npm run dev
```

### 构建与预览

```bash
# 类型检查
npm run check

# 生产构建（输出至 dist/）
npm run build

# 本地预览生产构建
npm run preview
```

---

## 六、部署到 GitHub Pages

本项目已配置 GitHub Pages 自动部署。部署流程：

### 首次部署（已完成）

1. 在 GitHub 创建公开仓库 `huaren-floor`
2. 配置 `vite.config.ts` 的 `base: '/huaren-floor/'`
3. 配置 `src/App.tsx` 的 `Router basename={import.meta.env.BASE_URL}`
4. 添加 `public/404.html` 处理 SPA 路由 fallback
5. 在 `index.html` 添加 SPA 路由恢复脚本
6. 推送 `main` 分支存放源码
7. 推送 `gh-pages` 分支存放构建产物（dist 内容）
8. 在 GitHub 仓库 Settings → Pages 设置 Source 为 `gh-pages` 分支

### 后续更新部署

修改代码后，执行以下命令重新部署：

```bash
# 1. 重新构建
npm run build

# 2. 进入 dist 目录推送 gh-pages 分支
cd dist
git init -b gh-pages
git add -A
git commit -m "deploy: 重新部署"
git remote add origin https://github.com/CHEN01-GIT/huaren-floor.git
git push -f origin gh-pages
```

或使用 gh-pages 包（如已配置）：

```bash
npm run deploy
```

### 同步源码到 main 分支

```bash
# 在项目根目录
git add -A
git commit -m "feat: 更新内容描述"
git push origin main
```

---

## 七、设计系统

### 色彩

| 名称 | 色值 | 用途 |
|------|------|------|
| ink-900 | `#0A0A0A` | 主背景深黑 |
| ink-800 | `#111111` | 主黑 |
| ink-700 | `#1A1A1A` | 炭黑 |
| ink-500 | `#2A2A2A` | 深灰 |
| ink-100 | `#D4D4D4` | 银灰 |
| ink-50 | `#F5F5F5` | 米白 |
| gold-600 | `#C9A961` | 主金色 |
| gold-500 | `#D4AF37` | 亮金 |
| gold-300 | `#E0C16A` | 浅金 |

### 字体

- **中文衬线**：Noto Serif SC（标题）
- **中文无衬线**：Noto Sans SC（正文）
- **英文衬线**：Playfair Display / Cormorant Garamond（装饰标题）
- **英文无衬线**：Montserrat（正文、按钮）

### 自定义组件类

- `.btn-gold` — 金色描边按钮（hover 填充）
- `.btn-gold-solid` — 实心金色按钮
- `.btn-dark` — 深色按钮
- `.eyebrow` — 章节小标签
- `.card-hover` — 卡片悬停金色边框
- `.reveal` / `.is-visible` — 滚动渐入

---

## 八、数据维护

所有内容数据集中在 `src/data/` 目录，无需改动组件即可更新内容：

### 更新公司信息

编辑 [`src/data/company.ts`](src/data/company.ts)：
- 公司基础信息（地址、电话、邮箱）
- 核心数据（stats 数组）
- 资质认证（certifications）
- 发展历程（milestones）
- 企业优势（advantages）
- 客户评价（testimonials）

### 更新产品

编辑 [`src/data/products.ts`](src/data/products.ts)：
- 产品列表（products 数组）
- 应用场景（scenarios 数组）
- 产品特色（productFeatures）

### 更新案例

编辑 [`src/data/cases.ts`](src/data/cases.ts)：
- 案例列表（cases 数组）
- 风格分类（caseCategories）

---

## 九、未来开发方向

### 短期优化

- [ ] **真实素材替换**：将 Unsplash 通用图片替换为华神真实产品图与案例图
- [ ] **微信二维码**：替换询盘表单旁的占位二维码为真实客服微信
- [ ] **图片懒加载优化**：使用 IntersectionObserver 实现更精细的懒加载
- [ ] **代码分割**：使用 React.lazy + Suspense 按路由拆分，减小首屏 JS 体积

### 中期增强

- [ ] **后端 API 接入**：将询盘表单从 mailto 兜底升级为真实后端 API 提交
- [ ] **CMS 内容管理**：接入 Strapi / Sanity 等头 CMS，支持非技术人员维护内容
- [ ] **产品详情页**：为每个产品创建独立详情页（动态路由 `/products/:id`）
- [ ] **搜索功能**：产品与案例搜索
- [ ] **多语言支持**：英文版（i18n）面向海外客户

### 长期规划

- [ ] **SEO 预渲染**：使用 react-snap 实现静态预渲染，提升搜索引擎收录
- [ ] **统计分析**：接入百度统计 / Google Analytics，追踪用户行为
- [ ] **在线客服**：接入美洽 / 小能等在线客服系统
- [ ] **经销商系统**：B 端登录注册、价格查看、下单系统
- [ ] **电商平台**：在线交易、支付、订单管理
- [ ] **独立域名**：将 GitHub Pages 域名替换为 www.hrfloor.cn 自有域名

---

## 十、常见问题

### Q: 为什么子页面刷新会 404？

A: GitHub Pages 默认不支持 SPA 路由 fallback。本项目已通过 `public/404.html` + `index.html` 路由恢复脚本解决此问题。如遇 404，请检查：
1. `public/404.html` 是否存在
2. `index.html` 是否包含路由恢复脚本
3. GitHub Pages 设置是否正确（Source: gh-pages 分支）

### Q: 如何更换仓库名？

A: 需要同步修改三处：
1. `vite.config.ts` 的 `base` 路径
2. `public/404.html` 的 `pathSegmentsToKeep`（如仓库名为单段则保持 1）
3. GitHub Pages 设置

### Q: 如何本地预览生产构建？

A: 执行 `npm run build && npm run preview`，默认在 http://localhost:4173 预览。注意本地预览时 base path 为 `/huaren-floor/`，访问地址是 `http://localhost:4173/huaren-floor/`。

---

## 十一、许可与版权

© 2026 常州市华人机房装饰材料有限公司. All Rights Reserved.

本项目源代码仅供华神地板品牌官网使用，未经授权不得用于其他商业用途。
