# CHANGELOG

本项目的变更记录。提交信息遵循 `type: 摘要` 的约定（feat / fix / docs / chore / test）。

## 2026-12-30

### Changed
- `HealthServlet` 统一继承 `BaseServlet`，与其它 9 个 Servlet 保持一致。
- `AuditLogDao.insert` 显式使用 `Object[] params` + QueryRunner 参数化查询，并补充说明注释。
- `OrderService` 抽出静态流转表 `TRANSITIONS` 与 `allowedTargets()`，`updateStatus()` 据此校验（终态 CANCELLED/REFUNDED 不可流转）。
- `OrderDao.trend()` 改为 `?` 占位参数；新增 `trendEndingAtLatestOrder()` 回退窗口；`DashboardService` 在近 7 天无订单时展示最近有订单的 7 天窗口。
- 修复 JDBC 4.2 下 `MAX(datetime)` 返回 `LocalDateTime` 的兼容问题。
- `BaseServlet` 新增 `pageParam()` 统一校验页码（缺省、非数字、0、负数按第 1 页）；5 个列表 Servlet 统一使用，Service 仍做上限/末页收敛，DAO 继续使用 `LIMIT ? OFFSET ?` 参数化。

### Added
- `docs/10-第二次评语整改说明.md`：逐条评语核查、修改与验证记录。
- `docs/11-第三次评语核查与整改说明.md`：逐条核查 8 项评语、实测证据、事务块扫描与答辩准备提示核查。

## 2026-11-17

### Added
- `HealthServlet`（`GET /health`）：返回应用与数据库连通性 JSON，便于部署后一条命令验收。
- `HealthStatus` DTO：固定字段的轻量返回体，不引入 JSON 库。
- `scripts/verify-deploy.ps1`：健康检查、登录页、登录、后台看板四项一键验证。
- `scripts/health-check.ps1`：只查 `/health` 的巡检脚本，退出码可用于流水线。
- `scripts/init-db.ps1`：按顺序执行 `schema.sql` 与 `data.sql` 并打印数据量。
- `sql/verify.sql`：部署后的数据级只读校验（表数量、各表行数、管理员、待审商品、订单状态分布）。
- `DEPLOY.md`：命令速查版部署手册（环境检查、初始化、构建、部署、验证、故障分支）。
- `docs/06-实验对应说明.md`：8 次实验与仓库文件的对应关系。
- `docs/07-环境与版本矩阵.md`：本机实测版本与兼容性说明。
- `docs/08-配对部署验证.md`：配对部署的记录与评审。
- `docs/09-常见问题补充.md`：容器启动失败、JDK 版本不符两例的真实排查。
- `.gitattributes`：统一换行与编码规则，避免 Windows 下脚本被改成 LF。

## 2026-11-03

### Added
- 初始化仓库。
- 上传校园二手交易平台后台管理系统（完整源码、SQL、脚本与文档）：49 个 Java 类、19 个 JSP、6 张表。
