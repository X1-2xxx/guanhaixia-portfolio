# 官海霞作品集 · GitHub Pages 部署包

仓库只包含网站成品文件和 GitHub Pages 自动部署工作流，不包含开发源码目录。

## 发布

将本目录推送到 GitHub 仓库的 `main` 分支，并在仓库 Settings → Pages 中将 Build and deployment 的 Source 设为 GitHub Actions。后续每次更新 `site/` 并推送后都会自动部署。

## 域名

目标域名为 `guanhaixia.cn`。域名尚未注册，因此本包没有写入 CNAME。注册并验证域名后，再在 GitHub Pages 设置自定义域名，并按 GitHub 给出的验证 TXT 与 DNS 记录配置域名服务商。
