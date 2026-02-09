# Coze 换装工作流网页客户端

这是一个简单的静态 HTML 页面，用于调用 Coze 的换装工作流。

## 如何使用

### 1. 本地运行
由于浏览器安全策略（CORS），直接双击打开 `index.html` 可能导致部分功能（如模块加载）失效。建议使用简单的 HTTP 服务器运行：

**使用 Python (推荐):**
```bash
# 在当前目录下打开终端运行
python -m http.server 8000
# 然后在浏览器访问 http://localhost:8000
```

**使用 Node.js:**
```bash
npx serve .
```

### 2. 部署到 GitHub Pages
1. 将 `index.html` 上传到您的 GitHub 仓库。
2. 在仓库设置 (Settings) -> Pages 中，选择主分支 (main/master) 作为源。
3. 保存后，GitHub 会生成一个链接（例如 `https://yourname.github.io/repo/`），即可直接访问使用。

## 功能说明
- **API Token**: 输入您的 Coze API Token (Personal Access Token)。为了安全，Token 仅保存在当前页面内存中，刷新后需重新输入。
- **图片 URL**: 输入服装图和人物图的公开 URL。确保这些 URL 允许跨域访问，或者直接使用 Coze 允许的图床链接。
- **生成**: 点击生成后，页面会显示工作流的实时日志。
- **下载**: 生成完成后，可以直接下载图片。

## 注意事项
- 本项目使用了 ES Modules 和 CDN (`esm.sh`) 加载 Coze SDK，需保持网络连接。
- 请确保您的 Coze Token 有权限调用该 Workflow。
