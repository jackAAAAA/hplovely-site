# Kiro Pro+ 申请 — 完整操作指南

本文档包含最终版申请文案和逐步操作指南。

---

## 📄 申请表填写内容

### Company Name
```
HPLovely Labs
```

### Website URL
```
https://hplovely.asia
```

### Company Email
```
founder@hplovely.asia
```

### AWS Account ID
```
（注册 AWS 账号后填入）
```

### Tier
```
Starter (Up to 2 users)
```

### Tell us about your startup（直接复制）

```
HPLovely Labs is a pre-launch developer tools startup founded by a senior Android engineer with extensive experience in mobile application architecture, performance optimization, and large-scale app development across multiple production environments.

We are exploring the development of AI-powered tools specifically designed for Android and mobile developers, with a focus on three key areas:

1. Intelligent Code Review — Deep analysis of Android/Kotlin codebases to identify architecture anti-patterns, potential memory leaks, thread safety issues, and performance bottlenecks before they reach production.

2. AI-Assisted Architecture Decisions — Context-aware suggestions for choosing and implementing patterns like MVVM, MVI, and Clean Architecture based on project scale and complexity.

3. Automated Performance Profiling — Leveraging AI to analyze rendering pipelines, identify jank sources, and provide actionable optimization recommendations for Android applications.

As a solo founder currently in the idea validation and prototyping phase, I am actively using frontier AI models to evaluate different technical approaches for building these tools. Access to Kiro Pro+ would directly accelerate my development process by enabling me to:

- Experiment with multiple AI models (Claude, GPT, Gemini) within a unified IDE to determine the optimal foundation for each tool component
- Rapidly prototype and iterate on proof-of-concept features
- Leverage Kiro's agentic coding capabilities for building complex analysis pipelines

I chose to apply for Kiro specifically because its multi-model IDE environment and deep AWS integration align perfectly with our technical roadmap. The ability to switch between different frontier models within the same workflow is essential for our evaluation and development process.

HPLovely Labs is based in Shenzhen, China — one of the world's leading technology hubs — and aims to serve the global Android developer community.
```

### LinkedIn Profile URL（可选）
```
（填入你的 LinkedIn 个人主页链接）
```

---

## 🔧 逐步操作指南

### Step 1：创建企业邮箱（10分钟）

1. 登录阿里云企业邮箱管理后台
2. 添加新邮箱账号：`founder@hplovely.asia`
3. 设置密码
4. 测试发送/接收邮件是否正常

### Step 2：部署网站到 GitHub Pages

#### 2.1 创建 GitHub 仓库
1. 登录 GitHub
2. 点击右上角 "+" → "New repository"
3. 仓库名：`hplovely-site`（或 `hplovely-labs.github.io`，如果你的 GitHub 用户名是 `hplovely-labs`）
4. 选择 **Public**
5. 点击 "Create repository"

#### 2.2 推送网站代码
在终端执行（替换 YOUR_USERNAME 为你的 GitHub 用户名）：
```bash
cd /Users/jackly/Pro-Tech-Learn-MD/hplovely-site
git init
git add .
git commit -m "Initial commit: HPLovely Labs website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/hplovely-site.git
git push -u origin main
```

#### 2.3 启用 GitHub Pages
1. 在 GitHub 仓库页面，点击 **Settings**
2. 左侧菜单找到 **Pages**
3. Source 选择：**Deploy from a branch**
4. Branch 选择：**main** / **/ (root)**
5. 点击 **Save**
6. 在 Custom domain 输入：`hplovely.asia`
7. 勾选 **Enforce HTTPS**

### Step 3：配置腾讯云 DNS

登录腾讯云 → 域名管理 → hplovely.asia → DNS 解析

**先删除之前添加的 algooptimize CNAME 记录**（WorkBuddy 让你加的那个）

**然后添加以下记录：**

| 主机记录 | 记录类型 | 记录值 | TTL |
|---------|---------|--------|-----|
| `@` | A | `185.199.108.153` | 600 |
| `@` | A | `185.199.109.153` | 600 |
| `@` | A | `185.199.110.153` | 600 |
| `@` | A | `185.199.111.153` | 600 |
| `www` | CNAME | `YOUR_USERNAME.github.io` | 600 |

> ⚠️ 注意：不要删除阿里云企业邮箱相关的 MX 记录和 TXT 记录！只改 A 记录和添加 www CNAME。

### Step 4：等待 DNS 生效（5分钟 ~ 48小时）

DNS 修改后，通常 5-30 分钟内生效。可以用以下方式验证：
```bash
# 检查 DNS 解析
dig hplovely.asia

# 或者直接访问
curl -I https://hplovely.asia
```

浏览器访问 `https://hplovely.asia` 应该能看到你的网站。

### Step 5：注册 AWS 全球区账号

1. 访问 https://aws.amazon.com/
2. 点击 "Create an AWS Account"
3. **邮箱**：`founder@hplovely.asia`（与申请邮箱一致！）
4. **账号名称**：HPLovely Labs
5. 填写信用卡信息（Visa/Mastercard）
6. 完成手机验证
7. 选择 **Basic Support（免费）**
8. 登录后，右上角点击账号名 → 可以看到 **Account ID**（12位数字）

### Step 6：提交 Kiro Pro+ 申请

1. 访问 https://aws.amazon.com/startups/credits/kiro
2. 用 `founder@hplovely.asia`（你的 AWS 账号邮箱）登录
3. 填写上面准备好的申请内容
4. 提交！

### Step 7：等待审核

- 通常 3-7 个工作日
- 结果会发送到 `founder@hplovely.asia`
- 期间可以多关注邮箱

---

## ⚠️ 获批后的重要设置

### 1. 登录 Kiro 的正确方式
- 必须通过 **AWS IAM Identity Center** 登录
- 不能用 GitHub、Google 或 AWS Builder ID 登录（否则积分不会生效）

### 2. 设置费用警报（防止超额扣费）
1. 登录 AWS Console
2. 进入 **Billing and Cost Management**
3. 创建 **Budget**：
   - 预算类型：Cost budget
   - 金额：设置为你的积分总额的 80%
   - 通知：发到 `founder@hplovely.asia`

### 3. 积分用量注意
| 模型 | 积分倍率 | 说明 |
|------|---------|------|
| Auto（自动选择） | 1x | 最省积分 |
| Claude Sonnet | ~1x | 日常开发够用 |
| Claude Opus 4.6/4.7 | 2.2x | 复杂任务时使用 |
| GPT 系列 | 1-2x | 根据模型不同 |

> 💡 建议：日常使用 Auto 或 Sonnet，只在需要深度分析时切换到 Opus，这样积分可以用更久。

### 4. 到期前取消自动续费
积分用完前，到 AWS Billing 取消 Kiro Pro+ 订阅，否则会自动按 $40/月 从信用卡扣费。

---

## ✅ 完成清单

- [ ] 创建 `founder@hplovely.asia` 邮箱
- [ ] 网站部署到 GitHub Pages
- [ ] DNS 配置指向 GitHub Pages
- [ ] 删除 WorkBuddy 添加的 algooptimize CNAME 记录
- [ ] 验证 https://hplovely.asia 正常访问
- [ ] 注册 AWS 全球区账号（用 founder@hplovely.asia）
- [ ] 记录 AWS Account ID
- [ ] 提交 Kiro Pro+ 申请
- [ ] 设置费用预算警报
