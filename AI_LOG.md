# AI_LOG —— AI 辅助开发记录

> 适用项目：校园二手交易平台后台管理系统（campus-trade-admin）
> 记录人：吉君豪（24110741084，24 软工 2 班）
> 记录方式：每次使用 AI 后，按「时间 → 任务 → prompt 摘要 → AI 输出 → 人工核对与修改 → 验证证据」记录。

## 一、AI 使用总原则

1. AI 输出只作为草稿，必须由本人阅读、运行、检查后才进入仓库。
2. 涉及技术选型、技术栈版本、是否升级框架的判断由本人做，不采信 AI 的默认建议。
3. AI 生成的命令由本人在本机执行并留日志/截图；未经运行验证的代码不写入报告结论。
4. 与本人技术基线（本课程设计采用 Jakarta EE 9+ / Tomcat 11 / JDK 25 / MySQL 8）不一致的 AI 建议一律拒绝并记录。

## 二、逐条记录

| 日期 | 任务 | prompt 摘要 | AI 输出 | 人工核对与修改 | 验证证据 |
| --- | --- | --- | --- | --- | --- |
| 2026-11-17 | 项目在本机运行与部署 | “把仓库里的项目在本机跑起来，不要改源码” | 判断项目需要 Tomcat 10+；复制 Tomcat 11.0.22 到工作目录部署 war；给出启动命令 | 采纳。坚持不改原仓库源码；容器只用工作目录副本 | `catalina` 日志出现 `campus-trade-admin.war` 部署完成行；首页 302 跳登录页 |
| 2026-11-17 | 定位容器启动失败 | 启动即退出，日志只写“子容器启动失败” | 定位到 `conf/server.xml` 里残留的 `Struts2Demo` Context 缺少 log4j 依赖 | 采纳，删除副本中的该 Context 行 | 容器正常启动，9 个 Servlet 上下文加载成功 |
| 2026-11-17 | 统一 JDK 版本 | 日志显示 JDK 24 与 setenv.bat 不一致 | 指出 `bin/setclasspath.bat` 首行硬编码 `set JRE_HOME=D:\jdk`，会覆盖 `setenv.bat` | 采纳，注释该行，由 `setenv.bat` 统一管理 JAVA_HOME/JRE_HOME | 启动日志 `Java虚拟机版本: 25.0.4.1` |
| 2026-11-17 | 添加健康检查与部署验证 | “加一个部署后能一键判断成功与否的检查” | 新增 `/health` 健康检查 Servlet 与 `HealthStatus` DTO，输出应用与数据库连通性 | 审核后采纳；确认接口不暴露业务数据 | `GET /health` 返回 `status:UP`、`database.ok:true`；`verify-deploy.ps1` 5 项 PASS |
| 2026-11-17 | 新增部署脚本和文档 | “补部署验证脚本、初始化脚本、故障排查” | 生成 `verify-deploy.ps1`、`health-check.ps1`、`init-db.ps1`、`sql/verify.sql`、`DEPLOY.md`、`docs/06~09` | 审核后采纳；把本机真实踩过的坑写入常见问题 | 脚本实际运行通过；文档已提交 |
| 2026-11-17 | 包命名空间冲突判断 | “能不能把项目改成 javax.servlet 以符合实验文档的 JavaEE 8 基线？” | AI 由 jakarta 全面替换为 javax，并改 pom、JSP taglib、web.xml | **拒绝并恢复**：本课程项目技术栈由老师指定为 Jakarta EE 9+ / Tomcat 11；用 `git checkout` 回滚 | `git status` 干净；项目继续在 Tomcat 11 上运行 |
| 2026-11-17 | 生成 8 次实验报告 | 按实验报告要求整理模板、代码说明与截图 | 生成 8 份 docx（按实验作业格式表格、嵌入真实截图） | 逐份审核、补截图、修正环境描述为真机版本 | 8 份报告存入 `实验报告/`（2026-11-26 提交） |
| 2026-11-26 | 报告入库 | 把 8 份实验报告放入仓库并在 README 增加入口 | 在仓库根新增 `实验报告/` 并更新 README 说明 | 采纳 | commit `35529ee`：`9 files changed, 2 insertions(+)` |
| 2026-12-28 | 课程设计仓库迁移 | 按平台要求把选题仓库迁移为 `javaee-cd-2026-24110741084-jijunhao` | AI 整理需求文档、架构与数据库文档、本 AI_LOG，并从原仓库迁移代码与历史 | 采纳；文档内容依据仓库真实代码（49 个 Java 类、6 张表、19 个 JSP）撰写 | 新仓库包含 README、`sql/*.sql`、`AI_LOG.md`、`需求文档.md`、`架构与数据库文档.md` |

## 三、AI 建议与基线冲突记录

| # | AI 建议 | 冲突点 | 处置 |
| --- | --- | --- | --- |
| 1 | 将 `jakarta.servlet` 改为 `javax.servlet`，Tomcat 11 换成 Tomcat 9，以贴合实验文档的 JavaEE 8 基线 | 与本课程项目指定的 Jakarta EE 9+ / Tomcat 11 技术栈冲突；且会改变老师要求的项目形态 | 拒绝，git 回滚原样 |
| 2 | 把 `maven.compiler.release` 从 17 降到 11 | 源码使用 Java 14+ 语法（switch 表达式、instanceof 模式匹配、文本块），release=11 编译失败（13 处报错） | 拒绝，保持 release=17 |
| 3 | 用 Docker Compose 一键部署 | 本机无 Docker 运行时，无法验证，属于“写了也证明不了” | 未采用，使用独立 Tomcat 11 副本 + 手工 WAR 部署 |
| 4 | 通过 `sql/schema.sql` 之外另建 H2 内存库方便演示 | 课程基线要求 MySQL 8，且数据要持久化 | 拒绝，坚持 MySQL 8 |

## 四、人工验证清单（AI 输出入库前）

- [x] 修改是否只用在工作目录副本，原仓库是否可 `git diff` 确认
- [x] 编译是否通过（`mvn -B clean package`）
- [x] 部署是否成功（catalina 日志出现部署完成行）
- [x] 关键页面是否可访问（登录 → 看板 → 商品审核 → 订单详情）
- [x] 数据库是否可连通（`/health` 的 `database.ok`）
- [x] 是否写入了不应该出现的凭据、临时文件或未验证结论
