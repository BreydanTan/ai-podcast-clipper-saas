# 阶段1：项目基础设施重建提示词

> **使用说明**: 按顺序将这些提示词复制给AI助手，它将帮你搭建项目基础

---

## 提示词 1.1：初始化Next.js前端项目

```
我想创建一个AI播客剪辑SaaS应用。请帮我初始化Next.js前端项目：

技术栈要求:
- Next.js 15.2.3 (使用App Router)
- React 19.0.0
- TypeScript 5.8.2
- Tailwind CSS 4.0.15
- Node.js (npm@10.2.4)

请执行以下步骤:
1. 使用create-next-app创建项目 (选择TypeScript, Tailwind, App Router)
2. 项目名称: ai-podcast-clipper-frontend
3. 配置tsconfig.json添加路径别名 "~/*" → "./src/*"
4. 创建基本的目录结构:
   - src/app (路由)
   - src/components (组件)
   - src/actions (Server Actions)
   - src/lib (工具函数)
   - src/server (服务器端代码)
   - src/schemas (Zod验证)
   - src/styles (样式文件)

完成后显示项目结构和package.json内容。
```

---

## 提示词 1.2：安装核心依赖

```
请在 ai-podcast-clipper-frontend 项目中安装以下依赖包（精确版本）：

核心依赖:
- @prisma/client@6.5.0
- next-auth@5.0.0-beta.25
- @auth/prisma-adapter@2.7.2
- bcryptjs@3.0.2
- @types/bcryptjs@2.4.6 (dev)

表单和验证:
- react-hook-form@7.56.3
- @hookform/resolvers@5.0.1
- zod@3.24.2
- @t3-oss/env-nextjs@0.12.0

AWS S3:
- @aws-sdk/client-s3@3.806.0
- @aws-sdk/s3-request-presigner@3.808.0

支付:
- stripe@18.1.0

队列:
- inngest@3.35.1

工具库:
- uuid@11.1.0
- @types/uuid@10.0.0 (dev)

使用命令: npm install [packages]

安装完成后，显示 package.json 的dependencies部分。
```

---

## 提示词 1.3：安装UI组件库

```
请继续安装UI相关依赖:

Radix UI组件:
- @radix-ui/react-avatar@1.1.9
- @radix-ui/react-dropdown-menu@2.1.14
- @radix-ui/react-label@2.1.6
- @radix-ui/react-slot@1.2.2
- @radix-ui/react-tabs@1.1.11

图标和样式:
- lucide-react@0.509.0
- class-variance-authority@0.7.1
- clsx@2.1.1
- tailwind-merge@3.2.0

特殊组件:
- shadcn-dropzone@0.2.1
- sonner@2.0.3
- next-themes@0.4.6

Tailwind配置:
- @tailwindcss/postcss@4.0.15
- tw-animate-css@1.2.9

开发工具:
- prisma@6.5.0 (dev)
- prettier@3.5.3 (dev)
- prettier-plugin-tailwindcss@0.6.11 (dev)
```

---

## 提示词 1.4：配置Prisma数据库

```
请创建Prisma配置并设置数据库schema:

1. 创建文件 prisma/schema.prisma 包含以下内容:

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

model User {
  id               String    @id @default(cuid())
  name             String?
  email            String    @unique
  emailVerified    DateTime?
  password         String
  credits          Int       @default(10)
  stripeCustomerId String?   @unique
  image            String?

  accounts      Account[]
  sessions      Session[]
  posts         Post[]
  uploadedFiles UploadedFile[]
  clips         Clip[]
}

model UploadedFile {
  id          String   @id @default(cuid())
  s3Key       String
  displayName String?
  uploaded    Boolean  @default(false)
  status      String   @default("queued")
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  clips  Clip[]
  user   User   @relation(fields: [userId], references: [id], onDelete: Cascade)
  userId String

  @@index([s3Key])
}

model Clip {
  id        String   @id @default(cuid())
  s3Key     String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  uploadedFile   UploadedFile? @relation(fields: [uploadedFileId], references: [id], onDelete: Cascade)
  uploadedFileId String?

  user   User   @relation(fields: [userId], references: [id], onDelete: Cascade)
  userId String

  @@index([s3Key])
}

// NextAuth模型
model Account {
  id                       String  @id @default(cuid())
  userId                   String
  type                     String
  provider                 String
  providerAccountId        String
  refresh_token            String?
  access_token             String?
  expires_at               Int?
  token_type               String?
  scope                    String?
  id_token                 String?
  session_state            String?
  user                     User    @relation(fields: [userId], references: [id], onDelete: Cascade)
  refresh_token_expires_in Int?

  @@unique([provider, providerAccountId])
}

model Session {
  id           String   @id @default(cuid())
  sessionToken String   @unique
  userId       String
  expires      DateTime
  user         User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model VerificationToken {
  identifier String
  token      String   @unique
  expires    DateTime

  @@unique([identifier, token])
}

model Post {
  id          Int      @id @default(autoincrement())
  name        String
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  createdBy   User     @relation(fields: [createdById], references: [id])
  createdById String

  @@index([name])
}

2. 创建 src/server/db.ts:
```typescript
import { PrismaClient } from "@prisma/client";
import { env } from "~/env";

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};

export const db =
  globalForPrisma.prisma ??
  new PrismaClient({
    log: env.NODE_ENV === "development" ? ["query", "error", "warn"] : ["error"],
  });

if (env.NODE_ENV !== "production") globalForPrisma.prisma = db;
```

3. 在package.json中添加scripts:
"db:push": "prisma db push",
"db:studio": "prisma studio",
"db:generate": "prisma migrate dev",
"postinstall": "prisma generate"
```

---

## 提示词 1.5：配置环境变量验证

```
创建 src/env.js 文件实现类型安全的环境变量:

```typescript
import { createEnv } from "@t3-oss/env-nextjs";
import { z } from "zod";

export const env = createEnv({
  server: {
    AUTH_SECRET:
      process.env.NODE_ENV === "production"
        ? z.string()
        : z.string().optional(),
    DATABASE_URL: z.string().url(),
    NODE_ENV: z
      .enum(["development", "test", "production"])
      .default("development"),
    AWS_ACCESS_KEY_ID: z.string(),
    AWS_SECRET_ACCESS_KEY: z.string(),
    AWS_REGION: z.string(),
    S3_BUCKET_NAME: z.string(),
    PROCESS_VIDEO_ENDPOINT: z.string(),
    PROCESS_VIDEO_ENDPOINT_AUTH: z.string(),
    STRIPE_SECRET_KEY: z.string(),
    STRIPE_SMALL_CREDIT_PACK: z.string(),
    STRIPE_MEDIUM_CREDIT_PACK: z.string(),
    STRIPE_LARGE_CREDIT_PACK: z.string(),
    BASE_URL: z.string(),
    STRIPE_WEBHOOK_SECRET: z.string(),
  },

  client: {
    NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY: z.string(),
  },

  runtimeEnv: {
    AUTH_SECRET: process.env.AUTH_SECRET,
    DATABASE_URL: process.env.DATABASE_URL,
    NODE_ENV: process.env.NODE_ENV,
    AWS_ACCESS_KEY_ID: process.env.AWS_ACCESS_KEY_ID,
    AWS_SECRET_ACCESS_KEY: process.env.AWS_SECRET_ACCESS_KEY,
    AWS_REGION: process.env.AWS_REGION,
    S3_BUCKET_NAME: process.env.S3_BUCKET_NAME,
    PROCESS_VIDEO_ENDPOINT: process.env.PROCESS_VIDEO_ENDPOINT,
    PROCESS_VIDEO_ENDPOINT_AUTH: process.env.PROCESS_VIDEO_ENDPOINT_AUTH,
    NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY:
      process.env.NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY,
    STRIPE_SECRET_KEY: process.env.STRIPE_SECRET_KEY,
    STRIPE_SMALL_CREDIT_PACK: process.env.STRIPE_SMALL_CREDIT_PACK,
    STRIPE_MEDIUM_CREDIT_PACK: process.env.STRIPE_MEDIUM_CREDIT_PACK,
    STRIPE_LARGE_CREDIT_PACK: process.env.STRIPE_LARGE_CREDIT_PACK,
    BASE_URL: process.env.BASE_URL,
    STRIPE_WEBHOOK_SECRET: process.env.STRIPE_WEBHOOK_SECRET,
  },

  skipValidation: !!process.env.SKIP_ENV_VALIDATION,
  emptyStringAsUndefined: true,
});
```

然后在 next.config.js 中导入:
```javascript
import "./src/env.js";

const config = {};
export default config;
```

最后创建 .env.example 包含所有变量名但不含值。
```

---

## 提示词 1.6：初始化Python后端

```
请创建AI处理后端项目:

1. 创建目录: ai-podcast-clipper-backend/

2. 创建 requirements.txt:
tqdm
torch
opencv-python
ffmpegcv
numpy
python_speech_features
scipy
scenedetect
scikit-learn
gdown
torchvision
pandas
transformers
accelerate
datasets
google-genai
pysubs2
boto3
fastapi[standard]
whisperx

3. 说明后续步骤:
   - 需要Python 3.12虚拟环境
   - 需要安装Modal CLI
   - 需要克隆LR-ASD模型

显示如何创建虚拟环境并安装依赖的命令。
```

---

## ✅ 阶段1完成检查

运行以下命令验证:

```bash
# 前端
cd ai-podcast-clipper-frontend
npm install
npm run build  # 应成功编译

# 后端
cd ../ai-podcast-clipper-backend
python3.12 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

---

**下一步**: 使用 [02-backend-prompts.md](./02-backend-prompts.md) 实现后端AI处理逻辑
