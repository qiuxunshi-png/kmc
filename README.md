# KMC 综合管理系统

KMC 现场使用的四套内部管理系统，统一收纳在本仓库，由 GitHub Pages 静态托管。

**统一入口：<https://qiuxunshi-png.github.io/kmc/>**

---

## 一、系统清单

| 系统 | 目录 | 版本 | 云端数据库（Supabase 项目） |
|---|---|---|---|
| 车辆管理 Fleet Management | [`vehicle/`](./vehicle/) | V35.7 | `asizrzuuwcgrygkdttgt` |
| 安保管理 Security SiteOps | [`security/`](./security/) | V15.0 | `wwtkagzvdxgvcagwvvdz` |
| 后勤物资 Logistics Inventory | [`logistics/`](./logistics/) | v3.7 | `jqxdiomkyeojofclpvyq` |
| 车辆调度 Vehicle Dispatch | [`dispatcher/`](./dispatcher/) | — | `ssydtlyybnknxxdsuimx` |

四个系统**各自独立**：独立的登录、独立的账号体系、独立的云端数据库。互不影响，一个系统故障不牵连其他三个。

---

## 二、各系统功能

### 车辆管理 · `vehicle/`

驾驶与车辆运维的完整闭环。

- **仪表盘** — 当日概览、待审核数、我的待办
- **我的任务** — 司机接收并执行任务，拍照 + 签字提交
- **加油记录** — 加油量、里程、油耗估算（L/100KM）、票据 / 油机 / 里程三张凭证照
- **车辆档案** — 车牌、里程、车辆照片
- **任务配置** — 每日例行 / 单次工单，执行标准，指派给谁
- **评审** — 待审 / 历史，通过或驳回（驳回需填原因）
- **统计报表** — 油耗与任务完成率，按车辆 / 司机 / 日期筛选
- **排班** — 班次编辑与删除

角色：`01` 总监 / `02` 经理 / `03` 员工。数据表：`app_users` `vehicles` `task_configs` `app_logs` `shifts`。

### 安保管理 · `security/`

现场安保的巡逻、督察与应急处置。

- **任务** — 巡逻任务列表与执行
- **督察上报** — 拍照取证 + 双方签字，上报违规
- **SOS 紧急求救** — 火灾 / 入侵 / 事故 / 医疗，一键上报
- **记录中心** — 全部记录浏览、筛选、导出 PDF / Excel
- **团队** — 员工账号、配置中心、荣誉榜

数据表：`kmc_submissions` `kmc_tasks` `kmc_staff`。

### 后勤物资 · `logistics/`

库房物资的收发存台账。

- **入库** — 物资入库登记、批量提交、签字确认
- **出库** — 部门领用、用途记录
- **领用规则** — 可领用物资与限额配置
- **库存台账 / 操作日志**
- **数据导出** — PDF / Excel

分级：库管员 / 管理员（含隐藏的超级权限入口）。数据表：`kmc_core`（单表存储全部数据）。

### 车辆调度 · `dispatcher/`

各部门用车申请与调度派车。

- **提交申请** — 用车部门、人数、目的地、事由
- **仪表盘 / 调度** — 待派车辆申请，指派司机与车辆
- **司机** — 司机池与当日出车
- **车池** — 车辆状态
- **记录 / 日报** — 出车记录检索、按日汇总
- **设置** — 部门、车辆、规则维护

数据表：`users` `requests` `vehicles` `drivers` `dispatches` `depts` `rules`。

---

## 三、技术形态

**纯静态前端，无构建步骤。** 每个系统是独立的单文件（或近单文件）HTML 应用，直接由 GitHub Pages 托管，浏览器打开即用。

| 系统 | 技术栈 |
|---|---|
| 车辆管理 | Vue 3 + Tailwind（CDN）+ Supabase + IndexedDB 离线队列 |
| 安保管理 | Vue 3 + Tailwind（CDN）+ Chart.js + SheetJS + jsPDF |
| 后勤物资 | 原生 JavaScript，无框架 + Supabase + SheetJS / jsPDF |
| 车辆调度 | 原生 JavaScript，无框架 + Supabase |

共同点：

- **离线优先** — 断网时数据存本机（localStorage / IndexedDB），恢复网络后自动同步云端
- **Supabase 直连** — 前端直接访问 Supabase REST 与 Storage，无自建后端
- **CDN 依赖** — Vue / Tailwind / Chart.js 等均从 CDN 加载，**离线打开需要浏览器已有缓存**
- **移动端适配** — 手机浏览器直接使用，可「添加到主屏幕」

---

## 四、目录说明

```
kmc/
├── index.html              统一入口门户
├── README.md               本文件
├── vehicle/index.html      车辆管理 V35.7
├── security/               安保管理 V15.0
│   ├── index.html
│   ├── sw.js               离线缓存 Worker（当前页面未注册，留作备用）
│   └── manifest.json       PWA 清单
├── logistics/index.html    后勤物资 v3.7
├── dispatcher/index.html   车辆调度
└── docs/                   数据库脚本与交付文档
    ├── supabase建表.sql
    ├── supabase升级脚本-一键执行.sql
    ├── KMC调度系统-修复报告.md
    ├── KMC调度系统-增量交付报告-20260816.md
    ├── 云同步改造-现状审查.md
    └── 云同步改造-测试清单.md
```

---

## 五、维护须知

### 改代码

各系统都是**独立单文件**，改动互不影响。改哪个系统就改哪个目录下的 `index.html`，推送后 GitHub Pages 约 1 分钟自动更新。

改动前建议先在本地用浏览器打开验证，再推送。

### 新增系统

新建子目录放入 `index.html`，然后在根 `index.html` 的卡片网格里加一张卡片即可。

**必须检查两件事**：

1. **localStorage 键名不能与现有系统重名** —— 同一域名下 localStorage 是共享的，键名撞车会互相覆盖登录态。现有键名：`kmc_session`、`kmc_user_session_v13`、`kmc_config_v13_9_manual`、`kmc_offline_records_v14`、`kmc_v67`、`kmc2_*`、`kmc_last_backup`
2. **IndexedDB 库名不能重名** —— 目前仅车辆管理使用 `kmc_v35`。另外 Service Worker 的 cache 名是域名级全局的（`kmc-siteops-cache-v1`），再加 SW 时要换名

### 云端数据库

四个系统分别对应四个 Supabase 项目，前端通过 `anon` key 直连。**修改表结构请先在 Supabase 控制台操作**，再改前端代码。

数据库建表与升级脚本在 `docs/` 目录。

---

## 六、历史沿革

本仓库由四个独立仓库合并而来：

| 原仓库 | 原地址 | 现状 |
|---|---|---|
| `kmc-cheliangguanli` | `/kmc-cheliangguanli/` | 已改为跳转页 |
| `kmc-Security` | `/kmc-Security/` | 已改为跳转页 |
| `kmc-houqinwuzi` | `/kmc-houqinwuzi/` | 已改为跳转页 |
| `kmc-dispatcher` | `/kmc-dispatcher/` | 已改为跳转页 |

四个旧地址仍然可以访问，会自动跳转到本仓库对应目录，**现场已保存的书签无需更换**。

另有一个已废弃的 `kmc-system` 仓库（2026-06，Express + SQLite + JWT 后端的整合尝试，从未部署上线），与本仓库无关，未纳入。

---

## 七、安全提示

本仓库为 **public**，页面源码公开可读。这意味着：

- 前端代码里的 Supabase `anon` key 是公开的
- 数据安全依赖 **Supabase 的行级安全策略（RLS）**，而非前端代码
- 各系统的登录校验在前端完成，**不是真正的安全边界**

若要存放敏感数据，请在 Supabase 侧收紧 RLS 策略，或改为后端代理架构。
