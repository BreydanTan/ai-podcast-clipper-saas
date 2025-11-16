# 安全实现分析 - 认证、授权与数据保护

> **文档版本**: 1.0
> **生成时间**: 2025-11-16

---

## 🔒 安全概览

### 安全层次

```
Layer 1: 网络层安全
  ├─ HTTPS (生产环境必需)
  └─ CORS配置 (S3, API)

Layer 2: 认证层
  ├─ NextAuth.js (会话管理)
  ├─ JWT Token (无状态认证)
  └─ bcrypt密码哈希

Layer 3: 授权层
  ├─ Server-side权限检查
  ├─ 资源所有权验证
  └─ API Token验证

Layer 4: 数据保护层
  ├─ 环境变量加密
  ├─ S3预签名URL (限时访问)
  └─ SQL注入防护 (Prisma)

Layer 5: 应用层安全
  ├─ 输入验证 (Zod)
  ├─ XSS防护 (React自动转义)
  └─ CSRF防护 (NextAuth内置)
```

---

## 🔑 认证机制

### 1. 密码存储 (bcrypt)

**哈希函数** (`lib/auth.ts`):

```typescript
import bcrypt from "bcryptjs";

export async function hashPassword(password: string): Promise<string> {
  const salt = await bcrypt.genSalt(10);  // 10轮salt
  return bcrypt.hash(password, salt);
}

export async function comparePasswords(
  password: string,
  hashedPassword: string
): Promise<boolean> {
  return bcrypt.compare(password, hashedPassword);
}
```

**注册流程** (`actions/auth.ts`):

```typescript
const hashedPassword = await hashPassword(data.password);

await db.user.create({
  data: {
    email: data.email,
    password: hashedPassword  // 存储哈希值，永不存储明文
  }
});
```

**安全特性**:
- ✅ Salt (防彩虹表攻击)
- ✅ 10轮加密 (计算成本高)
- ✅ 单向加密 (无法解密)

### 2. 会话管理 (NextAuth + JWT)

**JWT策略** (`server/auth/config.ts:65`):

```typescript
session: { strategy: "jwt" }  // 使用JWT而非数据库会话
```

**优点**:
- 无状态 (可横向扩展)
- 减少数据库查询
- 适合Serverless部署

**JWT结构**:

```javascript
// Token内容 (自动加密)
{
  "sub": "user-id-here",       // 用户ID
  "id": "user-id-here",
  "iat": 1234567890,           // 签发时间
  "exp": 1234567890            // 过期时间
}
```

**存储位置**: HttpOnly Cookie (防止XSS窃取)

```
Cookie: next-auth.session-token=eyJhbGciOiJIUzI1...
Attributes: HttpOnly, Secure, SameSite=Lax
```

### 3. 会话验证

**服务器端** (推荐):

```typescript
import { auth } from "~/server/auth";

export default async function ProtectedPage() {
  const session = await auth();

  if (!session?.user?.id) {
    redirect("/login");  // 未认证重定向
  }

  // 继续处理已认证用户
}
```

**关键验证点**:
- `app/dashboard/page.tsx:9` - Dashboard入口
- `actions/s3.ts:19` - 上传URL生成
- `actions/generation.ts:46` - 片段播放URL
- `actions/stripe.ts` - 所有支付操作

---

## 🛡️ 授权机制

### 1. 资源所有权验证

**示例**: 获取片段播放URL (`actions/generation.ts:42-78`)

```typescript
export async function getClipPlayUrl(clipId: string) {
  const session = await auth();
  if (!session?.user?.id) {
    return { success: false, error: "Unauthorized" };
  }

  // 关键: WHERE子句包含userId
  const clip = await db.clip.findUniqueOrThrow({
    where: {
      id: clipId,
      userId: session.user.id  // ✅ 确保用户只能访问自己的资源
    }
  });

  // 生成预签名URL
  const signedUrl = await getSignedUrl(s3Client, command, { expiresIn: 3600 });

  return { success: true, url: signedUrl };
}
```

**安全要点**:
- ❌ 错误: `WHERE id = clipId` (任何人都能访问)
- ✅ 正确: `WHERE id = clipId AND userId = session.user.id`

### 2. API Token认证 (Modal后端)

**请求端** (`inngest/functions.ts:61-67`):

```typescript
await step.fetch(env.PROCESS_VIDEO_ENDPOINT, {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    Authorization: `Bearer ${env.PROCESS_VIDEO_ENDPOINT_AUTH}`
  },
  body: JSON.stringify({ s3_key: s3Key })
});
```

**验证端** (`ai-podcast-clipper-backend/main.py:392-394`):

```python
if token.credentials != os.environ["AUTH_TOKEN"]:
    raise HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Incorrect bearer token"
    )
```

**Token管理**:
- 存储: Modal Secrets (后端), 环境变量 (前端)
- 轮换: 手动更新 (应定期轮换)
- 长度: 建议至少32字符随机字符串

### 3. Stripe Webhook验证

**位置**: `api/webhooks/stripe/route.ts`

```typescript
import { headers } from "next/headers";
import Stripe from "stripe";

export async function POST(req: Request) {
  const body = await req.text();
  const signature = headers().get("stripe-signature")!;

  // Stripe官方SDK验证签名
  const event = stripe.webhooks.constructEvent(
    body,
    signature,
    env.STRIPE_WEBHOOK_SECRET  // 密钥验证
  );

  // 只有验证通过才处理事件
  if (event.type === "checkout.session.completed") {
    // ...
  }
}
```

**防护**:
- ✅ 签名验证 (防止伪造请求)
- ✅ 重放攻击保护 (Stripe内置)

---

## 🔐 数据保护

### 1. 环境变量管理

**验证Schema** (`src/env.js:4-75`):

```typescript
import { createEnv } from "@t3-oss/env-nextjs";
import { z } from "zod";

export const env = createEnv({
  server: {
    DATABASE_URL: z.string().url(),
    AUTH_SECRET: z.string(),
    AWS_SECRET_ACCESS_KEY: z.string(),
    // ... 所有敏感配置
  },
  client: {
    NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY: z.string(),
    // 只有NEXT_PUBLIC_*才暴露给客户端
  },
  runtimeEnv: {
    DATABASE_URL: process.env.DATABASE_URL,
    // ...
  }
});
```

**安全特性**:
- ✅ 类型验证 (启动时检查)
- ✅ 客户端隔离 (server变量不暴露)
- ✅ 自动提示 (TypeScript智能补全)

**部署清单**:

| 环境变量 | 敏感级别 | 存储位置 |
|----------|----------|----------|
| `DATABASE_URL` | 🔴 高 | Vercel/服务器 |
| `AUTH_SECRET` | 🔴 高 | Vercel/服务器 |
| `AWS_SECRET_ACCESS_KEY` | 🔴 高 | Vercel/服务器 |
| `STRIPE_SECRET_KEY` | 🔴 高 | Vercel/服务器 |
| `STRIPE_WEBHOOK_SECRET` | 🔴 高 | Vercel/服务器 |
| `PROCESS_VIDEO_ENDPOINT_AUTH` | 🔴 高 | Vercel/服务器 |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | 🟡 中 | 客户端可见 |

### 2. S3预签名URL (限时访问)

**上传URL** (`actions/s3.ts:41`):

```typescript
const signedUrl = await getSignedUrl(s3Client, command, {
  expiresIn: 600  // 10分钟后失效
});
```

**下载URL** (`actions/generation.ts:71-73`):

```typescript
const signedUrl = await getSignedUrl(s3Client, command, {
  expiresIn: 3600  // 1小时后失效
});
```

**安全优势**:
- ✅ 临时访问 (过期自动失效)
- ✅ 无需AWS凭证 (客户端不知道密钥)
- ✅ 细粒度权限 (单个对象, 单个操作)

### 3. S3访问控制

**CORS配置** (README.md:114-136):

```json
[
  {
    "AllowedHeaders": ["Content-Type", "Content-Length", "Authorization"],
    "AllowedMethods": ["PUT"],
    "AllowedOrigins": ["*"],  // ⚠️ 生产环境应限制为具体域名
    "ExposeHeaders": ["ETag"],
    "MaxAgeSeconds": 3600
  }
]
```

**IAM策略** (README.md:138-161):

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

**最小权限原则**:
- ✅ 只授予必要操作 (GET, PUT, ListBucket)
- ❌ 无DELETE权限 (防止误删)
- ❌ 无公共读取 (所有访问通过预签名URL)

---

## 🚫 常见攻击防护

### 1. SQL注入 (✅ 已防护)

**Prisma自动参数化**:

```typescript
// ✅ 安全 - Prisma自动转义
await db.user.findUnique({
  where: { email: userInput }  // userInput会被安全处理
});

// ❌ 危险 - 原始SQL (项目中未使用)
await db.$executeRawUnsafe(`
  SELECT * FROM User WHERE email = '${userInput}'
`);
```

### 2. XSS攻击 (✅ 已防护)

**React自动转义**:

```tsx
// ✅ 安全 - React自动HTML转义
<div>{userInput}</div>

// ⚠️ 危险 - dangerouslySetInnerHTML (项目中未使用)
<div dangerouslySetInnerHTML={{ __html: userInput }} />
```

### 3. CSRF攻击 (✅ 已防护)

**NextAuth内置保护**:
- ✅ CSRF Token验证 (自动)
- ✅ SameSite Cookie (Lax模式)

**Server Actions自动保护**:
- Next.js 15自动验证请求来源

### 4. 暴力破解 (⚠️ 部分防护)

**当前实现**:
- ✅ bcrypt慢哈希 (增加破解成本)
- ❌ 无登录频率限制

**建议添加**:

```typescript
// 使用如 upstash/ratelimit
import { Ratelimit } from "@upstash/ratelimit";

const ratelimit = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.slidingWindow(5, "10 s"),  // 10秒内最多5次
});

export async function signInAction(data: SignInData) {
  const identifier = data.email;
  const { success } = await ratelimit.limit(identifier);

  if (!success) {
    throw new Error("Too many attempts. Please try again later.");
  }

  // 继续登录逻辑
}
```

### 5. 敏感数据泄露 (✅ 已防护)

**密码不返回**:

```typescript
// ✅ 安全 - select明确排除密码
await db.user.findUnique({
  where: { id },
  select: {
    id: true,
    email: true,
    credits: true
    // password: 不包含
  }
});
```

**Session不含敏感信息**:

```typescript
// server/auth/config.ts:68-74
session: ({ session, token }) => ({
  ...session,
  user: {
    ...session.user,
    id: token.sub  // 只包含ID，不含密码、Stripe信息等
  }
})
```

---

## 🔍 安全审计检查清单

### 认证和会话
- [x] 密码使用bcrypt哈希
- [x] JWT签名密钥安全存储 (`AUTH_SECRET`)
- [x] Session Cookie设置HttpOnly
- [x] Session有过期时间
- [ ] 实现登录频率限制

### 授权
- [x] 所有受保护路由验证session
- [x] 资源访问验证所有权 (`userId`)
- [x] API端点使用Token认证
- [x] Webhook使用签名验证

### 数据保护
- [x] 环境变量类型验证
- [x] 客户端不暴露服务器变量
- [x] S3使用预签名URL (限时)
- [x] S3 IAM最小权限
- [x] 数据库使用ORM (防SQL注入)

### 输入验证
- [x] 表单使用Zod验证
- [x] 文件上传限制类型和大小
- [x] Email格式验证
- [x] 密码最小长度限制 (8字符)

### 输出编码
- [x] React自动HTML转义
- [x] 未使用dangerouslySetInnerHTML
- [x] JSON响应自动转义

### HTTPS/TLS
- [ ] 生产环境强制HTTPS
- [ ] HSTS头 (需服务器配置)

---

## 🚨 安全改进建议

### 高优先级

1. **添加速率限制**
   ```typescript
   // 登录、注册、上传都应限流
   ```

2. **生产环境限制S3 CORS**
   ```json
   "AllowedOrigins": ["https://yourdomain.com"]  // 不使用*
   ```

3. **添加Content Security Policy (CSP)**
   ```typescript
   // next.config.js
   headers: () => [
     {
       source: "/:path*",
       headers: [
         {
           key: "Content-Security-Policy",
           value: "default-src 'self'; ..."
         }
       ]
     }
   ]
   ```

### 中优先级

4. **实现账户锁定**
   - 5次失败登录后锁定15分钟

5. **添加审计日志**
   - 记录敏感操作 (登录、支付、删除)

6. **定期轮换密钥**
   - `AUTH_TOKEN` 每季度更换
   - `STRIPE_WEBHOOK_SECRET` 定期检查

### 低优先级

7. **2FA双因素认证**
   - TOTP (Google Authenticator)

8. **邮箱验证**
   - 注册后发送验证邮件

---

## 📋 安全事件响应

### 密钥泄露处理

1. **立即轮换受影响密钥**
2. **检查访问日志**
3. **通知受影响用户**

### 数据泄露处理

1. **隔离受影响系统**
2. **评估泄露范围**
3. **通知用户并提供应对措施**
4. **更新所有密码和密钥**

---

## 🔗 相关文档

- **项目总览**: [00-project-overview.md](./00-project-overview.md)
- **数据库分析**: [01-database-analysis.md](./01-database-analysis.md)
- **部署配置**: [05-deployment-analysis.md](./05-deployment-analysis.md) (下一步)

---

**文档完整性**: ✅ 所有安全机制已分析
**安全评级**: 🟢 良好 (生产可用，建议改进)
**下一步**: 阅读部署分析，了解如何安全部署
