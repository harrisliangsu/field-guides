# field-guides

实用的技术配置、排障与工具使用指南合集。每一篇教程都尽量基于真实复现与可验证证据整理，并附带检查命令与回滚步骤。

## 教程目录

| 主题 | 文档 | 说明 |
| --- | --- | --- |
| Gemini | [中国大陆使用 Gemini 完整指南（含 macOS App 两大问题根因与修复）](./docs/gemini/README.md) | 账号/地区/语言/分流设置、免 TUN 修复 `Gemini can’t respond`、恢复桌面端缺失的 `Agent` / `Task` 菜单 |

## 目录约定（后续新增教程）

新增主题时在 `docs/` 下建独立目录即可：

```text
field-guides/
├── README.md
├── LICENSE
├── .gitignore
└── docs/
    ├── gemini/
    │   └── README.md
    └── <topic>/
        └── README.md
```

撰写约定：

- 给出明确的前提条件、适用版本与验证环境。
- 区分**已实证事实**、**社区经验**与**未验证假设**。
- 所有写操作附带备份、验证与回滚命令。
- 提交前完成脱敏，不包含个人账号、邮箱、Token、Cookie、公网 IP、代理订阅或公司内网信息。

## 免责声明

本仓库内容仅用于个人学习、正当工具配置与网络排障参考。请遵守相关平台的服务条款与当地法律法规。

## License

[MIT](./LICENSE)
