# 物资通 StockFlow

物资通是一套面向单仓库的烟草和酒水库存管理系统。工作人员可以扫码登记采购入库、领用出库、关联退库和库存调整，查询结存与单据，并导出 Excel。管理员在工作台的「管理中心」维护物资、供应商、子公司、用户和扫码规则。

客户端使用 uni-app、Vue 3 和 TypeScript，支持 H5、微信小程序与 Android/iOS App。后端使用 FastAPI 和 SQLite，为已登录用户提供同一套库存数据。

## 本地快速开始

需要 Python 3.11+ 和 Node.js 18+。以下 PowerShell 命令分别在两个终端执行，两个终端都从仓库根目录开始。

### 1. 启动后端

```powershell
Set-Location backend
py -3.11 -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.lock
$env:STOCKFLOW_DB_PATH = './data/stockflow-dev.db'
$env:STOCKFLOW_JWT_SECRET = ([guid]::NewGuid().ToString('N') + [guid]::NewGuid().ToString('N'))
$env:STOCKFLOW_ADMIN_USERNAME = 'admin'
$env:STOCKFLOW_ADMIN_PASSWORD = Read-Host '设置管理员初始密码（10 到 256 个字符）'
.\.venv\Scripts\python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --workers 1 --no-access-log
```

Linux/macOS 使用 `python3 -m venv .venv` 创建虚拟环境，使用 `.venv/bin/python` 安装依赖和启动 Uvicorn，并通过 `export` 设置相同的环境变量。

示例使用独立的开发库 `backend/data/stockflow-dev.db`。后端在用户表为空时用初始密码创建管理员。再次启动时，已有管理员沿用数据库中的密码。完整配置项见 [后端环境模板](backend/.env.example)。

启动后打开 [Swagger UI](http://127.0.0.1:8000/docs)。接口契约以 FastAPI 生成的 [OpenAPI 文档](http://127.0.0.1:8000/openapi.json) 为准。

### 2. 启动 H5

```powershell
Set-Location frontend
npm ci
$env:VITE_API_PROXY_TARGET = 'http://127.0.0.1:8000'
npm run dev:h5
```

打开终端显示的本地地址，用 `admin` 和刚设置的密码登录。H5 开发服务通过 `/api` 代理访问本机后端。后续可以将代理目标写入 `frontend/.env`，重启开发服务后生效。浏览器扫码需要在 `localhost` 或 HTTPS 页面上开启摄像头权限。其他配置见 [前端环境模板](frontend/.env.example)。

## 功能与操作入口

| 入口 | 功能 |
| --- | --- |
| 工作台 | 查看快捷操作和最近单据，管理员可进入管理中心 |
| 业务 | 办理采购入库、领用出库、关联退库和盘盈盘亏 |
| 库存 | 查询物资结存、完整箱、开箱余量和散瓶数量，按当前筛选导出库存 Excel |
| 单据 | 按物资、供应商、领用公司、日期和箱码查询，批量导出筛选结果中的普通出入库单，也可在详情页导出单张普通出入库单 |

- **库存登记**。用入库单建立初始库存。烟草支持手工数量录入和一物一码，酒水按箱码与散瓶登记。开箱后的余瓶仍绑定原箱码，散瓶独立计量。普通出入库支持相机连扫，保存单据后更新库存。[酒水箱码与散瓶规则](documents/design/alcohol-flow.md)
- **领用与退库**。出库时选择领用公司，单据保存制单时的公司名称。退库从原出库单详情发起，数量以原单可退余量为准。盘点差异通过库存调整单登记，并填写原因。
- **整单出库**。打开采购入库单详情，点击「整单出库」，选择领用公司并确认。系统沿用原单的数量、箱码和独立编码。散瓶及按数量管理的物资使用当前库存，全单库存校验通过后才会扣减。入库单和生成的出库单可以相互查看。
- **账号与权限**。管理员先在「组织机构」维护子公司，再在「用户管理」录入数字工号、姓名和所属公司。已有用户补录工号后可用工号和原密码登录，历史单据继续关联该用户。管理员可在单据详情删除误录单据并回退库存和编码状态，系统会检查关联退库及后续库存依赖。

## 检查与构建

后端在 `backend/` 中安装测试依赖并运行测试。测试使用临时 SQLite 数据库。

```powershell
.\.venv\Scripts\python -m pip install -r requirements-dev.lock
.\.venv\Scripts\python -m pytest -q
```

在 `frontend/` 安装依赖后，运行 `npm run type-check` 检查 TypeScript 类型。按目标平台执行构建。

| 目标 | 命令 | 后续步骤 |
| --- | --- | --- |
| H5 | `npm run build:h5` | 将静态文件部署到 Web 服务 |
| 微信小程序 | `npm run build:mp-weixin` | 在微信开发者工具中导入产物，配置 `request` 和 `downloadFile` 合法域名 |
| Android/iOS | `npm run build:app` | 使用 HBuilderX 运行到设备，通过签名和打包生成 APK 或 IPA |

发布客户端前，在构建环境或 `frontend/.env` 设置 `VITE_API_BASE_URL`，指向设备可访问且信任的 HTTPS API 地址。变量留空时客户端沿用 [源码中的默认地址](frontend/src/api/defaults.ts)。原生 App 需在 HBuilderX 配置应用标识和签名，并在真机验证登录、相机扫码、出入库和 Excel 文件预览。

## 部署与升级

Compose 启动前需准备对应标签的后端镜像，并用所在平台的初始化脚本生成或沿用 `stockflow.env`。数据库持久化在 `stockflow-data` 命名卷。Linux 配置挂载已有的外部卷，后端绑定本机端口，可通过 Caddy 提供 HTTPS。

升级前备份 SQLite，核对镜像标签和数据库迁移版本，升级时保留现有配置和数据卷。[Windows 部署](deployment/README.md#windows-使用-docker-compose) · [Linux 部署](deployment/README.md#linux-云服务器使用-docker-compose) · [发布清单](deployment/release.yaml)

## 目录与文档

| 目录 | 内容与入口 |
| --- | --- |
| `backend/` | FastAPI、数据库迁移、事务、测试与备份脚本。[后端说明](backend/README.md) · [API 请求示例](backend/docs/api-examples.md) |
| `frontend/` | uni-app 页面、扫码组件与 API 客户端。[前端说明](frontend/README.md) |
| `deployment/` | Compose、Caddy、初始化和升级脚本。[部署手册](deployment/README.md) |
| `documents/` | 系统设计、工程结构与业务规则。[公共文档索引](documents/README.md) · [系统设计](documents/design/SDD.md) |
