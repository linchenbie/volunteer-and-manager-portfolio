# 志愿者注意力与参与自主权 · 作品集

六页静态作品集，使用 HTML、CSS 与 JavaScript，无构建依赖。

## 部署

在 GitHub 仓库的 Settings → Pages → Source 选择 GitHub Actions。
推送到 main 分支后，Deploy portfolio to GitHub Pages 自动部署 dist 目录。
可在 Actions 中手动运行工作流，部署网址显示于部署记录。

## 更新

编辑 dist 内的 HTML、site.css 或 site.js，提交并推送到 main。
若修改正文，请同步更新对应 .html 文件和同名目录下的 index.html；目录版保留 base href="../"。

## 本地查看

运行 python3 -m http.server 8000 --directory dist，然后打开 http://localhost:8000。

## 交互说明

志愿者与负责人面板是浏览器本地原型，数据保存在 localStorage，不跨用户或设备同步。
网页不会实际发送通知或调用 AI 服务。离线服务卡由浏览器生成并下载。

## 发布范围

只含展示所需网页，不含原始人员名单、培训文件、内部托管配置、凭据和历史仓库记录。
