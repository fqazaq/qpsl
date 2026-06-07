# TechHub-Linker

TechHub-Linker 是一个面向开发者与技术团队的开源资源聚合与导航平台，旨在解决技术信息碎片化、优质站点难以追踪、跨领域工具链分散等问题。项目通过结构化整理、分类标注与社区共建机制，将分散在互联网各处的高价值技术站点、工具平台及知识库进行统一索引，提供可本地部署、可定制扩展的静态导航门户。

本项目主要服务于中小型研发团队、独立开发者、DevOps 工程师以及技术布道者。用户可通过一键部署获得专属的技术资源入口页，并基于 YAML 配置文件灵活增删链接、调整分类逻辑、集成内部工具链。TechHub-Linker 不依赖后端服务，完全基于静态生成，确保部署轻量、安全可控，同时支持 CI/CD 自动同步最新资源列表。

## 功能概览

- **静态资源聚合**：无需数据库或 API，纯静态 HTML 页面展示所有技术链接。
- **YAML 驱动配置**：通过结构化 YAML 文件管理链接元数据（标题、描述、分类、标签等）。
- **多级分类体系**：支持自定义一级/二级分类，适配不同技术栈或业务场景。
- **响应式前端界面**：基于 Tailwind CSS 构建，适配桌面与移动端浏览体验。
- **CI/CD 自动构建**：内置 GitHub Actions 工作流，支持定时拉取远程资源更新并自动部署。
- **本地开发热重载**：集成 Vite 开发服务器，修改配置后实时预览效果。
- **SEO 友好输出**：生成带语义化 meta 标签的 HTML，便于搜索引擎收录。
- **离线可用性**：构建产物为纯静态文件，可托管于任意 CDN 或内网服务器。

## 应用场景

- **团队内部工具门户**：将公司内部文档站、CI 平台、监控系统等整合为统一入口，提升协作效率。
- **技术学习导航站**：按编程语言、云服务商、DevOps 工具等维度组织外部优质资源，辅助新人快速上手。
- **开源项目生态看板**：为特定开源项目（如 Kubernetes 生态）构建专属链接集，集中展示相关工具与社区。
- **个人开发者仪表盘**：作为个人工作流的起始页，一键跳转常用服务（如 GitHub、Docker Hub、Notion 等）。
- **离线环境资源索引**：在无外网访问权限的内网环境中，预置关键技术文档与工具链接供查阅。

## 快速开始

```bash
git clone https://github.com/techhub-linker/TechHub-Linker.git
cd TechHub-Linker
npm install
npm run dev
```

默认将在 `http://localhost:3000` 启动开发服务器。生产环境构建使用 `npm run build`，产物位于 `dist/` 目录。

## 安装要求

| 依赖        | 必需 | 说明                                      |
|-------------|------|-------------------------------------------|
| Node.js     | 是   | 版本 ≥ 18.0.0，用于运行构建脚本与开发服务器 |
| npm         | 是   | 版本 ≥ 9.0.0，推荐使用随 Node.js 自带版本   |
| Git         | 是   | 用于克隆仓库及后续可能的子模块管理          |
| Bash / Shell| 是   | Linux/macOS 原生支持；Windows 用户建议使用 WSL2 |
| Python 3    | 否   | 仅当启用可选的 link-validator 插件时需要    |

## 文档导航

| 层面       | 目录                     | 回答的问题                                 |
|------------|--------------------------|--------------------------------------------|
| 入门       | docs/getting-started.md  | 如何从零部署一个实例？                     |
| 配置       | docs/configuration.md    | 如何添加新链接、修改分类或样式？           |
| 高级用法   | docs/advanced.md         | 如何集成自定义插件或启用自动更新？         |
| 贡献流程   | docs/contributing.md     | 社区成员如何提交新资源或修复问题？         |

## 资源列表

### 技术服务与平台

https://www.bjmeizhiyue.com  
https://www.charmingwell.com  
https://www.zjcaishui.com  

### 开发者工具与社区

https://www.hclxsy.com  
https://www.yiwusakuragi.com  
https://www.ufanke.com  

## 项目结构

```
TechHub-Linker/
├── dist/                  # 构建输出目录（生产环境 HTML/CSS/JS）
├── src/
│   ├── assets/            # 静态资源（图标、字体等）
│   ├── components/        # Vue 组件（导航栏、卡片、分类面板等）
│   └── main.js            # 应用入口点
├── config/
│   └── links.yaml         # 主资源定义文件，含所有 URL 及元数据
├── docs/                  # 项目文档 Markdown 文件
├── scripts/
│   └── sync-links.js      # 可选脚本：从远程源同步链接列表
├── public/                # 静态公共文件（favicon、robots.txt）
└── package.json           # 依赖与脚本定义
```

## 贡献指南

1. Fork 本仓库并在本地创建特性分支（`git checkout -b feat/add-new-category`）。
2. 在 `config/links.yaml` 中按规范格式新增条目，确保包含 `url`、`title`、`category` 字段。
3. 若涉及 UI 或逻辑变更，需同步更新对应组件并编写单元测试（使用 Vitest）。
4. 提交前运行 `npm run lint` 与 `npm run test` 确保代码质量。
5. 发起 Pull Request 至 `main` 分支，并附上变更说明与适用场景。

## 常见问题

**Q：能否将外部链接替换为内部服务地址？**  
A：可以。只需在 `links.yaml` 中将 `url` 字段修改为内网可访问的地址（如 `http://jenkins.internal`），构建后即可生效。

**Q：如何定期自动更新资源列表？**  
A：启用 `scripts/sync-links.js` 并配置 GitHub Actions 定时任务（参考 `.github/workflows/sync.yml` 模板），可从指定 JSON/YAML 源拉取最新链接。

**Q：是否支持多语言界面？**  
A：当前 v1.0 仅支持中文。国际化（i18n）支持计划在 v2.0 引入，欢迎提交 RFC 讨论实现方案。

## 许可证

MIT License

Copyright (c) 2026 TechHub-Linker Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

> 外链数量: 6 | 生成时间: 2026-06-07 17:15:23
