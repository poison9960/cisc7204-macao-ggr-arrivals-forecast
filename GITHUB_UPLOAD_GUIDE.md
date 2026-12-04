# 上传本项目到 GitHub — 操作指南（Windows / PowerShell）

本地仓库文件夹（已整理干净，可直接作为 GitHub 仓库根目录）：

```
D:\CISC7204\github\cisc7204-macao-ggr-arrivals-forecast
```

里面已包含：notebook、`data/raw` 原始数据、`data/processed` 清洗面板、`figures/` 八张图、数据字典、README、可读性声明；`.gitignore` 已排除 checkpoint、缓存和系统垃圾文件。

---

## 第 0 步：安装 Git（二选一）

### 路线 A：命令行 Git（推荐，课程后续也常用）

1. 打开官网 https://git-scm.com/download/win ，下载 64-bit 安装包。
2. 双击安装，全部保持默认选项即可（安装向导里默认带 Git Bash 和命令行集成）。
3. 安装完成后**关闭并重新打开** PowerShell，验证：

```powershell
git --version
```

能打印版本号（如 `git version 2.47.x.windows.1`）即安装成功。

### 路线 B：GitHub Desktop（纯图形界面，不用敲命令）

1. 下载 https://desktop.github.com/ 并安装、登录你的 GitHub 账号。
2. 直接跳到下面「第 4 步 · GitHub Desktop 路线」。

---

## 第 1 步：在 GitHub 网站新建空仓库

1. 登录 GitHub（账号请用**澳门大学邮箱**注册，姓名填**全名**，与课程论坛要求一致）。
2. 点右上角 `+` → `New repository`。
3. 填写：
   - **Repository name**：`cisc7204-macao-ggr-arrivals-forecast`（或你喜欢的英文名）
   - **Visibility**：选 **Public**（课程要求公开仓库）
   - 不要勾选 `Add a README file`、`.gitignore`、`license`（本地已经有 README，避免冲突）
4. 点 `Create repository`。
5. 建好后页面会显示一个 HTTPS 地址，形如：

```
https://github.com/<你的用户名>/cisc7204-macao-ggr-arrivals-forecast.git
```

复制这个地址，下一步要用。

---

## 第 2 步：配置身份（只需做一次）

打开 PowerShell，把下面两行换成你自己的全名和 UM 邮箱：

```powershell
git config --global user.name "Yuhan Chen"
git config --global user.email "mc655401@um.edu.mo"
```

> 邮箱用你的 UM 邮箱；提交记录里显示的姓名用全名。

## 第 3 步：命令行推送（路线 A）

进入本地仓库文件夹并依次执行：

```powershell
cd "D:\CISC7204\github\cisc7204-macao-ggr-arrivals-forecast"

git init -b main
git add .
git commit -m "Initial commit: CISC7204 Team 02 Macao GGR and inbound arrivals project"
git remote add origin https://github.com/<你的用户名>/cisc7204-macao-ggr-arrivals-forecast.git
git push -u origin main
```

### 认证说明

- 第一次 `push` 会弹出 **Git Credential Manager** 窗口，选择浏览器登录 GitHub 授权即可。
- 如果要求输入密码，这里**不是** GitHub 登录密码，而是 **Personal Access Token (PAT)**：
  1. GitHub → 头像 → `Settings` → `Developer settings` → `Personal access tokens` → `Tokens (classic)` → `Generate new token (classic)`
  2. 勾选 `repo` 权限，生成后复制 token，粘贴到密码框。

### 推送成功后

刷新仓库网页，应能看到：`CISC7204_Assignment02_84m.ipynb`、`data/`、`figures/`、`README.md`、数据字典等文件。

---

## 第 4 步 · GitHub Desktop 路线（路线 B）

1. 打开 GitHub Desktop → `File` → `Add local repository`。
2. `Local path` 选择：

```
D:\CISC7204\github\cisc7204-macao-ggr-arrivals-forecast
```

3. 提示 “This directory does not appear to be a Git repository” 时，点 `create a repository`，名称保持默认，点 `Create Repository`。
4. 左侧 `Changes` 面板确认文件清单无误，Summary 填：`Initial commit: CISC7204 Team 02 project`，点 `Commit to main`。
5. 点顶部 `Publish repository`，确认勾选 **Keep this code private** **不要勾**（要公开），点 `Publish repository`。

---

## 第 5 步：后续改动怎么更新

改了 notebook / 图 / README 之后，在仓库文件夹里执行：

```powershell
cd "D:\CISC7204\github\cisc7204-macao-ggr-arrivals-forecast"
git add .
git commit -m "Describe what changed"
git push
```

GitHub Desktop 路线：改动会自动出现在 `Changes` 面板，写 Summary 后 `Commit to main`，再点 `Push origin`。

---

## 第 6 步：回填课程材料

仓库上线后：

1. 打开仓库里的 `README.md`，把 `Public GitHub repository: [insert public GitHub URL before submission]` 一行改成真实仓库地址，再 commit/push 一次。
2. 把仓库 URL 填回：
   - 最终 PPT 封面 / 结尾页的 `[insert GitHub URL]` 占位符；
   - 个人论坛帖（DS Portfolio 注册帖里的 project repository URL）；
   - 项目归档包如有需要也同步更新。

## 注意事项

- 公开仓库**不要**提交密钥、token、个人证件、隐私截图；本项目只有官方公开统计数据，可以放心公开。
- 数据文件很小（CSV 几十 KB），直接提交即可；以后若加入超过 100 MB 的文件，需要用 Git LFS。
- 不要把 `D:\CISC7204\Project` 里其他课程（如 CISC7021 的 src/、Review Report）混进这个仓库；当前文件夹已经只放本项目内容。
