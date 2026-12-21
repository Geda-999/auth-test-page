# auth-test-page

简单的静态页面项目，演示如何用 GitHub Actions 自动从 API 获取内容并保存到 `data.txt`，再由 `index.html` 读取并渲染。

## 项目结构

```
auth-test-page/
├── .github/workflows/fetch-data.yml  # GitHub Actions 工作流
├── index.html                         # 页面：读取 data.txt 并渲染
└── data.txt                           # 由 Actions 自动生成（初次提交前可能不存在）
```

## 工作原理

1. `.github/workflows/fetch-data.yml` 定时（每小时）或手动触发；
2. 使用 `curl` 从指定 API 获取内容，保存到 `data.txt`；
3. 提交并推送回仓库；
4. `index.html` 通过 `fetch()` 读取 `data.txt`，将内容渲染到页面。

## 如何启用 GitHub Pages 自动部署

1. 将代码推送到 GitHub 仓库；
2. 进入仓库 **Settings → Pages**；
3. **Build and deployment** → **Source** 选择 **GitHub Actions**；
4. 仓库会自动生成一个 `pages-build-deployment` 工作流，每次 `main` 分支有推送时自动构建部署；
5. 访问 Pages 分配的域名即可看到页面。

> 注意：首次运行 Actions 前，`data.txt` 可能还不存在，`index.html` 会显示加载失败。等 Actions 运行一次并推送 `data.txt` 后即可正常显示。
