# d1-manager-neverinfamous 部署指南

完整的部署步骤文档，包含所有必要的配置和命令。

---

## 📋 目录

- [项目概述](#项目概述)
- [前置要求](#前置要求)
- [步骤 1: 创建 D1 元数据数据库](#步骤-1-创建-d1-元数据数据库)
- [步骤 2: 配置项目文件](#步骤-2-配置项目文件)
- [步骤 3: 初始化数据库](#步骤-3-初始化数据库)
- [步骤 4: 创建 API Token](#步骤-4-创建-api-token)
- [步骤 5: 配置 Worker Secrets](#步骤-5-配置-worker-secrets)
- [步骤 6: 配置 Cloudflare Access 认证](#步骤-6-配置-cloudflare-access-认证)
- [步骤 7: 部署应用](#步骤-7-部署应用)
- [步骤 8: 测试访问](#步骤-8-测试访问)
- [本地开发指南](#本地开发指南)
- [故障排查](#故障排查)
- [安全说明](#安全说明)

---

## 项目概述

**项目名称**: d1-manager-neverinfamous

**项目类型**: Cloudflare Workers + D1 Database 管理工具

**功能**:
- 通过 Web 界面管理 Cloudflare D1 数据库
- 执行 SQL 查询
- 数据库导入/导出
- 表结构管理
- 查询历史记录

**访问地址**: `https://d1-manager-neverinfamous.workerkuang.workers.dev`

---

## 前置要求

- ✅ Node.js (推荐 v18+)
- ✅ npm 或 pnpm
- ✅ Cloudflare 账户
- ✅ Wrangler CLI (通过 npx 自动使用)
- ✅ 已登录 Cloudflare (`npx wrangler login`)

---

## 步骤 1: 创建 D1 元数据数据库

d1-manager 需要一个专门的 D1 数据库来存储其元数据（查询历史、保存的查询等）。

### 1.1 创建数据库

```bash
npx wrangler d1 create d1-manager-neverinfamous
```

### 1.2 记录输出信息

命令会返回类似如下信息：

```
✅ Successfully created DB 'd1-manager-neverinfamous' in region APAC
Created your new D1 database.

[[d1_databases]]
binding = "d1_manager_neverinfamous"
database_name = "d1-manager-neverinfamous"
database_id = "6670a64f-b98d-45be-a884-093357e4346f"
```

**⚠️ 重要**: 记录返回的 `database_id`，下一步需要用到。

在本项目中：
- **database_id**: `6670a64f-b98d-45be-a884-093357e4346f`

---

## 步骤 2: 配置项目文件

### 2.1 配置 wrangler.toml

编辑 `wrangler.toml` 文件：

```toml
name = "d1-manager-neverinfamous"
main = "worker/index.ts"
compatibility_date = "2025-01-01"
compatibility_flags = ["nodejs_compat"]

placement = { mode = "off" }

[build]
command = "npm run build"
cwd = "."

[assets]
directory = "dist"
binding = "ASSETS"

[[d1_databases]]
binding = "METADATA"
database_name = "d1-manager-neverinfamous"
database_id = "6670a64f-b98d-45be-a884-093357e4346f"  # 替换为你的 database_id

[observability.logs]
enabled = true
```

### 2.2 配置 wrangler.jsonc

编辑 `wrangler.jsonc` 文件：

```jsonc
{
  "name": "d1-manager-neverinfamous",
  "main": "worker/index.ts",
  "compatibility_date": "2025-10-30",
  "compatibility_flags": ["nodejs_compat"],
  "workers_dev": true,
  "placement": {
    "mode": "off"
  },
  "build": {
    "command": "npm run build"
  },
  "assets": {
    "directory": "./dist",
    "binding": "ASSETS"
  },
  "d1_databases": [
    {
      "binding": "METADATA",
      "database_name": "d1-manager-neverinfamous",
      "database_id": "6670a64f-b98d-45be-a884-093357e4346f"
    }
  ],
  "observability": {
    "enabled": true,
    "logs": {
      "enabled": true
    }
  }
}
```

**注意**: 如果你有自定义域名，可以添加 routes 配置，否则删除或保持默认。

---

## 步骤 3: 初始化数据库

在元数据数据库中创建必要的表结构。

```bash
npx wrangler d1 execute d1-manager-neverinfamous --remote --file=worker/schema.sql
```

这会创建以下表：
- `databases` - 管理的数据库列表
- `query_history` - SQL 查询历史
- `saved_queries` - 保存的常用查询
- `undo_history` - 撤销操作历史

---

## 步骤 4: 创建 API Token

d1-manager 需要 Cloudflare API Token 来管理 D1 数据库。

### 4.1 访问 Token 创建页面

访问: https://dash.cloudflare.com/profile/api-tokens

### 4.2 创建自定义 Token

1. 点击 **"Create Token"**
2. 点击 **"Create Custom Token"** 下的 **"Get started"**

### 4.3 配置 Token 权限

**Token 名称**: `d1-manager-api-token`

**权限配置**:
```
Account > D1 > Edit
Account > Workers Scripts > Edit
```

**Account Resources**:
```
Include > Specific account > 选择你的账户
```

### 4.4 创建并复制 Token

1. 点击 **"Continue to summary"**
2. 点击 **"Create Token"**
3. **⚠️ 立即复制 Token（只显示一次！）**

在本项目中，Token 为: `R7KkFHw-IDHO9TL8z7wsZw-t9vkFmVKbF3yJNakC`

---

## 步骤 5: 配置 Worker Secrets

Worker 运行时需要以下密钥（通过 `wrangler secret put` 命令设置）。

### 5.1 设置 ACCOUNT_ID

```bash
npx wrangler secret put ACCOUNT_ID
```

输入你的 Cloudflare 账户 ID。

**如何获取**:
- 访问 Cloudflare Dashboard，右侧边栏可以看到
- 或从 URL 中获取: `https://dash.cloudflare.com/{ACCOUNT_ID}/...`

在本项目中: `674ac08f6a0b1c16ef60a76a62a7645c`

### 5.2 设置 CF_EMAIL

```bash
npx wrangler secret put CF_EMAIL
```

输入你的 Cloudflare 账户邮箱。

在本项目中: `workerkuang@gmail.com`

### 5.3 设置 API_KEY

```bash
npx wrangler secret put API_KEY
```

粘贴在步骤 4 中创建的 API Token。

在本项目中: `R7KkFHw-IDHO9TL8z7wsZw-t9vkFmVKbF3yJNakC`

### 5.4 验证配置

```bash
npx wrangler secret list
```

应该显示：
```json
[
  { "name": "ACCOUNT_ID" },
  { "name": "API_KEY" },
  { "name": "CF_EMAIL" }
]
```

**注意**: `TEAM_DOMAIN` 和 `POLICY_AUD` 将在步骤 6 中配置。

---

## 步骤 6: 配置 Cloudflare Access 认证

为了保护你的 d1-manager 应用，我们使用 Cloudflare Access 进行身份认证。

### 6.1 访问 Zero Trust Dashboard

访问: https://one.dash.cloudflare.com/

如果是第一次使用：
1. 选择一个团队名称（例如: `workerkuang`）
2. 选择订阅计划（Free 计划足够个人使用）

### 6.2 创建 Access Application

1. 左侧菜单: **Access** > **Applications**
2. 点击 **"Add an application"**
3. 选择 **"Self-hosted"**

### 6.3 配置应用基本信息

**Application name**: `d1-manager-neverinfamous`

**Session Duration**: `24 hours`

**Public hostname**:
- **Input method**: `Custom`
- **Hostname**: `d1-manager-neverinfamous.workerkuang.workers.dev`
  - ⚠️ 只填写域名，不包含 `https://` 前缀

点击 **"Next"**

### 6.4 配置访问策略

**Add a policy**:
- **Policy name**: `Allow my email`
- **Action**: `Allow`
- **Configure rules** > **Include**:
  - **Selector**: `Emails`
  - **Value**: `workerkuang@gmail.com`

点击 **"Next"**

### 6.5 配置高级设置 (Advanced Settings)

**CORS Settings**:
- **Bypass options requests to origin**: `On` ✅

这样可以让 Worker 自己处理 CORS。

**其他设置**: 保持默认

点击 **"Add application"**

### 6.6 获取 Application Audience Tag

创建成功后：

1. 回到 **Access** > **Applications**
2. 点击 `d1-manager-neverinfamous` 应用名称
3. 在 **Overview** 标签页，向下滚动找到 **"Application Audience (AUD) Tag"**
4. 复制这个值（例如: `33dd7a5b-f5cf-4542-8ee3-cd061bff3cbd`）

### 6.7 获取 TEAM_DOMAIN

**方法 1 - 从 Settings 获取**:
1. 左侧菜单: **Settings** > **Custom Pages**
2. 找到你的 Team Domain（例如: `workerkuang.cloudflareaccess.com`）

**方法 2 - 从 URL 推断**:
如果你的 Dashboard URL 是:
```
https://one.dash.cloudflare.com/workerkuang/...
```

那么 Team Domain 就是:
```
https://workerkuang.cloudflareaccess.com
```

在本项目中: `https://workerkuang.cloudflareaccess.com`

### 6.8 配置认证 Secrets

```bash
# 设置 TEAM_DOMAIN (必须包含 https:// 前缀)
npx wrangler secret put TEAM_DOMAIN
# 输入: https://workerkuang.cloudflareaccess.com

# 设置 POLICY_AUD
npx wrangler secret put POLICY_AUD
# 粘贴 Application Audience Tag
```

### 6.9 验证所有 Secrets

```bash
npx wrangler secret list
```

应该显示 5 个 secrets:
```json
[
  { "name": "ACCOUNT_ID" },
  { "name": "API_KEY" },
  { "name": "CF_EMAIL" },
  { "name": "POLICY_AUD" },
  { "name": "TEAM_DOMAIN" }
]
```

---

## 步骤 7: 部署应用

### 7.1 构建并部署

```bash
npx wrangler deploy
```

部署成功后会显示：
```
✨ Published d1-manager-neverinfamous
   https://d1-manager-neverinfamous.workerkuang.workers.dev
```

### 7.2 查看部署日志

如果需要查看实时日志：
```bash
npx wrangler tail
```

---

## 步骤 8: 测试访问

### 8.1 访问应用

使用**无痕模式**或**清除浏览器缓存**，访问:
```
https://d1-manager-neverinfamous.workerkuang.workers.dev
```

### 8.2 Cloudflare Access 登录

1. 应该自动重定向到 Cloudflare Access 登录页面
2. 输入允许的邮箱: `workerkuang@gmail.com`
3. 检查邮箱，输入验证码（可能在垃圾邮件中，发件人: `noreply@cloudflareaccess.com`）
4. 验证成功后，进入 d1-manager 界面

### 8.3 验证功能

- ✅ 能看到数据库列表（包括 `hbb`、`vigen-d1` 等）
- ✅ 能连接和查询数据库
- ✅ 能执行 SQL 语句
- ✅ 查询历史记录正常保存

---

## 本地开发指南

### 启动本地开发环境

```bash
# 安装依赖
npm install

# 启动前端开发服务器
npm run dev

# 在另一个终端启动 Wrangler 开发服务器
npx wrangler dev --config wrangler.dev.toml --local
```

### 本地开发说明

- **本地开发模式自动跳过认证**（代码中已配置）
- 可以直接访问 `http://localhost:5173`（前端）
- Worker 运行在 `http://localhost:8787`

### 更新代码后重新部署

```bash
# 重新构建
npm run build

# 部署
npx wrangler deploy
```

---

## 故障排查

### 问题 1: 401 Unauthorized 错误

**原因**: API Token 或 Secrets 配置错误

**解决方案**:
1. 检查 secrets 配置:
   ```bash
   npx wrangler secret list
   ```
2. 验证 API Token 是否有效:
   ```bash
   curl -X GET "https://api.cloudflare.com/client/v4/accounts/674ac08f6a0b1c16ef60a76a62a7645c/d1/database" \
     -H "Authorization: Bearer YOUR_API_TOKEN"
   ```
3. 重新设置 API_KEY:
   ```bash
   npx wrangler secret put API_KEY
   ```

### 问题 2: Access 认证失败

**症状**: 无法登录或一直提示 401

**解决方案**:
1. 检查 Access Policy 是否包含你的邮箱
2. 验证 TEAM_DOMAIN 和 POLICY_AUD 是否正确:
   ```bash
   npx wrangler secret list
   ```
3. 查看 Worker 日志:
   ```bash
   npx wrangler tail
   ```

### 问题 3: 数据库绑定错误

**症状**: 部署时提示 "binding METADATA... must have a database that already exists"

**解决方案**:
1. 确认数据库已创建:
   ```bash
   npx wrangler d1 list
   ```
2. 检查 `wrangler.toml` 中的 `database_id` 是否正确
3. 重新运行初始化:
   ```bash
   npx wrangler d1 execute d1-manager-neverinfamous --remote --file=worker/schema.sql
   ```

### 问题 4: 邮箱验证码收不到

**解决方案**:
1. 检查垃圾邮件文件夹
2. 等待 5-10 分钟（可能有延迟）
3. 点击 "Resend email" 重新发送
4. 添加 Google OAuth 登录方式（推荐）:
   - 访问: https://one.dash.cloudflare.com/674ac08f6a0b1c16ef60a76a62a7645c/settings/authentication
   - 添加 Google 作为登录方式

### 问题 5: 自定义域名警告

**症状**: "Custom hostname might not work if its DNS records are not configured"

**解决方案**:
- Workers.dev 域名不需要 DNS 配置
- 在 Public hostname 中只填写域名，不要包含 `https://`
- 如果使用自定义域名，需要先在 Cloudflare 中添加该域名

---

## 安全说明

### 🔐 生产环境安全检查清单

- ✅ **Cloudflare Access 已启用**: 保护应用不被未授权访问
- ✅ **API Token 权限最小化**: 只授予必要的 D1 和 Workers 权限
- ✅ **Secrets 安全存储**: 通过 `wrangler secret put` 设置，不在代码中硬编码
- ✅ **Session Duration 合理设置**: 建议 24 小时或更短
- ✅ **定期审计访问日志**: 通过 Cloudflare Access 日志查看访问记录

### ⚠️ 重要提醒

1. **不要将 API Token 提交到代码仓库**
2. **不要在公共场合分享 Application Audience Tag**
3. **定期更新 API Token**（建议每 3-6 个月更换）
4. **限制 Access Policy 中的邮箱列表**，只添加需要访问的用户
5. **元数据数据库** (`d1-manager-neverinfamous`) 会被自动过滤，不会在管理界面显示

---

## 项目信息总结

### 配置信息汇总

| 配置项 | 值 |
|--------|-----|
| **Worker 名称** | d1-manager-neverinfamous |
| **元数据数据库名** | d1-manager-neverinfamous |
| **元数据库 ID** | 6670a64f-b98d-45be-a884-093357e4346f |
| **访问 URL** | https://d1-manager-neverinfamous.workerkuang.workers.dev |
| **Cloudflare 账户 ID** | 674ac08f6a0b1c16ef60a76a62a7645c |
| **邮箱** | workerkuang@gmail.com |
| **Team Domain** | https://workerkuang.cloudflareaccess.com |

### 管理的业务数据库

使用 d1-manager 可以管理以下 D1 数据库：
- **hbb** (ID: 2d430007-e293-4929-bb76-585f70939803)
- **vigen-d1** (ID: 831fa469-8256-4bf0-b3e1-9a35759d13c4)
- **hbbtest-v1** (ID: f3782272-2873-4a8c-bbfa-a56413c196bb)
- **wordwisp** (ID: 43048ff8-e1a1-40b3-9a48-65912d1c89be)

---

## 常用命令速查

```bash
# 查看所有 D1 数据库
npx wrangler d1 list

# 查看 Worker secrets
npx wrangler secret list

# 查看实时日志
npx wrangler tail

# 部署应用
npx wrangler deploy

# 本地开发
npm run dev

# 查看账户信息
npx wrangler whoami

# 执行 SQL 查询（在元数据库）
npx wrangler d1 execute d1-manager-neverinfamous --remote --command="SELECT * FROM query_history LIMIT 10"

# 备份元数据数据库
npx wrangler d1 export d1-manager-neverinfamous --remote --output=backup.sql
```

---

## 相关链接

- **Cloudflare Dashboard**: https://dash.cloudflare.com/674ac08f6a0b1c16ef60a76a62a7645c
- **Zero Trust Dashboard**: https://one.dash.cloudflare.com/674ac08f6a0b1c16ef60a76a62a7645c
- **API Tokens**: https://dash.cloudflare.com/profile/api-tokens
- **Access Applications**: https://one.dash.cloudflare.com/674ac08f6a0b1c16ef60a76a62a7645c/access/apps
- **D1 Dashboard**: https://dash.cloudflare.com/674ac08f6a0b1c16ef60a76a62a7645c/workers/d1
- **Worker 详情**: https://dash.cloudflare.com/674ac08f6a0b1c16ef60a76a62a7645c/workers/services/view/d1-manager-neverinfamous

---

## 文档版本

- **创建日期**: 2025-11-05
- **最后更新**: 2025-11-05
- **文档版本**: 1.0
- **适用于**: d1-manager-neverinfamous

---

**🎉 恭喜！你已成功部署 d1-manager-neverinfamous 应用！**

如有问题，请参考故障排查章节或查看 Cloudflare Workers 文档。
