# Vercel 快速部署指南

## 前置准备

1. **GitHub 账号**：确保你有GitHub账号
2. **Vercel 账号**：访问 [vercel.com](https://vercel.com) 注册账号
3. **代码仓库**：将项目代码推送到GitHub仓库

## 部署步骤

### 1. 推送代码到GitHub

```bash
# 初始化Git仓库（如果还没有）
git init

# 添加所有文件
git add .

# 提交代码
git commit -m "Initial commit: fansmap application"

# 添加远程仓库（替换为你的GitHub仓库地址）
git remote add origin https://github.com/yourusername/fansmap.git

# 推送到GitHub
git push -u origin main
```

### 2. 连接Vercel

1. 访问 [vercel.com](https://vercel.com)
2. 点击 "Sign up" 或 "Log in"
3. 选择 "Continue with GitHub" 使用GitHub账号登录
4. 授权Vercel访问你的GitHub仓库

### 3. 导入项目

1. 在Vercel仪表板中点击 "New Project"
2. 从GitHub仓库列表中选择 `fansmap` 项目
3. 点击 "Import"

### 4. 配置部署设置

- **Framework Preset**: 选择 "Other" 或 "Static Site"
- **Root Directory**: 保持默认 `./`
- **Build Command**: 留空（静态网站无需构建）
- **Output Directory**: 留空（使用根目录）
- **Install Command**: 留空

### 5. 部署

1. 点击 "Deploy" 按钮
2. 等待部署完成（通常1-2分钟）
3. 部署成功后会显示项目URL

## 配置文件说明

项目中的 `vercel.json` 文件包含以下配置：

- **静态文件服务**：将所有请求路由到 `index.html`
- **缓存策略**：静态资源长期缓存，HTML文件不缓存
- **SPA支持**：支持单页应用的路由

## 自定义域名（可选）

1. 在Vercel项目设置中点击 "Domains"
2. 添加你的自定义域名
3. 按照提示配置DNS记录
4. 等待SSL证书自动配置

## 环境变量（如需要）

如果应用需要环境变量：

1. 在项目设置中点击 "Environment Variables"
2. 添加所需的环境变量
3. 重新部署项目

## 自动部署

配置完成后，每次推送代码到GitHub主分支时，Vercel会自动重新部署：

```bash
# 修改代码后
git add .
git commit -m "Update: 描述你的更改"
git push origin main
```

## 预览部署

- **生产环境**：`https://your-project-name.vercel.app`
- **预览环境**：每个Pull Request都会生成预览URL

## 性能优化建议

1. **图片优化**：使用WebP格式或压缩图片
2. **代码压缩**：启用JavaScript和CSS压缩
3. **CDN加速**：Vercel自带全球CDN
4. **缓存策略**：合理设置静态资源缓存时间

## 故障排除

### 常见问题

1. **404错误**：检查 `vercel.json` 路由配置
2. **静态资源加载失败**：确认文件路径正确
3. **部署失败**：查看构建日志排查错误

### 查看日志

1. 在Vercel项目页面点击 "Functions" 或 "Deployments"
2. 查看详细的构建和运行日志
3. 根据错误信息进行调试

## 费用说明

- **Hobby计划**：免费，适合个人项目
- **Pro计划**：$20/月，适合商业项目
- **Enterprise计划**：自定义价格，适合大型企业

免费计划包括：
- 100GB带宽/月
- 无限静态网站
- 自动HTTPS
- 全球CDN

## 总结

Vercel提供了最简单的静态网站部署方案，零配置即可上线。通过GitHub集成，实现了代码推送自动部署，非常适合前端项目的快速发布。