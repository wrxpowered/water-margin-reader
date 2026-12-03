# 水浒读图 · Water Margin Reader

第三回互动阅读样例。

以正文阅读为核心的互动阅读样例，当前内容为第三回场景 07—10：赠银相助、客店救人、守店拖延、肉铺索肉。地图、人物关系和时间轴按需从侧边栏打开，不再与正文并列占据阅读空间。

## 在线阅读

[打开水浒读图](https://wrxpowered.github.io/water-margin-reader/)

项目源码与版本历史维护在 [wrxpowered/water-margin-reader](https://github.com/wrxpowered/water-margin-reader)。初版由 `v0.1.0` 标签固定，原始样例提交 `f0e1050` 保留在历史中。

## 运行

纯 HTML、CSS、JavaScript，无构建过程、无业务服务端、无外部依赖。

```sh
python -m http.server 8000 --directory dist
```

访问 `http://localhost:8000`。也可将 `dist/` 内容部署到 GitHub Pages 或其他静态托管服务。

## 已实现

- 原文场景目录、前后切换、字号调整、场景位置记忆。
- 阅读页面全宽呈现；地图、人物关系、时间轴通过阅读工具栏按需打开侧边抽屉。
- 辅助侧栏可切换地图、人物、时间轴；遮罩、关闭按钮和 Escape 均可关闭，辅助探索不改变正文阅读进度。
- 地图缩放与拖动；当前位置和示意行踪分开。
- 当前场景、截至此处、样例全览三种信息范围。
- 部分关键结果在原文锚点进入阅读区后揭示；例如父女离店出城。
- 单段原文划线、划线笔记、场景笔记，以及 JSON 导出。
- 本地保存阅读场景、字号、笔记和划线。无账户或自动跨设备同步。
- 探索页按直接参与场景的人物筛选，明确区分在场与被提及的人物。

## 文件

- `dist/index.html`：界面结构。
- `dist/style.css`：响应式样式。
- `dist/data.js`：人物、地点、四个场景及正文。
- `dist/app.js`：状态管理、SVG 视图、联动和本地笔记。
- `docs/prototype.md`：样例设计与后续工作。
- `.github/workflows/pages.yml`：GitHub Pages 发布流程。
- `CHANGELOG.md`：版本记录。

## 发布与维护

首次启用时，在仓库 Settings → Pages → Build and deployment 中，将 Source 设置为 GitHub Actions。

GitHub Pages 使用 GitHub Actions 发布 `dist/`。推送到 `main` 后，流程先检查 JavaScript 语法和静态入口文件，再自动部署；也可从 Actions 页面手动运行。

后续界面修改更新 `dist/index.html`、`dist/style.css` 和 `dist/app.js`；新增场景主要更新 `dist/data.js`。重要版本应更新 `CHANGELOG.md` 并增加版本标签。

本地浏览记录和笔记仅保存在浏览器内，不提交到仓库。更换站点地址后，浏览器不会自动迁移旧地址下的笔记；已有笔记可先在旧站点导出保存。

## 文本与地图

原文依据维基文库百回本第三回，固定参考版本：
https://zh.wikisource.org/w/index.php?title=水滸傳_(100回本)/第003回&oldid=2501413

原著为公共领域作品。转载的数字文本请保留来源及适用的维基文库内容许可声明：CC BY-SA 4.0（https://creativecommons.org/licenses/by-sa/4.0/）；不将代码许可视为数字文本的再许可。

地图为自绘叙事示意，表达地点和场景关联，不是历史地理复原。位置、距离、方位和道路不应用于地理判断。

## 当前边界

本样例不包含全回、全书数据，也没有完成真实地理地图和完整电子书分页引擎。阅读方式为场景内滚动、场景间切换。划线限定单段，暂未实现跨段划线、导入和跨设备同步。人物图与示意地图使用原生 SVG，尚未确定正式项目的地图和关系图库。

GitHub Pages 为持续维护与查看的主入口；早期 Sites 私有预览可保留作对照。
