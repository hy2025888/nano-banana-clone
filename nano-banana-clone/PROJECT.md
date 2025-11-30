# Nano Banana Clone - AI Image Editor

## 🚀 项目概述

这是一个基于 Next.js 15 的现代 AI 图像编辑器营销网站，模仿 Nano Banana 的设计和功能。项目集成了 OpenAI API，提供智能图像编辑能力。

## ⚡ 技术栈

- **框架**: Next.js 15 (App Router)
- **语言**: TypeScript
- **样式**: Tailwind CSS + shadcn/ui
- **图标**: Lucide React
- **AI集成**: OpenAI API
- **部署**: 支持 Vercel、Netlify

## 🎨 主要功能

### 营销页面
- ✅ 现代响应式设计
- ✅ 黄橙渐变品牌主题
- ✅ 产品功能展示
- ✅ 用户评价展示
- ✅ FAQ 问答部分

### AI 图像编辑器
- ✅ 图片上传功能 (支持 50MB)
- ✅ 自然语言提示词输入
- ✅ 演示模式 (无需 API)
- ✅ 图片压缩优化
- ✅ 实时编辑预览

### 技术特性
- ✅ TypeScript 严格模式
- ✅ ESLint + Biome 代码规范
- ✅ 服务端渲染 (SSR)
- ✅ 图片优化支持
- ✅ 移动端适配

## 🛠 开发指令

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 构建生产版本
npm run build

# 启动生产服务器
npm run start

# 类型检查
npm run type-check

# 代码检查
npm run lint

# 代码格式化
npm run format
```

## 🚀 部署

### Vercel 部署
1. 连接 GitHub 仓库
2. 自动检测 Next.js 项目
3. 使用默认配置即可部署

### Netlify 部署
1. 使用现有 `netlify.toml` 配置
2. 构建命令: `npm run build`
3. 发布目录: `.next`

### 环境变量
```bash
OPENROUTER_API_KEY=your_openai_api_key_here
```

## 📁 项目结构

```
src/
├── app/                    # Next.js App Router
│   ├── api/generate/      # API 路由
│   ├── layout.tsx         # 根布局
│   └── page.tsx          # 首页
├── components/
│   ├── ui/               # shadcn/ui 组件
│   └── ImageEditor.tsx   # AI 图像编辑器
└── lib/
    └── utils.ts          # 工具函数
```

## 🎯 核心组件

### ImageEditor.tsx
- 图片上传和压缩
- 自然语言提示词处理
- OpenAI API 集成
- 演示模式支持

### shadcn/ui 组件
- Button, Card, Badge
- Accordion, DropdownMenu
- 响应式设计支持

## 🌈 设计系统

- **主色调**: 黄色到橙色渐变
- **字体**: 系统默认字体栈
- **布局**: 响应式网格系统
- **组件**: 模块化 UI 组件

## 📊 性能优化

- ✅ 图片自动压缩 (最大 1024x1024)
- ✅ 懒加载支持
- ✅ 代码分割
- ✅ 构建优化

## 🔗 相关链接

- **GitHub 仓库**: https://github.com/hy2025888/nano-banana-clone
- **在线预览**: [部署后更新]
- **技术文档**: 查看 `CLAUDE.md`

## 📝 开发日志

- ✅ 2024-11-30: 项目初始化和基础功能开发
- ✅ 2024-11-30: AI 图像编辑器集成
- ✅ 2024-11-30: 部署配置优化
- ✅ 2024-11-30: 代码推送到 GitHub

---

🍌 **Nano Banana Clone** - 让 AI 图像编辑变得简单有趣！