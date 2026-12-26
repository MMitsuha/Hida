<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/hero-light.svg">
  <img alt="Hida — Hida 官方发布通道与版本归档下载入口" src="docs/assets/hero-dark.svg" width="100%">
</picture>

<br>

[![Latest Release](https://img.shields.io/github/v/release/MMitsuha/Hida?style=flat-square&color=F59E0B)](https://github.com/MMitsuha/Hida/releases)
[![Downloads](https://img.shields.io/github/downloads/MMitsuha/Hida/total?style=flat-square&color=6366F1)](https://github.com/MMitsuha/Hida/releases)
[![License](https://img.shields.io/badge/License-MIT-10B981?style=flat-square)](LICENSE)

<p>
  <strong>Hida 官方下载网址与版本发布仓库</strong><br>
  通过 GitHub Releases 统一分发与归档 Hida 各历史发布版本。
</p>

<p>
  <a href="https://github.com/MMitsuha/Hida/releases/latest">下载最新版本</a> ·
  <a href="#版本归档">版本归档</a> ·
  <a href="#获取方式">获取方式</a> ·
  <a href="#仓库结构">仓库结构</a> ·
  <a href="#许可证">许可证</a>
</p>

</div>

---

> [!NOTE]
> 本仓库为 **Hida 官方发布分发仓库**，仅用于托管发布说明、许可证与 [GitHub Releases](https://github.com/MMitsuha/Hida/releases) 发行附件，不包含源码文件。

## 版本归档

| 版本标签 | 发布名称 | 发布日期 | 状态 | 下载链接 |
| :--- | :--- | :--- | :---: | :--- |
| `V1.0.0.2` | **V1.0.0.2 反Hook** | 2021-01-10 | 最新版本 | [前往下载](https://github.com/MMitsuha/Hida/releases/tag/V1.0.0.2) |
| `V1.0.0.0` | **V1.0.0.0** | 2020-12-06 | 历史归档 | [前往下载](https://github.com/MMitsuha/Hida/releases/tag/V1.0.0.0) |

## 获取方式

```mermaid
flowchart LR
    Portal["MMitsuha/Hida 发布门户"] --> Releases["GitHub Releases 页面"]
    Releases --> Latest["最新版本: V1.0.0.2 反Hook"]
    Releases --> Archive["历史归档: V1.0.0.0"]
    Latest --> Assets["下载对应 Release 附件"]
    Archive --> Assets
```

1. 访问 [Hida Releases](https://github.com/MMitsuha/Hida/releases) 查看全部已发布版本及更新附注。
2. 展开目标版本下方的 **Assets** 区域下载对应发行包（推荐使用最新发布的 [`V1.0.0.2 反Hook`](https://github.com/MMitsuha/Hida/releases/tag/V1.0.0.2)）。

## 仓库结构

```text
Hida/
├── README.md        # 官方下载门户与版本索引
├── LICENSE          # MIT 许可证
└── docs/
    └── assets/      # 自适应深浅主题横幅资源
```

## 许可证

本仓库内容基于 [MIT License](LICENSE) 许可发布（Copyright (c) 2020 宮水_五葉）。
