# ZTools Hello Plugin

一个简单的 ZTools Hello World 示例插件，适合作为插件开发的起点参考。

## 简介

本插件演示了 ZTools 插件的基础结构，包含：

- `plugin.json` — 插件配置文件
- `index.html` — 插件 UI 入口页面
- 支持亮色 / 暗色主题自适应

## 使用方式

在 ZTools 搜索框中输入 `Hello zTools`，即可触发并展示该插件界面。

## 项目结构

```
ztools-hello/
├── plugin.json   # 插件配置（名称、版本、功能指令等）
├── index.html    # 插件 UI 主页面
├── logo.png      # 插件图标
└── README.md
```

## 插件信息

| 字段 | 值 |
|------|-----|
| 名称 | ztools-hello |
| 版本 | 26.314.0 |
| 作者 | Yunser |
| 主页 | https://app.yunser.com/ |

## 开发

如需在此基础上进行二次开发，参考以下资源：

- [ZTools 插件开发文档](https://app.yunser.com/)
- 修改 `plugin.json` 中的 `features` 字段来添加新指令
- 在 `index.html` 中构建你的插件 UI

## License

MIT
