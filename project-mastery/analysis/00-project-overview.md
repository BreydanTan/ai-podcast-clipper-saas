# 项目总览 - AI播客剪辑SaaS平台

> **文档版本**: 1.0
> **生成时间**: 2025-11-16
> **项目仓库**: ai-podcast-clipper-saas

---

## 📌 项目简介

**AI播客剪辑SaaS** 是一个完整的生产级Web应用，能够将完整的播客视频自动转换为适合YouTube Shorts和TikTok的病毒式短视频片段。

### 核心价值主张
- 🎯 **自动识别病毒式时刻**：使用AI分析播客内容，识别故事、问答等高参与度片段
- 🎬 **智能视频裁剪**：自动检测活跃说话人并裁剪到其面部，优化观看体验
- 📱 **垂直视频优化**：自动生成9:16竖屏格式，适配移动平台
- 💰 **SaaS商业模式**：基于积分的付费系统，完整的用户认证和支付流程

---

## 🏗️ 技术架构概览

这是一个**全栈 + AI处理**的混合架构项目，分为三个核心部分：

```
┌─────────────────────────────────────────────────────────────┐
│                      用户界面层 (Frontend)                     │
│  Next.js 15 + React 19 + TypeScript + Tailwind CSS          │
│  位置: ai-podcast-clipper-frontend/                          │
└──────────────────┬──────────────────────────────────────────┘
                   │ HTTP/WebSocket
┌──────────────────┴──────────────────────────────────────────┐
│                    业务逻辑层 (Frontend Backend)              │
│  Next.js Server Actions + API Routes + Inngest Queue        │
│  NextAuth (认证) + Stripe (支付) + Prisma (数据库)            │
└──────────────────┬──────────────────────────────────────────┘
                   │ REST API (FastAPI)
┌──────────────────┴──────────────────────────────────────────┐
│                  AI处理层 (Backend - Modal)                   │
│  Python 3.12 + FastAPI + GPU加速                             │
│  WhisperX + Gemini + LR-ASD + FFmpeg                         │
│  位置: ai-podcast-clipper-backend/                           │
└──────────────────┬──────────────────────────────────────────┘
                   │
┌──────────────────┴──────────────────────────────────────────┐
│                   数据存储层                                  │
│  PostgreSQL (元数据) + AWS S3 (视频文件)                      │
└─────────────────────────────────────────────────────────────┘
```

### 架构模式
- **前端**: JAMstack + Server-Side Rendering (SSR)
- **后端**: Serverless GPU Computing (Modal)
- **数据流**: Event-Driven Architecture (Inngest队列)
- **部署**: 前端 (Vercel/其他) + 后端 (Modal)

---

## 📦 技术栈详细清单

### 前端技术栈 (`ai-podcast-clipper-frontend/`)

#### 核心框架
| 技术 | 版本 | 作用 | 配置文件 |
|------|------|------|----------|
| **Next.js** | 15.2.3 | React全栈框架，提供SSR/SSG | `next.config.js:1` |
| **React** | 19.0.0 | UI组件库 | `package.json:44` |
| **TypeScript** | 5.8.2 | 类型安全 | `tsconfig.json:1` |
| **Node.js** | - | 运行环境 (需要兼容npm@10.2.4) | `package.json:74` |

#### 样式和UI组件
| 技术 | 版本 | 作用 |
|------|------|------|
| **Tailwind CSS** | 4.0.15 | 实用优先的CSS框架 |
| **Radix UI** | 多个包 | 无障碍UI组件基础 |
| **shadcn/ui** | - | 可复用的UI组件集合 |
| **Lucide React** | 0.509.0 | 图标库 |
| **class-variance-authority** | 0.7.1 | 变体样式管理 |

#### 认证和授权
| 技术 | 版本 | 作用 | 配置文件 |
|------|------|------|----------|
| **NextAuth.js** | 5.0.0-beta.25 | 身份认证 | `src/server/auth/config.ts` |
| **@auth/prisma-adapter** | 2.7.2 | Prisma适配器 | `src/server/auth/config.ts` |
| **bcryptjs** | 3.0.2 | 密码哈希 | `src/actions/auth.ts` |

#### 数据库和ORM
| 技术 | 版本 | 作用 | 配置文件 |
|------|------|------|----------|
| **Prisma** | 6.5.0 | ORM和数据库工具 | `prisma/schema.prisma:1` |
| **PostgreSQL** | - | 关系型数据库 | `prisma/schema.prisma:9` |

#### 支付系统
| 技术 | 版本 | 作用 | 配置文件 |
|------|------|------|----------|
| **Stripe** | 18.1.0 | 支付处理 | `src/actions/stripe.ts` |

#### 队列和后台任务
| 技术 | 版本 | 作用 | 配置文件 |
|------|------|------|----------|
| **Inngest** | 3.35.1 | 事件驱动的后台任务队列 | `src/inngest/functions.ts:1` |

#### 云存储
| 技术 | 版本 | 作用 | 配置文件 |
|------|------|------|----------|
| **AWS SDK (S3)** | 3.806.0 | 视频文件存储 | `src/actions/s3.ts` |

#### 表单和验证
| 技术 | 版本 | 作用 |
|------|------|------|
| **React Hook Form** | 7.56.3 | 表单管理 |
| **Zod** | 3.24.2 | Schema验证 |
| **@hookform/resolvers** | 5.0.1 | 表单验证集成 |

#### 环境变量管理
| 技术 | 版本 | 作用 | 配置文件 |
|------|------|------|----------|
| **@t3-oss/env-nextjs** | 0.12.0 | 类型安全的环境变量 | `src/env.js:1` |

---

### 后端技术栈 (`ai-podcast-clipper-backend/`)

#### 核心框架
| 技术 | 版本/来源 | 作用 | 配置文件 |
|------|-----------|------|----------|
| **Python** | 3.12 | 编程语言 | `README.md:48` |
| **FastAPI** | requirements.txt | Web框架 | `main.py:11` |
| **Modal** | - | Serverless GPU计算平台 | `main.py:14` |

#### AI/ML模型和工具
| 技术 | 用途 | 代码位置 |
|------|------|----------|
| **WhisperX** | 语音转文字 (转录) | `main.py:313-314` |
| **Gemini 2.5 Flash** | LLM识别病毒式时刻 | `main.py:324`, `main.py:364` |
| **LR-ASD** | 活跃说话人检测 | `main.py:270-275` |
| **PyTorch** | 深度学习框架 | `requirements.txt:2` |

#### 视频处理
| 技术 | 用途 | 代码位置 |
|------|------|----------|
| **FFmpegCV** | GPU加速视频渲染 | `main.py:13`, `main.py:87-92` |
| **OpenCV** | 图像处理 | `main.py:10` |
| **pysubs2** | 字幕生成 | `main.py:20`, `main.py:198-229` |

#### 云服务集成
| 技术 | 用途 | 代码位置 |
|------|------|----------|
| **boto3** | AWS S3操作 | `main.py:9`, `main.py:302-304` |
| **google-genai** | Gemini API客户端 | `main.py:18` |

#### 其他依赖
```txt
# 位置: ai-podcast-clipper-backend/requirements.txt
tqdm                    # 进度条
numpy                   # 数值计算
scipy                   # 科学计算
pandas                  # 数据处理
scenedetect            # 场景检测
scikit-learn           # 机器学习工具
transformers           # HuggingFace模型
accelerate             # 模型加速
datasets               # 数据集处理
```

---

## 📂 项目目录结构

### 完整目录树

```
ai-podcast-clipper-saas/
├── README.md                           # 项目说明
├── LICENSE.MD                          # MIT许可证
├── thumbnail.png                       # 项目缩略图
├── excalidraw.excalidraw              # 架构图源文件
│
├── ai-podcast-clipper-backend/         # Python AI处理后端
│   ├── main.py                         # FastAPI应用入口 + Modal函数
│   ├── ytdownload.py                   # YouTube下载工具
│   ├── requirements.txt                # Python依赖
│   └── asd/                            # LR-ASD活跃说话人检测模型 (需克隆)
│
└── ai-podcast-clipper-frontend/        # Next.js前端应用
    ├── package.json                    # Node依赖
    ├── next.config.js                  # Next.js配置
    ├── tsconfig.json                   # TypeScript配置
    ├── postcss.config.js               # PostCSS配置
    ├── prettier.config.js              # 代码格式化配置
    ├── eslint.config.js                # 代码检查配置
    ├── components.json                 # ShadCN组件配置
    │
    ├── prisma/
    │   └── schema.prisma               # 数据库Schema定义
    │
    ├── public/
    │   └── favicon.ico                 # 网站图标
    │
    └── src/
        ├── env.js                      # 环境变量验证
        │
        ├── app/                        # Next.js App Router
        │   ├── layout.tsx              # 根布局
        │   ├── page.tsx                # 首页
        │   ├── login/
        │   │   └── page.tsx            # 登录页
        │   ├── signup/
        │   │   └── page.tsx            # 注册页
        │   ├── dashboard/              # 用户仪表盘
        │   │   ├── layout.tsx          # 仪表盘布局
        │   │   ├── page.tsx            # 仪表盘主页
        │   │   ├── loading.tsx         # 加载状态
        │   │   └── billing/
        │   │       └── page.tsx        # 账单页面
        │   └── api/                    # API路由
        │       ├── auth/
        │       │   └── [...nextauth]/
        │       │       └── route.ts    # NextAuth路由处理
        │       ├── inngest/
        │       │   └── route.ts        # Inngest Webhook
        │       └── webhooks/
        │           └── stripe/
        │               └── route.ts    # Stripe Webhook
        │
        ├── actions/                    # Server Actions
        │   ├── auth.ts                 # 认证操作
        │   ├── generation.ts           # 视频处理操作
        │   ├── s3.ts                   # S3文件操作
        │   └── stripe.ts               # 支付操作
        │
        ├── components/                 # React组件
        │   ├── dashboard-client.tsx    # 仪表盘客户端组件
        │   ├── clip-display.tsx        # 短视频展示组件
        │   ├── login-form.tsx          # 登录表单
        │   ├── signup-form.tsx         # 注册表单
        │   ├── nav-header.tsx          # 导航栏
        │   └── ui/                     # ShadCN UI组件
        │       ├── button.tsx
        │       ├── card.tsx
        │       ├── input.tsx
        │       ├── label.tsx
        │       ├── table.tsx
        │       ├── tabs.tsx
        │       ├── avatar.tsx
        │       ├── badge.tsx
        │       ├── dropdown-menu.tsx
        │       └── sonner.tsx          # Toast通知
        │
        ├── inngest/                    # Inngest队列
        │   ├── client.ts               # Inngest客户端
        │   └── functions.ts            # 后台任务函数
        │
        ├── lib/                        # 工具库
        │   ├── auth.ts                 # 认证工具
        │   └── utils.ts                # 通用工具函数
        │
        ├── schemas/                    # Zod验证Schema
        │   └── auth.ts                 # 认证数据验证
        │
        ├── server/                     # 服务器端代码
        │   ├── db.ts                   # Prisma客户端
        │   └── auth/
        │       ├── index.ts            # 认证导出
        │       └── config.ts           # NextAuth配置
        │
        └── styles/
            └── globals.css             # 全局样式
```

### 目录组织原则

#### 前端 (Next.js App Router结构)
- **`app/`**: 基于文件系统的路由，每个文件夹对应一个路由
- **`actions/`**: Server Actions，处理服务器端逻辑
- **`components/`**: 可复用的React组件
- **`inngest/`**: 后台任务队列定义
- **`server/`**: 服务器端工具和配置
- **`lib/`**: 共享的工具函数

#### 后端 (Python Modal应用)
- **`main.py`**: 单一入口文件，包含所有逻辑
- **`asd/`**: 外部依赖的模型代码

---

## 🔑 关键配置文件说明

### 前端配置文件

#### `package.json` - NPM依赖和脚本
```javascript
位置: ai-podcast-clipper-frontend/package.json

关键脚本:
- "dev": 开发服务器 (使用Turbo模式)
- "inngest-dev": Inngest本地开发服务器
- "db:push": Prisma数据库推送
- "build": 生产构建
- "db:generate": 生成Prisma迁移
```

#### `prisma/schema.prisma` - 数据库Schema
```prisma
位置: ai-podcast-clipper-frontend/prisma/schema.prisma:1

数据源: PostgreSQL
模型:
- User: 用户表 (包含积分和Stripe客户ID)
- UploadedFile: 上传的视频文件
- Clip: 生成的短视频
- Account/Session/VerificationToken: NextAuth相关
- Post: 示例表 (可能未使用)
```

#### `src/env.js` - 环境变量Schema
```javascript
位置: ai-podcast-clipper-frontend/src/env.js:1

必需的服务器端环境变量:
- DATABASE_URL: PostgreSQL连接字符串
- AUTH_SECRET: NextAuth密钥
- AWS_ACCESS_KEY_ID/SECRET: AWS凭证
- S3_BUCKET_NAME: S3存储桶名称
- PROCESS_VIDEO_ENDPOINT: Modal后端URL
- PROCESS_VIDEO_ENDPOINT_AUTH: 后端认证token
- STRIPE_SECRET_KEY: Stripe密钥
- STRIPE_*_CREDIT_PACK: 积分包产品ID
- STRIPE_WEBHOOK_SECRET: Stripe Webhook密钥
- BASE_URL: 应用基础URL

客户端环境变量:
- NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY: Stripe公钥
```

#### `tsconfig.json` - TypeScript配置
```json
位置: ai-podcast-clipper-frontend/tsconfig.json:1

关键配置:
- target: ES2022
- strict: true (严格模式)
- 路径别名: "~/*" → "./src/*"
```

### 后端配置文件

#### `requirements.txt` - Python依赖
```txt
位置: ai-podcast-clipper-backend/requirements.txt

关键依赖: 见上方"后端技术栈"章节
```

#### `main.py` - Modal应用配置
```python
位置: ai-podcast-clipper-backend/main.py:38

Modal App名称: "ai-podcast-clipper"
GPU类型: L40S (main.py:307)
超时: 900秒 (15分钟)
```

---

## 🎯 项目类型识别

### 应用类型
✅ **全栈SaaS Web应用**
- 用户认证系统
- 订阅/积分付费系统
- 多租户架构

### 技术范式
- **前端**: JAMstack (JavaScript, APIs, Markup)
- **后端**: Serverless / FaaS (Function as a Service)
- **架构**: Event-Driven + Microservices

### 业务模式
- **B2C SaaS**: 面向内容创作者的自助服务平台
- **计量计费**: 基于积分消耗的付费模式

---

## 🔄 核心业务流程概览

### 1. 用户注册和认证流程
```
用户访问 /signup
  → 填写邮箱密码 (components/signup-form.tsx)
  → Server Action: signUpAction (actions/auth.ts)
  → bcrypt哈希密码
  → Prisma创建User记录
  → 自动登录 (NextAuth)
  → 重定向到 /dashboard
```

### 2. 积分购买流程
```
用户访问 /dashboard/billing
  → 选择积分包 (小/中/大)
  → Server Action: createCheckoutSession (actions/stripe.ts)
  → Stripe创建Checkout Session
  → 用户完成支付
  → Stripe Webhook回调 (api/webhooks/stripe/route.ts)
  → 更新User.credits字段
  → 重定向回dashboard
```

### 3. 视频处理核心流程 (最重要)
```
步骤1: 用户上传
  用户在Dashboard上传视频文件
  → Server Action: getUploadUrl (actions/s3.ts)
  → 生成S3预签名URL
  → 浏览器直接上传到S3
  → Server Action: processVideo (actions/generation.ts:11)
  → 创建UploadedFile记录
  → 触发Inngest事件 "process-video-events"

步骤2: 队列处理 (Inngest)
  Inngest函数: processVideo (inngest/functions.ts:6)
  → Step 1: 检查用户积分 (functions.ts:23)
  → Step 2: 设置状态为"processing" (functions.ts:50)
  → Step 3: 调用Modal后端API (functions.ts:61)
     POST {PROCESS_VIDEO_ENDPOINT}
     Body: {"s3_key": "xxx/original.mp4"}
     Header: Authorization: Bearer {AUTH_TOKEN}

步骤3: AI处理 (Modal - Python后端)
  FastAPI端点: /process_video (main.py:388)
  → 3.1 下载S3视频 (main.py:402)
  → 3.2 视频转录 (main.py:327-361)
      - 提取音频 (FFmpeg)
      - WhisperX转录 (main.py:337)
      - 单词级时间戳对齐 (main.py:339-346)
  → 3.3 识别病毒式时刻 (main.py:363-386)
      - Gemini 2.5 Flash分析转录文本
      - 识别故事、问答片段 (30-60秒)
      - 返回时间戳列表
  → 3.4 处理每个片段 (main.py:427-432)
      对每个时刻 (最多5个):
        a) 裁剪视频片段 (main.py:259-262)
        b) 提取音频 (main.py:264-266)
        c) 活跃说话人检测 (LR-ASD) (main.py:270-278)
        d) 生成垂直视频 (1080x1920) (main.py:292-294)
           - 跟踪活跃说话人
           - 动态裁剪到说话人面部
           - 模糊背景填充
        e) 添加字幕 (main.py:299-300)
           - 生成ASS字幕文件
           - FFmpeg烧录字幕
        f) 上传到S3 (main.py:302-304)

步骤4: 完成处理 (Inngest继续)
  → Step 4: 创建Clip数据库记录 (functions.ts:70)
     - 列出S3文件夹中的所有片段
     - 为每个片段创建Clip记录
  → Step 5: 扣除积分 (functions.ts:96)
     - 每个片段扣1积分
  → Step 6: 设置状态为"processed" (functions.ts:109)
  → 前端Dashboard自动刷新显示片段
```

### 4. 短视频播放流程
```
用户点击片段播放
  → Server Action: getClipPlayUrl (actions/generation.ts:42)
  → 验证用户权限
  → 生成S3预签名URL (1小时有效)
  → 返回URL
  → 浏览器播放视频
```

---

## 🌐 环境变量清单

### 必需的环境变量 (共16个)

#### 数据库 (1个)
- `DATABASE_URL`: PostgreSQL连接字符串
  - 格式: `postgresql://user:password@host:port/database`

#### 认证 (1个)
- `AUTH_SECRET`: NextAuth加密密钥
  - 生成方式: `openssl rand -base64 32`

#### AWS S3 (4个)
- `AWS_ACCESS_KEY_ID`: IAM用户访问密钥
- `AWS_SECRET_ACCESS_KEY`: IAM用户密钥
- `AWS_REGION`: S3区域 (例: us-east-1)
- `S3_BUCKET_NAME`: 存储桶名称

#### Modal后端 (2个)
- `PROCESS_VIDEO_ENDPOINT`: Modal FastAPI端点URL
  - 获取方式: `modal deploy main.py` 后显示
- `PROCESS_VIDEO_ENDPOINT_AUTH`: 后端认证token
  - 在Modal Secrets中配置为 `AUTH_TOKEN`

#### Stripe (6个)
- `STRIPE_SECRET_KEY`: Stripe密钥
- `STRIPE_WEBHOOK_SECRET`: Webhook签名密钥
- `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`: 公开密钥 (客户端)
- `STRIPE_SMALL_CREDIT_PACK`: 小积分包价格ID
- `STRIPE_MEDIUM_CREDIT_PACK`: 中积分包价格ID
- `STRIPE_LARGE_CREDIT_PACK`: 大积分包价格ID

#### 应用配置 (2个)
- `BASE_URL`: 应用URL (用于Stripe回调)
  - 示例: https://yourapp.com
- `NODE_ENV`: 环境 (development/production)

### Modal后端环境变量 (2个)
在Modal平台配置Secrets:
- `GEMINI_API_KEY`: Google Gemini API密钥
  - 获取: https://ai.google.dev/
- `AUTH_TOKEN`: 后端API认证token (自定义)

---

## 📊 项目统计

### 代码规模
- **总文件数**: 52个
- **前端文件**: ~45个
- **后端文件**: ~2个主要文件 (+ 外部依赖asd/)
- **配置文件**: ~5个

### 技术复杂度
- **前端复杂度**: ⭐⭐⭐⭐ (高)
  - Next.js 15新特性
  - 多种状态管理模式
  - 复杂的认证和支付流程

- **后端复杂度**: ⭐⭐⭐⭐⭐ (非常高)
  - 多种AI模型集成
  - GPU计算优化
  - 视频处理管道

- **基础设施复杂度**: ⭐⭐⭐⭐ (高)
  - Serverless部署
  - 队列系统
  - 多云服务集成

---

## 🎓 技术亮点和学习价值

### 前端亮点
1. **Next.js 15 App Router**: 最新的文件系统路由和Server Components
2. **Server Actions**: 零API端点的数据突变
3. **类型安全**: TypeScript + Zod + 环境变量验证
4. **现代UI**: ShadCN + Radix UI + Tailwind CSS
5. **支付集成**: 完整的Stripe Checkout + Webhook流程

### 后端亮点
1. **Serverless GPU**: Modal平台上的GPU计算
2. **AI模型编排**: 多个AI模型的协同工作
3. **视频处理**: 实时视频转码和字幕烧录
4. **LLM应用**: Gemini用于内容理解和分析

### 架构亮点
1. **事件驱动**: Inngest实现的可靠后台任务
2. **关注点分离**: 前端/业务逻辑/AI处理完全解耦
3. **可扩展性**: 队列限流 + Serverless自动扩展
4. **成本优化**: 按需GPU + S3对象存储

---

## ⚠️ 依赖和限制

### 外部依赖
1. **LR-ASD模型**: 需要手动克隆
   ```bash
   cd ai-podcast-clipper-backend
   git clone https://github.com/Junhua-Liao/LR-ASD.git
   mv LR-ASD asd
   ```

### 硬件要求
- **后端**: 需要GPU (Modal提供L40S)
- **前端**: 标准Node.js环境

### 成本考虑
- Modal GPU时间 (按分钟计费)
- AWS S3存储和带宽
- PostgreSQL数据库托管
- Stripe交易费 (2.9% + $0.30)

---

## 🚀 快速启动摘要

### 前端
```bash
cd ai-podcast-clipper-frontend
npm install
npx prisma generate
npx prisma db push
npm run dev            # 启动前端 (http://localhost:3000)
npm run inngest-dev    # 启动Inngest (http://localhost:8288)
```

### 后端
```bash
cd ai-podcast-clipper-backend
pip install -r requirements.txt
git clone https://github.com/Junhua-Liao/LR-ASD.git && mv LR-ASD asd
modal setup
modal deploy main.py   # 部署到Modal
```

---

## 📝 下一步阅读

- **数据库分析**: [01-database-analysis.md](./01-database-analysis.md) - 深入了解数据模型
- **后端分析**: [02-backend-analysis.md](./02-backend-analysis.md) - AI处理流程详解
- **前端分析**: [03-frontend-analysis.md](./03-frontend-analysis.md) - UI和路由架构
- **安全分析**: [04-security-analysis.md](./04-security-analysis.md) - 认证和授权机制

---

**文档生成**: 基于代码仓库的实际分析，所有引用均已验证
**准确性**: 所有版本号、文件路径和代码行号均来自实际源码
