# AI_LOG —— AI 辅助开发记录

> 适用项目：校园二手交易平台后台管理系统（campus-trade-admin）
> 记录人：吉君豪（24110741084，24 软工 2 班）
> 记录方式：每次使用 AI 后，按「prompt 摘要 → AI 输出 → 人工核对与修改 → 验证证据」四段记录。
> 说明：为避免宽表格在阅读器中被截断，本文件采用逐条分节，每条记录四段齐全。

## 一、AI 使用总原则

1. AI 输出只作为草稿，必须由本人阅读、运行、检查后才进入仓库。
2. 涉及技术选型、技术栈版本、是否升级框架的判断由本人做，不采信 AI 的默认建议。
3. AI 生成的命令由本人在本机执行并留日志/截图；未经运行验证的代码不写入报告结论。
4. 与本人技术基线（Jakarta EE 9+ / Tomcat 11 / JDK 25 / MySQL 8）不一致的 AI 建议一律拒绝并记录。

## 二、逐条记录

### 1. 2026-11-17 · 项目在本机运行与部署

- **prompt 摘要**：“把仓库里的项目在本机跑起来，不要改我仓库的源码”。
- **AI 输出**：判断项目依赖 `jakarta.servlet` 6.1，需要 Tomcat 10+；本机有 Tomcat 11.0.22；
  给出把 Tomcat 11 复制到工作目录、部署 `campus-trade-admin.war`、启动容器的命令。
- **人工核对与修改**：采纳。坚持不改原仓库源码；容器只用工作目录副本 `tomcat11`。
- **验证证据**：`catalog` 控制台出现 `campus-trade-admin.war 的部署已在[4,695]ms内完成`；
  `http://localhost:8080/campus-trade-admin/` 返回 302 跳转 `/login`；
  `admin / 123456` 登录成功，`/admin/dashboard` 返回 200（32 KB 页面）。

### 2. 2026-11-17 · 定位容器启动失败

- **prompt 摘要**：“war 一放进 webapps，Tomcat 启动就退出，日志只写‘子容器启动失败’”。
- **AI 输出**：定位到 `conf/server.xml` 第 139 行残留的 `Struts2Demo` Context，
  指向的旧目录缺 `log4j-core`，启动时注解扫描抛 `NoClassDefFoundError`。
- **人工核对与修改**：采纳，只在副本 `tomcat11/conf/server.xml` 中删除该 Context 行。
- **验证证据**：重启后 catalina 日志依次出现
  `Server.服务器版本: Apache Tomcat/11.0.22`、
  `campus-trade-admin.war 的部署已在[4,695]ms内完成`、
  `服务器在[5567]毫秒内启动`；`GET /campus-trade-admin/` 返回 302，应用可用。

### 3. 2026-11-17 · 统一 JDK 版本

- **prompt 摘要**：“`/health` 显示 javaVersion 24.0.2，但 setenv.bat 写的是 JDK 25”。
- **AI 输出**：指出 `bin/setclasspath.bat` 首行硬编码 `set JRE_HOME=D:\jdk`，会覆盖 `setenv.bat`。
- **人工核对与修改**：采纳，注释该行，由 `setenv.bat` 统一设置 `JAVA_HOME` 并清空 `JRE_HOME`。
- **验证证据**：启动日志 `Java 环境变量: D:\Program Files\Java\jdk-25.0.4.1`、
  `Java虚拟机版本: 25.0.4.1+1-LTS-5`；`/health` 返回 `"javaVersion":"25.0.4.1"`。

### 4. 2026-11-17 · 添加健康检查与部署验证

- **prompt 摘要**：“加一个部署后能一键判断成功与否的检查”。
- **AI 输出**：新增 `/health` 健康检查 Servlet 与 `HealthStatus` DTO，
  返回 app、status、javaVersion、serverInfo、contextPath、time、database 字段。
- **人工核对与修改**：审核后采纳；确认接口只暴露版本与数据库连通性，不暴露业务数据；
  对应新增 `scripts/verify-deploy.ps1` 的检查项。
- **验证证据**：`curl http://localhost:8080/campus-trade-admin/health` 返回
  `{"status":"UP","javaVersion":"25.0.4.1","serverInfo":"Apache Tomcat/11.0.22","database":{"ok":true,"message":"MySQL 连接正常"}}`；
  `verify-deploy.ps1` 输出 5 个 `[PASS]`：健康检查 / 数据库连通 / 登录页 / 登录接口 / 后台看板。

### 5. 2026-11-17 · 新增部署脚本和文档

- **prompt 摘要**：“补部署验证脚本、数据库初始化脚本、故障排查文档”。
- **AI 输出**：生成 `scripts/verify-deploy.ps1`、`scripts/health-check.ps1`、
  `scripts/init-db.ps1`、`sql/verify.sql`、`DEPLOY.md`、`docs/06~09`（4 篇）。
- **人工核对与修改**：审核后采纳；把本机真实踩过的坑写入常见问题（遗留 Context、JRE_HOME 硬编码、端口冲突）。
- **验证证据**：
  - `powershell -File scripts/verify-deploy.ps1` 输出 5 个 `[PASS]`，最后一行“全部检查通过”；
  - `mysql -uroot -p campus_trade < sql/verify.sql` 返回表数量 6、用户数 7、商品数 14、分类数 6；
  - 8 个新增文件分别提交（提交 `dd986bb` ~ `67735b0`），提交记录可查 `git log --oneline`；
  - `docs/09-常见问题补充.md` 记录了两种真实报错的完整堆栈与处理步骤。

### 6. 2026-11-17 · 包命名空间冲突判断

- **prompt 摘要**：“能不能把项目改成 javax.servlet 以符合实验文档的 JavaEE 8 基线？”
- **AI 输出**：AI 把 15 个 Java 文件、6 个 JSP、web.xml、pom 由 jakarta 全面替换为 javax，并编译通过。
- **人工核对与修改**：**拒绝并恢复**。本课程项目技术栈由老师指定为 Jakarta EE 9+ / Tomcat 11；
  执行 `git checkout -- .` 回滚，`git status` 干净，HEAD 与远端一致。
- **验证证据**：回滚后 `git status --short` 无输出；`git log -1` 为 `63c8cf5`；
  项目重新在 Tomcat 11 上部署，`/health` 返回 `status=UP`。

### 7. 2026-11-17 · 生成 8 次实验报告

- **prompt 摘要**：“按实验报告要求与给定格式生成 8 份实验报告，附真实截图”。
- **AI 输出**：生成 8 份 docx（课程作业表格格式：基本信息 / 题目或任务 / 解答及实验步骤 / 附上代码文件），
  在最后一栏嵌入源码 zip 对象。
- **人工核对与修改**：逐份审核、补真实截图、把环境描述改为本机实际版本（Tomcat 11 / JDK 25）。
- **验证证据**：8 份 docx 用 python-docx 重新打开校验：表格 6 行 4 列、无缺图占位；
  截图 58 张来自真实运行环境；文件大小 0.57~3.59 MB。

### 8. 2026-11-26 · 实验报告入库

- **prompt 摘要**：“把 8 份实验报告放进仓库，README 加一个入口”。
- **AI 输出**：在仓库根新增 `实验报告/` 目录（8 个 docx），README 顶部加一行指引。
- **人工核对与修改**：采纳；确认只新增文件，原有文件只有 README 增加 2 行。
- **验证证据**：提交 `35529ee`，`git show --stat`：`9 files changed, 2 insertions(+)`；
  GitHub API 查询 `contents/实验报告` 返回 8 个 docx，大小与本地一致。

### 9. 2026-12-28 · 课程设计仓库迁移

- **prompt 摘要**：“按平台要求把选题仓库迁移为 `javaee-cd-年份-学号-姓名拼音`，补齐 README、数据库脚本、AI_LOG、需求文档、架构与数据库文档”。
- **AI 输出**：新建仓库 `javaee-cd-2026-24110741084-jijunhao`；
  整理 `需求文档.md`、`架构与数据库文档.md`、`AI_LOG.md`；README 文档索引加三条链接；
  推送原仓库全部历史 + 新文档。
- **人工核对与修改**：采纳；文档内容依据仓库真实代码（49 个 Java 类、19 个 JSP、6 张表）撰写；
  在平台「我的令牌」保存新仓库地址和 GitHub PAT（classic，scope=repo，30 天）。
- **验证证据**：新仓库 HEAD `f1279ed`，17 次提交；
  GitHub API `git/trees/main?recursive=1` 共 176 个条目，可检出 `README.md`、`AI_LOG.md`、
  `需求文档.md`、`架构与数据库文档.md`、`sql/schema.sql`、`sql/data.sql`、`sql/verify.sql`；
  平台「我的作业」两条「JAVA EE课程设计」显示 `latest_sha=f1279ed`、提醒状态 `pending`。

### 10. 2026-12-28（第二轮）· 按老师评语修复文档截断

- **prompt 摘要**：老师评语指出：需求文档 FR-06 功能需求表格“被截断”、架构与数据库文档 service 层说明“被截断”、
  README 技术栈表“被截断”、data.sql 用户 zhaolei 记录“被截断”、AI_LOG 验证证据列“被截断”；
  要求立即修复所有被截断的表格和脚本内容、补全描述、检查 SQL 完整性。
- **AI 输出**：把 `需求文档.md` 第 3 章功能需求表拆为 **FR-01 ~ FR-10 逐条小节**（含 FR-06 用户管理完整描述）；
  `架构与数据库文档.md` 的分层职责表改为短表 + 逐层详细说明（含 service 层各 Service 职责）；
  README 技术栈表缩短并新增“数据库说明”段（MySQL 8.0.46、库名 campus_trade、环境变量）；
  `sql/data.sql` 的 t_user 的 7 条记录拆为 7 个独立 `INSERT IGNORE` 语句；
  AI_LOG 由宽表格改为逐条分节（每条 4 段齐全）；并把文档里的 `release=17` 更正为与 pom 一致的 `release=21`。
- **人工核对与修改**：核对 pom 的 `maven.compiler.release` 为 21、README 的“编译目标 Java 21”一致；
  核对 `sql/data.sql` 的 7 条用户记录完整（含 zhaolei 的 PBKDF2 摘要）。
- **验证证据**：`mvn -B clean package` 构建通过；
  用 MySQL 8.0.46 重新执行 `sql/schema.sql` + `sql/data.sql` 无报错，`t_user` 查询到 7 行（admin、linxia、chenyu、zhaolei、sunqi、wujia、baduser）；
  新仓库提交并推送后，平台两条「JAVA EE课程设计」作业显示最新 commit 与本轮提交一致、`pending`。

### 11. 2026-12-30 · 按第二次评语整改代码

- **prompt 摘要**：老师第二轮评语指出：HealthServlet 未继承 BaseServlet；AuditLogDao.insert 未用 QueryRunner 参数化；
  订单状态机流转未完整实现；DashboardService 近 7 天订单趋势返回空；提交信息建议统一为“模块: 问题描述”。
- **AI 输出**：
  - `HealthServlet` 改为 `extends BaseServlet`（去掉 `HttpServlet` import）；
  - `AuditLogDao.insert` 改为普通字符串 SQL + `Object[] params` 的 `qr.update(connection, sql, params)`，补 Javadoc；
  - `OrderService` 抽取 `TRANSITIONS` 静态流转表与 `allowedTargets(status)`，`updateStatus()` 用它校验；
  - `OrderDao.trend()` 参数化（`INTERVAL ? DAY`），新增 `trendEndingAtLatestOrder()` 回退窗口；
  - `DashboardService.load()` 在近 7 天无订单时回退到最近订单日期为终点的 7 天窗口，`buildTrend(raw, anchor)` 补 0。
- **人工核对与修改**：核查发现 `AuditLogDao.insert` 原本已用 QueryRunner 参数化（全 DAO 无 Statement），
  仅为可读性重写并补注释；状态机 `nextStatuses` 原已覆盖 5 个状态，统一为单一数据源；
  修复 JDBC 4.2 下 `MAX(datetime)` 返回 `LocalDateTime` 的 ClassCastException（实测时发现）。
- **验证证据**：
  - `mvn -B clean package` BUILD SUCCESS（war 29.3 MB）；
  - `GET /campus-trade-admin/health` → 200，`status:UP`，`database.ok:true`；
  - `GET /admin/dashboard` → 200，趋势 7 天：10-25:1、10-26:0、10-27:1、10-28:1、10-29:1、10-30:2、10-31:1；
  - 订单 1004：POST `/admin/orders` targetStatus=PAID → 302；`t_order.status=PAID`、`pay_time=2026-12-30 03:08:17`，
    `t_audit_log` 新增一条 `action=PAY, before=PENDING_PAYMENT, after=PAID`；
  - 非法跳转 PAID→COMPLETED → 302 回详情页，状态仍为 PAID（被 Service 拒绝）。

### 12. 2026-12-30 · 第三次评语逐条核查与分页入口统一

- **prompt 摘要**：第三轮评语指出 8 个代码/接口问题：HealthServlet 未继承 BaseServlet、AuditLogDao.insert 仍拼接 SQL、
  订单状态机允许 CANCELLED→COMPLETED、举报信用扣分未更新、看板最近订单缺 buyerName、
  商品审核缺审核人、PageHelper 分页参数未校验、OrderService.changeStatus 事务未包含日志；
  同时给出 Filter 链、状态机、PBKDF2 和 DbUtils 事务的答辩准备提示。
- **AI 输出 / 人工核查**：逐项对照当前 `1cfdbab` 源码后确认，前两项是上一轮已修复的问题
  （`HealthServlet extends BaseServlet`、`AuditLogDao.insert` 使用 `Object[] params`）；
  订单状态机的 `TRANSITIONS` 不包含 `CANCELLED/REFUNDED`，`updateStatus()` 先校验 `allowedTargets()`；
  `ReportService.handle()` 的 WARN 分支调用 `UserDao.updateCredit(..., -5)`；
  `DashboardData.getRecentOrders()` 返回 `List<Order>`，`OrderDao` 已映射 `buyerName`；
  `ProductService.audit()` 写 `ProductDao.audit(..., auditBy)` 和含操作人的日志；
  项目没有 PageHelper、`getRecentOrders` 的 Service 方法、`/product/approve`、`OrderService.changeStatus`。
- **采纳并修改**：接受“统一分页参数校验”的建议，在 `BaseServlet` 新增 `pageParam()`（缺省、非数字、0、负数都按第 1 页），
  5 个列表 Servlet 统一调用；Service 的末页收敛和 DAO 的 `LIMIT ? OFFSET ?` 保持不变。
- **验证证据**：
  - `mvn -B -q -o clean package` → exit 0，war 约 29.3 MB；
  - 部署后 `GET /health` → 200，`status=UP`、`database.ok=true`；`POST /login` → 302 到 `/admin/dashboard`；
  - 非法页码 `page=-5/abc/999999`（商品、订单、举报、用户、日志）全部返回 200；
  - 订单 1005 `CANCELLED → COMPLETED` 被拒绝，状态仍为 CANCELLED，审计日志数保持 12；
  - 举报 #2 执行 `RESOLVED + WARN`：用户 #7 信用分 55 → 50，新增 REPORT/HANDLE、USER/WARN 两条日志；测试数据已恢复；
  - 商品 #1 执行审核通过：`audit_by=1`、`audit_time` 写入，日志 `PRODUCT #1 APPROVE / operator_name=平台管理员`；测试数据已恢复；
  - 扫描 13 处 `DbUtil.inTransaction`，全部包含 `auditLogDao.insert`；详见 `docs/11-第三次评语核查与整改说明.md`。

## 三、AI 建议与基线冲突记录

| # | AI 建议 | 冲突点 | 处置 |
| --- | --- | --- | --- |
| 1 | 将 `jakarta.servlet` 改为 `javax.servlet`，Tomcat 11 换 Tomcat 9 | 与老师指定的 Jakarta EE 9+ / Tomcat 11 冲突 | 拒绝，git 回滚 |
| 2 | release 从 21 降到 11 | 源码使用 Java 14+ 语法，release=11 编译失败（13 处错误） | 拒绝，保持 release=21 |
| 3 | Docker Compose 一键部署 | 本机无 Docker 运行时，无法验证 | 未采用，使用独立 Tomcat 11 副本 |
| 4 | 另建 H2 内存库演示 | 课程基线要求 MySQL 8，数据需持久化 | 拒绝，坚持 MySQL 8 |

## 四、人工验证清单（AI 输出入库前）

- [x] 修改是否只用在工作目录副本，原仓库是否可 `git diff` 确认
- [x] 编译是否通过（`mvn -B clean package`）
- [x] 部署是否成功（catalina 日志出现部署完成行）
- [x] 关键页面是否可访问（登录 → 看板 → 商品审核 → 订单详情）
- [x] 数据库是否可连通（`/health` 的 `database.ok`）
- [x] 是否写入了不应该出现的凭据、临时文件或未验证结论
