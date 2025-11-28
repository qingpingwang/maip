# MAIP 协议设计

**Mobile App Interop Protocol - 移动应用互操作协议**

---

## 设计哲学

### 核心原则

1. **简单至上** - 核心概念不超过5个
2. **向后兼容** - 不破坏现有app，可选择性接入

### 借鉴现有成功案例

- **HTTP** - 简单、文本、无状态
- **Unix管道** - 组合、标准输入输出
- **OpenAPI** - 标准化的API描述

---

## 协议分层

```
┌─────────────────────────────────┐
│   应用层（Agent/UI）            │  ← 不属于协议范围
├─────────────────────────────────┤
│   MAIP协议层                    │  ← 本文档定义的范围
│   - 数据格式                    │
│   - 通信机制                    │
│   - 鉴权机制                    │
├─────────────────────────────────┤
│   系统层（OS IPC）              │  ← 依赖现有系统
└─────────────────────────────────┘
```

**本协议定义：**
- 数据格式（JSON）
- App如何暴露能力
- App如何接收调用
- 权限和鉴权机制

**不定义：**
- 如何选择使用哪个App（应用层决策）
- 自然语言如何解析为Intent（应用层NLP）
- 用户偏好管理（应用层状态）

---

## 核心数据格式

### 1. Capability（能力声明）

**定义：** App声明自己能提供什么功能

**格式：**

```json
{
  "action": "send_message",
  "description": "发送消息",
  "params": {
    "type": "object",
    "properties": {
      "recipient": {
        "type": "string",
        "required": true,
        "description": "接收者ID"
      },
      "content": {
        "type": "string",
        "required": true,
        "description": "消息内容",
        "maxLength": 5000
      }
    }
  },
  "returns": {
    "type": "object",
    "properties": {
      "message_id": { "type": "string" },
      "sent_at": { "type": "datetime" }
    }
  },
  "permissions": ["contacts.read"],
  "async": false
}
```

**必需字段：**
- `action` - 能力标识符（全局唯一）
- `description` - 人类可读描述
- `params` - 参数定义（JSON Schema格式）
- `returns` - 返回值定义
- `permissions` - 需要的权限列表
- `async` - 是否异步执行

**可选字段：**
- `available` - 是否当前可用
- `available_regions` - 可用地区
- `expires_at` - 过期时间
- `auth_trust` - 认证信任配置

---

### 2. Intent（意图）

**定义：** 要执行什么操作

**格式：**

```json
{
  "action": "send_message",
  "params": {
    "recipient": "user_123",
    "content": "明天见"
  },
  "target": "com.tencent.wechat"
}
```

**必需字段：**
- `action` - 要执行的动作
- `params` - 具体参数

**可选字段：**
- `target` - 目标App（如不指定由应用层选择）

---

### 3. Response（响应）

**定义：** 执行结果

**成功响应：**

```json
{
  "status": "success",
  "data": {
    "message_id": "msg_123",
    "sent_at": 1701234567890
  }
}
```

**异步响应：**

```json
{
  "status": "pending",
  "task_id": "task_abc123",
  "estimated_time": 30000
}
```

**错误响应：**

```json
{
  "status": "error",
  "code": "INSUFFICIENT_BALANCE",
  "message": "余额不足",
  "details": {}
}
```

**必需字段：**
- `status` - success | pending | error

**条件字段：**
- `data` - 成功时的返回数据
- `task_id` - 异步时的任务ID
- `code` - 错误时的错误码
- `message` - 错误时的描述

---

### 4. 完整消息格式

**协议层到App的消息：**

```json
{
  "version": "1.0",
  "message_id": "msg_12345",
  "timestamp": 1701234567890,
  "intent": {
    "action": "send_message",
    "params": {
      "recipient": "user_123",
      "content": "明天见"
    }
  },
  "auth": {
    "maip_verified": true,
    "method": "voice",
    "confidence": 0.95,
    "timestamp": 1701234567890,
    "token": "encrypted_token"
  },
  "context": {
    "user_id": "user_abc",
    "session_id": "session_xyz",
    "device_id": "device_xyz"
  }
}
```

---

## 能力发现机制

### App如何暴露能力

**机制：** App提供HTTP API端点，系统定期调用获取能力列表

### 1. App注册

```json
{
  "app": {
    "id": "com.example.shop",
    "name": "电商App",
    "version": "2.0.0"
  },
  "discovery": {
    "url": "https://api.example.com/maip/capabilities",
    "update_frequency": "daily",
    "auth": "api_key"
  }
}
```

### 2. 发现端点返回格式

```json
{
  "version": "1.0",
  "updated_at": 1701234567890,
  "capabilities": [
    {
      "action": "order_food",
      "description": "点外卖",
      "params": {...},
      "permissions": ["payment.charge"],
      "async": true,
      "available": true,
      "expires_at": 1701320000000
    }
  ]
}
```

### 3. 更新策略

- 注册时立即调用一次
- 根据`update_frequency`定期更新
- 系统缓存能力列表
- 过期能力自动移除

### 4. 安全保障

- **签名验证** - 返回内容带数字签名
- **域名验证** - 只允许注册时声明的域名
- **限流保护** - 单个app每小时最多更新10次
- **变更审计** - 记录所有能力变更

---

## 权限模型

### 权限分类

```
数据读取：
  contacts.read       // 读取通讯录
  location.read       // 读取位置
  messages.read       // 读取消息
  photos.read         // 读取照片

数据写入：
  contacts.write      // 修改通讯录
  calendar.write      // 修改日历

硬件访问：
  camera              // 相机
  microphone          // 麦克风

敏感操作：
  payment.charge      // 扣款
  payment.transfer    // 转账
  data.delete         // 删除数据
```

### 授权级别

**1. 永久授权**
- 适用于：读取通讯录、读取位置等
- 用户授权一次，持续有效
- 可随时撤销

**2. 会话授权**
- 适用于：使用麦克风、相机等
- 本次会话有效
- 会话结束后失效

**3. 临时授权（敏感操作）**
- 适用于：支付、转账、删除数据
- 每次执行都需要验证
- 不可"记住选择"

### 权限声明

App在Capability中声明需要的权限：

```json
{
  "action": "transfer_money",
  "permissions": ["payment.transfer"],
  "auth_trust": {
    "trust_maip": "conditional",
    "conditions": {
      "max_amount": 100
    }
  }
}
```

---

## 鉴权机制

### 两层认证模型

**设计原则：** MAIP提供认证凭证，App自主决定信任程度

```
用户发起操作
  ↓
MAIP协议层验证（生物识别）
  ↓
生成认证凭证
  ↓
传递给App
  ↓
App决定：信任 / 降低验证强度 / 再次验证
```

### 认证凭证格式

```json
{
  "auth": {
    "maip_verified": true,
    "method": "voice+face",
    "confidence": 0.95,
    "timestamp": 1701234567890,
    "token": "encrypted_token",
    "valid_until": 1701234867890
  }
}
```

**字段说明：**
- `maip_verified` - MAIP是否已验证
- `method` - 验证方式（voice / face / voice+face）
- `confidence` - 置信度（0-1）
- `timestamp` - 验证时间戳
- `token` - 加密的认证令牌
- `valid_until` - 有效期（可选）

### App信任策略

App可以在Capability中声明信任策略：

```json
{
  "action": "transfer_money",
  "auth_trust": {
    "trust_maip": false,
    "require_internal_auth": true,
    "reason": "金融合规要求"
  }
}
```

或根据条件动态决策：

```json
{
  "auth_trust": {
    "trust_maip": "conditional",
    "conditions": {
      "max_amount": 100,
      "require_internal_auth_above": 100
    }
  }
}
```

### 生物识别

**协议层支持的验证方式：**

**声纹识别：**
- 用户说话时提取声纹特征
- 与本地模板比对
- 特征数据不离开设备
- 置信度阈值：0.85

**人脸识别：**
- 摄像头采集面部特征
- 与本地模板比对
- 活体检测防止照片攻击
- 特征数据不离开设备
- 置信度阈值：0.90

**动态口令：**
- 生成与操作内容相关的确认语句
- 同时验证声纹和语义
- 如："确认转账1000元"

### 风险自适应

**协议层建议的验证强度：**

```
查询天气/新闻    → 无需验证
查询余额/账单    → 声纹（5分钟内有效）
小额支付(<100)   → 声纹（每次验证）
中额支付(100-5000) → 人脸（每次验证）
大额支付(>5000)   → 声纹+人脸（每次验证）
```

**注意：** 最终决策权在App，协议层只提供建议和凭证

---

## 通信机制

### IPC协议

**Android：**
- 使用Binder IPC
- App实现MAIPService
- 系统bindService调用

**iOS：**
- 使用XPC或App Intents
- App实现IntentHandler
- 系统通过extension调用

### 消息流程

```
1. 应用层生成Intent
   ↓
2. MAIP协议层
   - 查找能力（从缓存的能力列表）
   - 检查权限
   - 生物识别验证（如需要）
   - 生成认证凭证
   ↓
3. 通过IPC发送给App
   ↓
4. App接收并处理
   - 验证Intent格式
   - 检查认证凭证
   - 执行业务逻辑
   ↓
5. 返回Response
```

### 超时和重试

**同步操作：**
- 超时时间：3秒
- 不自动重试

**异步操作：**
- 立即返回task_id
- App自行管理执行进度
- 超时时间：由App在Capability中声明

---

## 错误处理

### 标准错误码

```
INVALID_PARAMS        - 参数错误
PERMISSION_DENIED     - 权限不足
TARGET_UNAVAILABLE    - 目标App不可用
EXECUTION_FAILED      - 执行失败
TIMEOUT              - 超时
AUTH_REQUIRED        - 需要认证
AUTH_FAILED          - 认证失败
```

### 错误响应格式

```json
{
  "status": "error",
  "code": "PERMISSION_DENIED",
  "message": "需要支付权限",
  "details": {
    "required_permissions": ["payment.charge"],
    "missing_permissions": ["payment.charge"]
  }
}
```

---

## 版本管理

### 协议版本

```json
{
  "version": "1.0"
}
```

### 向后兼容原则

- 新增字段向后兼容
- 废弃字段保留至少两个大版本
- 破坏性变更需要新的大版本号

---

## 与现有技术集成

### Android Integration

**利用现有机制：**
- MAIP Intent → Android Intent（转换）
- MAIP Permission → Android Permission（映射）
- MAIP IPC → Binder（底层实现）

**兼容性：**
- 支持现有URL Scheme
- 支持Deep Links
- 不破坏现有Intent系统

### iOS Integration

**利用现有机制：**
- MAIP Capability → App Intents（映射）
- MAIP Permission → iOS Permission（映射）
- MAIP IPC → XPC（底层实现）

**兼容性：**
- 支持现有URL Scheme
- 支持Universal Links
- 兼容Shortcuts

---

## 安全考虑

### 协议层安全

**1. App身份验证**
- 依赖操作系统的签名验证
- 信任系统的沙箱隔离

**2. 权限隔离**
- App只能访问自己的数据
- 协议层不存储敏感数据
- 认证凭证加密传输

**3. 认证凭证安全**
- 时效性：5分钟
- 单次使用
- 设备绑定
- 加密传输

### 应用层责任

**应用层（Agent/UI）负责：**
- 用户输入验证
- Intent路由决策
- 用户偏好管理
- 异常处理和用户反馈

---

## 设计决策

### 为什么用JSON？

- ✅ 人类可读，调试方便
- ✅ 广泛支持，生态成熟
- ❌ 性能略低（但对手机交互足够）

### 为什么需要发现端点？

- ✅ 能力可以动态更新
- ✅ 不需要启动app就能查询
- ✅ 支持临时能力、区域限定、灰度发布

### 为什么权限需要细粒度？

- ✅ 用户明确知道授权了什么
- ✅ 最小权限原则
- ✅ 安全性更高

### 为什么是两层认证？

- ✅ 尊重App的自主权
- ✅ 符合金融合规要求
- ✅ 渐进式演进，不破坏现有生态

---

## 总结

**MAIP协议定义：**
- 标准化的数据格式（JSON）
- 能力发现机制（HTTP端点）
- 权限模型（三级授权）
- 鉴权机制（两层认证）
- 通信协议（基于系统IPC）

**不定义：**
- 如何选择使用哪个App
- 如何解析自然语言
- 用户偏好和状态管理
- 具体的UI交互

**设计目标：**
- 简单、可扩展
- 充分利用现有系统能力
- 不破坏现有生态
- 让app之间可以互操作
