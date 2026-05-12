This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.


项目已构建成功，全部完成。最终项目结构如下：
ai-resume/
├── .env.local                    # 环境变量（API Key配置）
├── src/
│   ├── app/
│   │   ├── layout.tsx            # 全局布局 + SEO元数据
│   │   ├── globals.css            # 全局样式
│   │   ├── page.tsx               # 首页（Hero + Features + Form + Pricing）
│   │   ├── result/page.tsx        # 优化结果展示页
│   │   ├── api/
│   │   │   ├── optimize/route.ts  # AI简历优化接口
│   │   │   ├── checkout/route.ts  # Stripe支付接口
│   │   │   └── webhook/route.ts   # Stripe Webhook
│   ├── components/
│   │   ├── Hero.tsx               # 首屏（转化核心）
│   │   ├── Features.tsx           # 功能卖点展示
│   │   ├── Pricing.tsx            # 三档定价卡片
│   │   └── ResumeForm.tsx         # 简历输入表单
│   ├── lib/
│   │   ├── ai.ts                  # OpenAI/DeepSeek API封装
│   │   ├── stripe.ts              # Stripe支付逻辑
│   │   └── supabase.ts            # Supabase免费次数管理
│   └── types/
│       └── index.ts               # TypeScript类型定义
启动方式
cd ai-resume
# 1. 配置 .env.local 中的 API Key（最低成本用DeepSeek）
# 2. 启动开发服务器
npm run dev
变现路径
1. 配置API Key → 修改 .env.local，推荐用 DeepSeek（成本仅为OpenAI的1/10）
2. 部署上Vercel → vercel deploy（免费托管）
3. 接入支付 → Stripe注册 + 创建Price ID填入环境变量
4. 引流 → 小红书/抖音发before/after对比内容
5. 收款 → 单次¥9.9 + 月卡¥39 + 年卡¥199
每笔AI调用成本约¥0.01-0.05，单次收费¥9.9，*毛利率95%+*。
