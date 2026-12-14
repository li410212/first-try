# 李子杰的个人学习主页

一个使用原生 HTML、CSS 和 JavaScript 制作的响应式个人网站，包含：

- 个人介绍与学习方向
- 技能进度展示
- 项目分类筛选
- 学习时间线
- 浏览器本地学习打卡
- 网络安全基础小测
- 深色 / 浅色主题切换

## 本地预览

直接用浏览器打开 `index.html` 即可。

如果使用 VS Code，也可以安装 **Live Server** 后右键 `index.html` → `Open with Live Server`。

## 一、安装并配置 Git

如果电脑还没有 Git，可在 PowerShell 中执行：

```powershell
winget install --id Git.Git -e --source winget
```

安装完成后关闭并重新打开 PowerShell，然后配置提交身份：

```powershell
git config --global user.name "李子杰"
git config --global user.email "你的邮箱@example.com"
```

## 二、做出至少两次有意义的提交

当前 `index.html` 是最终增强版，`history/01-index.html` 是第一次提交使用的基础版。按下面顺序执行，可以得到两次清晰的 Commit：

```powershell
cd "C:\Users\ASUS\Doubao\chats\2026-12-14\new-chat\personal-website"

git init
git branch -M main

# 备份最终版，先恢复基础版作为第一次提交
Copy-Item ".\index.html" "$env:TEMP\zijie-final-index.html" -Force
Copy-Item ".\history\01-index.html" ".\index.html" -Force

git add .
git commit -m "init: 搭建个人主页基础结构"

# 恢复增强版，作为第二次提交
Copy-Item "$env:TEMP\zijie-final-index.html" ".\index.html" -Force
git add index.html
git commit -m "feat: 增加项目筛选、学习打卡和知识测验"

git log --oneline
```

如果之后继续修改页面，可以继续使用：

```powershell
git status
git add .
git commit -m "feat: 补充学习笔记和项目链接"
```

## 三、推送到 GitHub 或 Gitee

### GitHub

1. 登录 GitHub，点击右上角 `+` → `New repository`。
2. 仓库名建议填写 `personal-website`，选择 Public。
3. 不要勾选 README、.gitignore 或 license，避免和本地仓库冲突。
4. 创建后执行：

```powershell
git remote add origin https://github.com/你的用户名/personal-website.git
git push -u origin main
```

### Gitee

如果 GitHub 访问不稳定，可以在 Gitee 创建公开仓库，然后执行：

```powershell
git remote add gitee https://gitee.com/你的用户名/personal-website.git
git push -u gitee main
```

## 四、部署到公网

### GitHub Pages

1. 进入 GitHub 仓库 → `Settings` → `Pages`。
2. `Source` 选择 `Deploy from a branch`。
3. Branch 选择 `main` 和 `/ (root)`，点击 Save。
4. 等待 1～3 分钟，访问：

```text
https://你的用户名.github.io/personal-website/
```

### Gitee Pages

在 Gitee 仓库中找到 `Gitee Pages`，选择 `master/main` 分支并启动部署。若 Gitee 要求实名认证，按页面提示完成即可。

### 备选：Cloudflare Pages / Vercel

如果 GitHub Pages 或 Gitee Pages 暂时不可用，可以使用 Cloudflare Pages 或 Vercel：

- 构建命令留空；
- 输出目录填写 `/`；
- 部署入口为 `index.html`。

## 五、提交作业前检查

- [ ] 用手机流量或同学的电脑打开公网链接，确认不是只能在本机访问。
- [ ] 截图首页、项目筛选或小测互动效果，至少上传 1～2 张。
- [ ] 复制远程仓库地址，例如：
  `https://github.com/你的用户名/personal-website`
- [ ] 复制部署后的完整网址，例如：
  `https://你的用户名.github.io/personal-website/`
- [ ] 把邮箱、GitHub/Gitee 用户名和项目链接替换成真实信息。

## 六、可继续完善的内容

- 把 `#contact` 中的邮箱和仓库地址替换为真实信息。
- 为每个项目补充真实仓库链接、截图和 WriteUp。
- 增加独立的 `notes/` 笔记页面。
- 接入评论、访问统计或更多 CTF 题目。
