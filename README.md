# 荣昌折扇 · 非遗文化展示页

一个可直接打开运行的单页面静态前端项目，风格为新中式水墨风。

## 本地打开

无需安装依赖，直接双击 `index.html` 即可。

或在 PowerShell 中执行：

```powershell
cd d:\ich-lab
start .\index.html
```

## 部署到 Vercel（推荐）

### 方式 A：使用 Vercel 网页端（最简单）

1. 把项目上传到 GitHub 仓库（至少包含 `index.html` 与 `vercel.json`）。
2. 打开 [Vercel](https://vercel.com/) 并登录。
3. 点击 **Add New... -> Project**，导入该 GitHub 仓库。
4. Framework Preset 选择 **Other**（或保持自动检测）。
5. 不需要配置 Build Command 和 Output Directory，直接 Deploy。

部署完成后会得到一个 `*.vercel.app` 的线上地址。

### 方式 B：使用 Vercel CLI

先全局安装 CLI：

```powershell
npm i -g vercel
```

在项目目录中执行：

```powershell
cd d:\ich-lab
vercel
```

按提示登录并确认项目设置后，会先得到预览链接；正式发布可执行：

```powershell
vercel --prod
```

## 项目结构

```text
ich-lab/
  index.html
  vercel.json
  README.md
```

## 说明

- 这是纯静态站点，不依赖 React/Vue 或构建工具。
- 使用了 CDN 资源（Tailwind CSS、GSAP、Google Fonts），上线后可直接访问。
