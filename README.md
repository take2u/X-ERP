# X-ERP

X-ERP 是面向中小微企业的进销存与业务管理系统，覆盖商品、客户、
供应商、报价、订单、进货、销售、库存、资金、对账、报表、合同、
发票、打印模板、商户与权限等业务。

本仓库用于提供 Windows 和 macOS 客户端的完整安装包与自动更新包。

## 下载

- [GitHub Releases](https://github.com/take2u/X-ERP/releases)
- [Gitee Releases](https://gitee.com/heartz88/X-ERP/releases)

| 文件 | 用途 |
|---|---|
| `xerp-winRelease.zip` | Windows 完整安装包，新用户下载 |
| `xerp-winUpdate.zip` | Windows 自动更新包，由程序自动下载 |
| `xerp-macRelease.zip` | macOS 完整安装包，新用户下载 |
| `xerp-macUpdate.zip` | macOS 自动更新包，由程序自动下载 |

一般用户只需要下载对应平台的 `Release` 完整包。`Update` 包由客户端
检查到新版本后自动使用，不需要手动下载。

## Windows 使用

1. 下载并解压 `xerp-winRelease.zip`。
2. 建议将 `winRelease` 中的文件放到固定目录，例如 `E:\XERP`。
3. 双击 `X-ERP.bat` 启动。
4. 首次启动会自动初始化独立数据库 `baozi`，数据库端口为 `3309`。
5. 系统页面地址为 `http://127.0.0.1:6199`。
6. 双击 `X-Stop.bat` 停止系统。

Windows 程序目录中的主要数据：

```text
config.yaml                 系统配置
data\mysql                  X-ERP 独立数据库文件
data\contracts              合同文件
data\backup-state           备份状态
web\uploads                 合同章、商品图片和附件
logs                        运行日志
```

升级时必须保留 `config.yaml`、`data`、`web\uploads` 和 `logs`。

## macOS 使用

1. 下载并解压 `xerp-macRelease.zip`。
2. 双击 `X-ERP.command` 启动。
3. 首次启动会自动初始化独立数据库 `baozi`，数据库端口为 `3309`。
4. 系统页面地址为 `http://127.0.0.1:6199`。
5. 双击 `停止 X-ERP.command` 停止系统。

如果 macOS 因下载来源限制阻止运行，可在确认安装包来源可信后执行：

```bash
xattr -dr com.apple.quarantine /路径/macRelease
```

## 从老系统迁移

Windows 完整包内提供 `迁移老系统数据.bat`：

1. 将 X-ERP 放到新的独立目录，例如 `E:\XERP`。
2. 停止老系统 Web 后端，但保留老数据库服务运行。
3. 双击 `迁移老系统数据.bat`。
4. 输入老系统目录，默认 `E:\TERP`，然后输入 `YES` 确认。
5. 程序会复制数据、合同和上传文件，核对数量后启动 X-ERP。

迁移只执行一次，不是持续双向同步。迁移不会删除或覆盖老系统数据库。

## 自动更新

启动 `X-ERP.bat` 或 `X-ERP.command` 时，程序会在后台检查 GitHub/Gitee
最新版本。检测到更新后会下载 Update 包，并通过 `manifest` 文件清单
替换程序文件、删除旧程序文件。

更新过程不会覆盖：

- `config.yaml`
- `data/`
- `web/uploads/`
- `logs/`
- 数据库和备份

## 主要功能

- 商品分类、规格、单位、属性、多单位、套餐和成交价格查询
- 客户、供应商、地址、应收应付与客户/供应商对账
- 报价单、销售订单、销售单、销售退货
- 进货订单、进货单、进货退货
- 收款、付款、其他收支、转账、资金流水和账户管理
- 盘点、组装、拆分、调拨、库存查询、库存流水、成本明细和库存预警
- 销售、进货、库存、热销、员工、提成、利润和盘盈亏报表
- 销售/采购合同、合同模板、回传盖章件、履约和合同文件
- 发票台账、合同与发票关联
- 打印模板编辑、A4/等分模板和针式打印机纸张适配
- 多商户、门店、仓库、员工、角色权限和用户偏好
- 数据库备份、还原、商户恢复、发票/合同清理

## 运行环境

- Windows 10/11 x64，或 macOS Apple Silicon
- 完整包已包含运行所需的数据库服务，无需单独安装 MySQL
- 首次初始化需要可写目录权限
- 自动更新需要访问 GitHub 或 Gitee

## 数据安全

- 正式使用前应先通过“数据备份与还原”创建完整备份。
- 不要把 `data`、`web/uploads` 和合同文件上传到公开仓库。
- 不要把包含客户信息、数据库或密钥的配置提交到 Git。
- 本仓库只发布客户端程序，不包含用户数据。

## 版本规则

版本格式为：

```text
YYYY.MM.DD.HHMM
```

GitHub 和 Gitee 均保留最近两个版本的客户端发布文件，更早版本可以下线，
避免长期占用空间。

## 当前仍在完善

- 打印模板的高级可视化编辑（拖拽排版、表格列宽和列删除）仍在继续完善。
- 数据迁移目前提供独立批处理向导，后续会增加更完整的一键图形化迁移流程。
- Windows/macOS 暂以压缩包方式分发，尚未制作带数字签名的 MSI/DMG 安装器。
- 后端正在逐步统一雪花 ID 使用方式并拆分领域模块，不影响现有业务使用。
