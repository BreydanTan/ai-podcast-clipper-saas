# 项目重建提示词库

> **目标**: 通过AI助手从零重建完整的AI播客剪辑SaaS项目

---

## 📋 使用指南

### 重建流程

1. **阶段1: 基础设施** (1-2小时)
   - 文件: `01-foundation-prompts.md`
   - 内容: Next.js项目初始化、依赖安装、数据库配置

2. **阶段2: 后端AI处理** (2-3小时)
   - 创建Modal应用和FastAPI端点
   - 实现WhisperX转录功能
   - 实现Gemini内容分析
   - 实现视频处理管道

3. **阶段3: 前端核心功能** (3-4小时)
   - NextAuth认证系统
   - Server Actions (上传、处理)
   - Dashboard界面
   - Inngest队列集成

4. **阶段4: 支付和完善** (2-3小时)
   - Stripe集成
   - S3文件管理
   - UI组件完善
   - 测试和调试

---

## 🎯 快速重建路径

### 最小可行产品 (MVP)

如果你想快速看到效果，按此顺序:

```
1. 使用 01-foundation-prompts.md 提示词 1.1-1.4
2. 实现最简单的认证 (Email+密码)
3. 创建上传到S3的功能 (跳过AI处理)
4. 部署到Vercel测试

预计时间: 3-4小时
结果: 可运行的文件上传系统
```

### 完整功能版本

```
1. 完成所有4个阶段的提示词
2. 集成所有第三方服务
3. 完整测试所有流程
4. 生产部署

预计时间: 12-16小时
结果: 完全功能的SaaS产品
```

---

## 📦 阶段概览

### 阶段1: 基础设施 ✅

**完成标志**:
- [x] Next.js项目运行
- [x] 所有NPM包已安装
- [x] Prisma Schema已定义
- [x] 环境变量验证配置完成

**输出文件**:
- `package.json` (所有依赖)
- `prisma/schema.prisma` (数据模型)
- `src/env.js` (环境变量)
- `tsconfig.json` (TypeScript配置)

---

### 阶段2: 后端逻辑 (AI提示词)

#### 提示词 2.1: Modal应用骨架

```
请帮我创建Modal AI处理后端:

1. 创建 ai-podcast-clipper-backend/main.py

2. 导入必要的库:
- modal, fastapi, whisperx, google.genai, boto3, cv2, ffmpegcv

3. 定义Modal App:
- 名称: "ai-podcast-clipper"
- Docker镜像基于: nvidia/cuda:12.4.0-devel-ubuntu22.04
- Python版本: 3.12
- 安装: ffmpeg, libgl1-mesa-glx, wget
- pip安装: requirements.txt中的所有包

4. 创建GPU类:
@app.cls(
  gpu="L40S",
  timeout=900,
  secrets=[modal.Secret.from_name("ai-podcast-clipper-secret")]
)
class AiPodcastClipper:
  @modal.enter()
  def load_model(self):
    # 加载WhisperX和Gemini客户端

  @modal.fastapi_endpoint(method="POST")
  def process_video(self, request):
    # 主处理端点

5. 使用HTTPBearer验证请求

显示完整代码框架。
```

#### 提示词 2.2-2.4

关键功能的详细提示词请参考:
- `project-mastery/analysis/02-backend-analysis.md` (详细代码和逻辑)
- 主要函数: `transcribe_video`, `identify_moments`, `process_clip`

---

### 阶段3: 前端功能 (AI提示词)

#### 提示词 3.1: NextAuth配置

```
请实现NextAuth认证系统:

参考: project-mastery/analysis/04-security-analysis.md

1. 创建 src/server/auth/config.ts:
- 使用CredentialsProvider
- JWT策略
- Prisma Adapter
- 密码验证使用bcrypt

2. 创建 src/lib/auth.ts:
- hashPassword()
- comparePasswords()

3. 创建 src/actions/auth.ts:
- signUpAction()
- signInAction()

4. 创建 src/app/api/auth/[...nextauth]/route.ts:
- 导出NextAuth handlers
```

#### 提示词 3.2: Server Actions

```
请创建所有Server Actions:

1. src/actions/s3.ts:
- generateUploadUrl(): 生成S3预签名URL并创建数据库记录

2. src/actions/generation.ts:
- processVideo(): 触发Inngest事件
- getClipPlayUrl(): 生成下载URL

3. src/actions/stripe.ts:
- createCheckoutSession(): 创建支付会话

参考完整实现: project-mastery/analysis/03-frontend-analysis.md
```

#### 提示词 3.3: Dashboard UI

```
请创建Dashboard组件:

参考: src/components/dashboard-client.tsx (分析文档中有完整代码)

核心功能:
1. 文件上传 (Dropzone)
2. 上传状态表格
3. 片段展示

使用ShadCN组件: Card, Tabs, Table, Badge, Button
```

---

### 阶段4: 集成和测试

#### 提示词 4.1: Inngest队列

```
请实现Inngest后台处理:

1. src/inngest/client.ts:
- 创建Inngest客户端

2. src/inngest/functions.ts:
- processVideo函数
- 步骤: 检查积分 → 调用Modal → 创建Clips → 扣积分

3. src/app/api/inngest/route.ts:
- 导出serve handler

参考: project-mastery/analysis/02-backend-analysis.md#数据流图
```

#### 提示词 4.2: Stripe集成

```
请实现Stripe支付:

1. src/actions/stripe.ts:
- 创建checkout session
- 处理成功回调

2. src/app/api/webhooks/stripe/route.ts:
- 验证webhook签名
- 处理 checkout.session.completed
- 添加积分

3. src/app/dashboard/billing/page.tsx:
- 显示积分包
- 调用createCheckoutSession

参考: project-mastery/analysis/04-security-analysis.md#Stripe Webhook验证
```

---

## 🔍 调试提示词

遇到问题时使用这些提示词:

### 数据库连接失败

```
我在连接PostgreSQL时遇到错误: [粘贴错误信息]

我的配置:
- DATABASE_URL: [隐藏密码的连接字符串]
- Prisma版本: 6.5.0

请帮我诊断问题并提供解决方案。
```

### Modal部署失败

```
Modal部署时出现错误: [粘贴错误]

我的环境:
- Python版本: 3.12
- requirements.txt: [内容]
- Modal CLI版本: [版本]

请帮我解决这个问题。
```

### S3上传CORS错误

```
浏览器上传到S3时出现CORS错误:
[粘贴浏览器控制台错误]

我的S3 CORS配置:
[粘贴配置]

我的域名: [域名]

请帮我修复CORS配置。
```

---

## 📚 参考文档

构建过程中需要参考的分析文档:

| 文档 | 用途 |
|------|------|
| `00-project-overview.md` | 整体架构理解 |
| `01-database-analysis.md` | 数据库Schema和关系 |
| `02-backend-analysis.md` | 后端逻辑和AI处理 |
| `03-frontend-analysis.md` | 前端组件和数据流 |
| `04-security-analysis.md` | 认证和安全实现 |
| `05-deployment-analysis.md` | 部署步骤和配置 |

---

## ⏱️ 时间估算

| 阶段 | 有经验 | 初学者 |
|------|--------|--------|
| 基础设施 | 1小时 | 2小时 |
| 后端逻辑 | 2小时 | 4小时 |
| 前端功能 | 3小时 | 6小时 |
| 集成测试 | 2小时 | 4小时 |
| **总计** | **8小时** | **16小时** |

---

## 🎓 学习建议

### 第一次重建
- 严格按照提示词顺序
- 每完成一个阶段就测试
- 不要跳过任何步骤
- 保存所有错误信息

### 第二次重建
- 尝试理解每个提示词的原理
- 适当修改以符合你的需求
- 添加自己的功能
- 优化代码结构

### 完全掌握
- 不看提示词重建
- 用不同技术栈实现
- 教导他人如何重建

---

**准备开始?** 打开 `01-foundation-prompts.md` 并开始第一个提示词！
