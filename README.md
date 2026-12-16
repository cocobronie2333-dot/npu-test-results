# NPU 测试结果

[打开报告目录](https://cocobronie2333-dot.github.io/npu-test-results/)

GitHub Pages 从 `main` 分支的 `docs/` 发布。首页按区域、资源类型和硬件平台归类，机器名称使用公开别名。

## 新增报告

1. 检查 HTML 源码和内嵌数据，移除登录凭据、网络地址、内部设备名称及本地路径。仓库和网站均公开可读。
2. 将可独立打开的 HTML 放入 `docs/reports/`，文件名包含机器别名和快照日期。保留旧报告以便对照。
3. 在 `docs/catalog.js` 中新增一项，填写分类、机器名称、型号、配置、北京时间和报告相对路径。同一分类内的报告按时间倒序排列。
4. 本地打开 `docs/index.html` 检查搜索、报告链接和返回目录，再提交到 `main`。
