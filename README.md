# 中移铁通 · 人员通讯录

海南 / 云南 / 山东三省分公司人员通讯方式汇总。仓库提供网页查阅与多种结构化数据格式，便于直接搜索、下载或接入自有系统。

## 怎么查

**在线查看**：<https://rentry.org/tietong>

**网页查阅（推荐）**：仓库根目录的 `index.html` 即完整通讯录，支持按姓名、手机号、部门、职务、邮箱实时搜索，可按省份 / 分公司筛选，手机号一键复制。

启用方式：仓库 `Settings → Pages → Build and deployment → Source` 选择 `Deploy from a branch`，分支选 `main`、目录选 `/ (root)`，保存后访问

```
https://publicagentshare.github.io/cmcc_contacts/
```

本地预览需通过 HTTP 打开（页面要读取 `data/` 下的 JSON）：

```bash
python -m http.server 8000
# 浏览器访问 http://localhost:8000
```

**直接下载**：`data/` 目录下三种格式任选。

| 文件 | 格式 | 适用场景 |
| :-- | :-- | :-- |
| `data/contacts.xlsx` | Excel | 带筛选、冻结首行，日常办公首选 |
| `data/contacts.csv` | CSV（UTF-8 BOM） | Excel / WPS / 数据库 / 脚本导入 |
| `data/contacts.json` | JSON 对象数组 | 程序读取，字段名见下表 |
| `data/contacts.min.json` | JSON（字段表 + 二维数组） | 网页端加载，体积更小 |
| `data/summary.json` | JSON | 省 → 分公司 → 人数的层级索引 |

## 数据字段

| 中文列名 | JSON 字段 | 说明 |
| :-- | :-- | :-- |
| 省份 | `province` | 海南 / 云南 / 山东 |
| 分公司 | `branch` | 地市分公司；省公司本部统一为「省公司本部」 |
| 单位 | `unit` | 部门路径第三段，如「临翔区支撑服务中心」 |
| 部门 | `dept` | 原始部门名 |
| 姓名 | `name` | |
| 职务 | `title` | |
| 岗位 | `duty` | 岗位职责描述 |
| 手机号 | `phone` | |
| 备用电话 | `alt` | 与手机号相同时已置空 |
| 邮箱 | `email` | |
| 性别 | `gender` | |

数据不含身份证号、社保号、银行卡号、工资、用户 ID 等任何敏感字段，仅保留工作联系所必需的信息。

## 目录结构

```
cmcc_contacts/
├── index.html              可搜索的查阅页（GitHub Pages 入口）
├── README.md
├── robots.txt
└── data/
    ├── contacts.xlsx
    ├── contacts.csv
    ├── contacts.json
    ├── contacts.min.json
    └── summary.json
```

## 使用须知

- 本仓库内容为内部人员通讯信息，**请勿对外转发、转载或用于营销推广**。
- 页面已设置 `<meta name="robots" content="noindex">`，并在 `robots.txt` 中禁止搜索引擎抓取；如需被检索可自行移除这两处设置。
- 公开发布意味着数据可被任何人下载，请遵守《个人信息保护法》及公司信息安全管理规定，按需控制仓库可见性（建议内部使用时设为 Private）。
- 如发现信息有误或需删除，请提交 Issue 说明。
