# flyingjack-cloud

flyingjack-cloud 是围绕认证、第三方集成、WMS/收银、统一前端和公共基础能力组织的一组服务仓库。

这里主要放项目入口、开发约定和协作说明。更详细的提交流程、分支规则、CI/CD 和 common-lib 版本规则，请参考根聚合工程文档。

## 项目地图

| 仓库 | 说明 |
|---|---|
| [flyingjack-cloud](https://github.com/flyingjack-cloud/flyingjack-cloud) | 根聚合工程，包含子模块关系、提交规范、分支规则和 CI/CD 说明 |
| [flyingjack-cloud-frontend](https://github.com/flyingjack-cloud/flyingjack-cloud-frontend) | 统一前端工程，集中管理前端应用与页面 |
| [common-lib](https://github.com/flyingjack-cloud/common-lib) | Java 公共库，提供各后端服务共享的基础能力 |
| [auth-service](https://github.com/flyingjack-cloud/auth-service) | 认证、用户和权限相关后端服务 |
| [auth-service-frontend](https://github.com/flyingjack-cloud/auth-service-frontend) | 认证服务前端工程 |
| [third-party-service](https://github.com/flyingjack-cloud/third-party-service) | 第三方平台与外部系统集成服务 |
| [wms-cashier](https://github.com/flyingjack-cloud/wms-cashier) | WMS/收银相关后端服务 |
| [wms-cashier-frontend](https://github.com/flyingjack-cloud/wms-cashier-frontend) | WMS/收银前端工程 |

> 前端主入口是 `flyingjack-cloud-frontend`。按服务拆分的前端仓库仍列在项目地图中，便于追踪历史代码和迁移状态。

## 开发入口

- 日常开发使用 `develop` 分支。
- `main` 分支用于发布，不直接提交业务开发改动。
- 每个服务仓库独立提交、独立推送；根聚合工程和子模块拥有独立提交历史。
- 前端改动优先进入 `flyingjack-cloud-frontend`，不要分散到旧的服务前端仓库。
- 提交前先确认当前仓库和当前分支，避免在根目录一次性提交多个子模块改动。

详细说明见：

- [提交代码手册](https://github.com/flyingjack-cloud/flyingjack-cloud/blob/main/README.md)

## 构建与发布

- 后端服务使用 Maven 构建。
- `common-lib` 在 `develop` 阶段由 CI 使用最新源码本地安装。
- `common-lib` 在 `main` 发布后进入 GitHub Packages，下游服务通过固定版本消费。
- 下游服务的 `common-lib` 版本更新由 Renovate 定期检查并自动创建 PR。
- 镜像构建、GitOps 更新和 ArgoCD 同步由 GitHub Actions 流水线处理。

## 协作约定

- 提交信息使用 Conventional Commit 风格，例如 `feat(auth-service): add login audit`。
- 公共配置、依赖版本和 CI 文件改动需要尽量小步提交。
- 修改 `common-lib` 时，要关注下游服务的兼容性。
- 修改业务服务时，优先在对应服务仓库内完成提交，不把无关仓库改动混在一起。

## 推荐阅读顺序

1. 先看 [flyingjack-cloud 根工程 README](https://github.com/flyingjack-cloud/flyingjack-cloud/blob/main/README.md)，了解整体提交流程。
2. 前端开发进入 [flyingjack-cloud-frontend](https://github.com/flyingjack-cloud/flyingjack-cloud-frontend)。
3. 后端开发进入对应业务服务仓库查看本地启动和服务说明。
4. 涉及公共能力时，再查看 [common-lib](https://github.com/flyingjack-cloud/common-lib)。
