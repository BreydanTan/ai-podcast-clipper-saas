# 部署配置分析

> **文档版本**: 1.0
> **生成时间**: 2025-11-16

---

## 🚀 部署架构

### 组件部署图

```
┌─────────────────────────────────────────────────────────┐
│ 前端 + 业务逻辑                                          │
│ Next.js 15 Application                                  │
│ 推荐平台: Vercel / Railway / Render                     │
│ 端口: 3000                                              │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ├─ 调用 ─→ Modal AI后端
                   ├─ 存储 ─→ AWS S3
                   ├─ 数据 ─→ PostgreSQL
                   └─ 支付 ─→ Stripe
```

---

## 📦 前端部署 (Next.js)

### 推荐平台: Vercel

#### 部署步骤

```bash
# 1. 安装Vercel CLI
npm i -g vercel

# 2. 登录
vercel login

# 3. 部署
cd ai-podcast-clipper-frontend
vercel

# 4. 配置环境变量 (Vercel Dashboard)
# 设置所有 src/env.js 中定义的变量

# 5. 生产部署
vercel --prod
```

#### 环境变量配置 (Vercel Dashboard)

| 变量名 | 示例值 | 说明 |
|--------|--------|------|
| `DATABASE_URL` | `postgresql://user:pass@host/db` | PostgreSQL连接 |
| `AUTH_SECRET` | `openssl rand -base64 32` 生成 | NextAuth密钥 |
| `AWS_ACCESS_KEY_ID` | `AKIA...` | AWS IAM密钥 |
| `AWS_SECRET_ACCESS_KEY` | `wJal...` | AWS密钥 |
| `AWS_REGION` | `us-east-1` | S3区域 |
| `S3_BUCKET_NAME` | `ai-podcast-clipper` | S3桶名 |
| `PROCESS_VIDEO_ENDPOINT` | Modal部署后获取 | Modal API URL |
| `PROCESS_VIDEO_ENDPOINT_AUTH` | 自定义token | Modal认证 |
| `STRIPE_SECRET_KEY` | `sk_live_...` | Stripe密钥 |
| `STRIPE_WEBHOOK_SECRET` | Stripe Dashboard获取 | Webhook验证 |
| `STRIPE_SMALL_CREDIT_PACK` | `price_...` | 产品ID |
| `STRIPE_MEDIUM_CREDIT_PACK` | `price_...` | 产品ID |
| `STRIPE_LARGE_CREDIT_PACK` | `price_...` | 产品ID |
| `BASE_URL` | `https://yourdomain.com` | 应用URL |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | `pk_live_...` | Stripe公钥 |

### 替代平台

#### Railway

```bash
# 1. 安装CLI
npm i -g @railway/cli

# 2. 登录并部署
railway login
railway init
railway up
```

#### Render

1. 连接GitHub仓库
2. 选择 `ai-podcast-clipper-frontend`
3. Build Command: `npm install && npm run build`
4. Start Command: `npm start`

---

## 🤖 后端部署 (Modal)

### Modal平台设置

```bash
# 1. 安装Modal
pip install modal

# 2. 认证
modal setup

# 3. 配置Secrets (Modal Dashboard)
# 创建secret: ai-podcast-clipper-secret
# 添加:
# - AUTH_TOKEN: 自定义token
# - GEMINI_API_KEY: Google AI密钥
# - AWS_ACCESS_KEY_ID: AWS密钥
# - AWS_SECRET_ACCESS_KEY: AWS密钥

# 4. 部署
cd ai-podcast-clipper-backend
modal deploy main.py

# 输出示例:
# ✓ Deployed ai-podcast-clipper
# ✓ Endpoint: https://xxx--ai-podcast-clipper-aipc.modal.run
```

### 获取端点URL

```bash
modal app list  # 查看所有应用
modal endpoint list ai-podcast-clipper

# 复制endpoint URL并设置到前端的 PROCESS_VIDEO_ENDPOINT
```

---

## 🗄️ 数据库部署 (PostgreSQL)

### 推荐服务

#### 1. Neon (推荐 - Serverless)

```bash
# 注册: https://neon.tech
# 创建数据库并获取连接字符串

# 连接字符串格式:
postgresql://username:password@ep-xxx.us-east-2.aws.neon.tech/dbname?sslmode=require
```

#### 2. Supabase

```bash
# 注册: https://supabase.com
# 创建项目并获取连接字符串

# 连接字符串格式:
postgresql://postgres:[password]@db.xxx.supabase.co:5432/postgres
```

#### 3. Railway

```bash
railway add postgres  # 自动创建PostgreSQL
railway vars  # 查看DATABASE_URL
```

### 数据库初始化

```bash
cd ai-podcast-clipper-frontend

# 推送Schema
npm run db:push

# 或生成迁移
npm run db:generate
npm run db:migrate
```

---

## ☁️ AWS S3配置

### 创建S3存储桶

```bash
# 1. 登录 AWS Console
# 2. 进入 S3 服务
# 3. 创建存储桶
#    - 名称: ai-podcast-clipper (或自定义)
#    - 区域: us-east-1 (或就近)
#    - 公共访问: 阻止所有 (使用预签名URL)
```

### 配置CORS (重要!)

进入存储桶 → 权限 → CORS:

```json
[
  {
    "AllowedHeaders": [
      "Content-Type",
      "Content-Length",
      "Authorization"
    ],
    "AllowedMethods": ["PUT"],
    "AllowedOrigins": [
      "https://yourdomain.com",
      "http://localhost:3000"
    ],
    "ExposeHeaders": ["ETag"],
    "MaxAgeSeconds": 3600
  }
]
```

### 创建IAM用户

```bash
# 1. 进入 IAM → 用户 → 创建用户
# 2. 用户名: ai-podcast-clipper-user
# 3. 权限: 附加策略 (JSON):
```

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": "arn:aws:s3:::ai-podcast-clipper"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::ai-podcast-clipper/*"
    }
  ]
}
```

```bash
# 4. 生成访问密钥
# 5. 保存 Access Key ID 和 Secret Access Key
```

---

## 💳 Stripe配置

### 1. 创建Stripe账户

```bash
# 注册: https://stripe.com
# 完成账户验证 (生产环境需要)
```

### 2. 创建产品

```bash
# Dashboard → Products → Add Product

# 小积分包
名称: 10 Credits
价格: $9.99 (一次性付款)
复制 Price ID → STRIPE_SMALL_CREDIT_PACK

# 中积分包
名称: 50 Credits
价格: $39.99
复制 Price ID → STRIPE_MEDIUM_CREDIT_PACK

# 大积分包
名称: 100 Credits
价格: $69.99
复制 Price ID → STRIPE_LARGE_CREDIT_PACK
```

### 3. 配置Webhook

```bash
# Dashboard → Developers → Webhooks → Add Endpoint

端点URL: https://yourdomain.com/api/webhooks/stripe
监听事件: checkout.session.completed

# 复制 Signing Secret → STRIPE_WEBHOOK_SECRET
```

### 4. 获取API密钥

```bash
# Dashboard → Developers → API Keys

# 测试环境
Publishable Key (pk_test_...) → NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY
Secret Key (sk_test_...) → STRIPE_SECRET_KEY

# 生产环境 (切换到Live模式)
Publishable Key (pk_live_...) → NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY
Secret Key (sk_live_...) → STRIPE_SECRET_KEY
```

---

## 🔄 Inngest配置

### 本地开发

```bash
cd ai-podcast-clipper-frontend
npm run inngest-dev

# 访问: http://localhost:8288
```

### 生产部署

```bash
# 1. 注册 Inngest Cloud: https://www.inngest.com

# 2. 创建应用并获取 Signing Key

# 3. 前端部署后自动可用
# Inngest通过 /api/inngest 端点与应用通信

# 4. 在 Inngest Dashboard 中验证函数
#    - process-video 函数应自动发现
```

---

## 📋 完整部署检查清单

### 前置准备

- [ ] 准备域名 (可选，Vercel提供免费域名)
- [ ] 注册所有服务账户
- [ ] 准备信用卡 (部分服务需要)

### 数据库

- [ ] 创建PostgreSQL数据库
- [ ] 获取连接字符串
- [ ] 运行 `npm run db:push`
- [ ] 验证表已创建

### AWS S3

- [ ] 创建S3存储桶
- [ ] 配置CORS策略
- [ ] 创建IAM用户
- [ ] 生成访问密钥
- [ ] 测试上传/下载

### Stripe

- [ ] 创建Stripe账户
- [ ] 创建3个积分包产品
- [ ] 配置Webhook端点
- [ ] 获取所有密钥

### Modal (后端)

- [ ] 安装Modal CLI
- [ ] 克隆LR-ASD模型
- [ ] 配置Secrets
- [ ] 部署并获取endpoint URL

### 前端

- [ ] 设置所有环境变量
- [ ] 部署到Vercel/Railway
- [ ] 配置自定义域名 (可选)
- [ ] 测试所有功能

### Inngest

- [ ] 注册Inngest账户
- [ ] 验证函数已注册
- [ ] 测试队列处理

---

## 🧪 部署后测试

### 1. 注册和登录

```bash
# 访问 https://yourdomain.com/signup
# 注册新账户
# 验证重定向到 /dashboard
# 确认数据库中有用户记录
```

### 2. 上传视频

```bash
# 准备小测试视频 (<50MB)
# 拖拽到Dropzone
# 点击 "Upload and Generate Clips"
# 验证:
# - S3中有文件
# - 数据库中有UploadedFile记录
# - 状态变为 "processing"
```

### 3. 购买积分

```bash
# 访问 /dashboard/billing
# 选择积分包
# 使用测试卡: 4242 4242 4242 4242
# 验证:
# - Stripe Checkout成功
# - Webhook回调成功
# - 用户积分增加
```

### 4. 查看片段

```bash
# 等待处理完成 (5-15分钟)
# 刷新Dashboard
# 切换到 "My Clips" 标签
# 点击播放按钮
# 验证视频播放
```

---

## ⚠️ 常见部署问题

### 问题1: DATABASE_URL连接失败

```
错误: ECONNREFUSED
解决:
1. 检查连接字符串格式
2. 确认数据库服务运行
3. 检查防火墙/IP白名单
4. 使用 ?sslmode=require (部分服务需要)
```

### 问题2: S3 CORS错误

```
错误: Access to fetch at 'https://s3...' blocked by CORS
解决:
1. 检查S3 CORS配置
2. 确认AllowedOrigins包含你的域名
3. 等待5-10分钟 (CORS更新需要时间)
```

### 问题3: Stripe Webhook失败

```
错误: No signatures found matching the expected signature
解决:
1. 检查STRIPE_WEBHOOK_SECRET是否正确
2. 确认Webhook URL正确
3. 在Stripe Dashboard查看失败日志
```

### 问题4: Modal超时

```
错误: 408 Request Timeout
解决:
1. 检查视频大小 (<500MB)
2. 增加timeout参数 (main.py:307)
3. 使用更强大的GPU
```

---

## 💰 成本估算 (月均)

### 免费额度开发

- ✅ Vercel: 免费 (个人项目)
- ✅ Neon PostgreSQL: 免费 (0.5GB存储)
- ✅ AWS S3: $0 (5GB免费额度)
- ✅ Modal: $30免费额度/月
- ✅ Inngest: 免费 (有限制)
- ✅ Stripe: 按交易收费

### 生产环境 (1000视频/月)

- Vercel Pro: $20/月
- PostgreSQL: $10-25/月
- AWS S3: ~$10/月 (50GB存储)
- Modal: ~$300/月 (GPU成本)
- Inngest: $20/月
- Stripe: 2.9% + $0.30/笔

**总计**: ~$360-400/月 (不含Stripe抽成)

---

## 🔗 相关文档

- **环境变量**: [00-project-overview.md](./00-project-overview.md#环境变量清单)
- **安全配置**: [04-security-analysis.md](./04-security-analysis.md)

---

**部署难度**: ⭐⭐⭐ (中等)
**下一步**: 生成重建提示词，学习如何从零重建项目
