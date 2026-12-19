# 🌐 GeoSpatial-Toolkit-Hub

**🌐 Language**: **简体中文** | [**English (`README_EN.md`)**](./README_EN.md)

面向空间计量经济学、遥感批处理与生态专题工作流的**多仓库联合可视化导航门户**（GitHub Pages）：
- **在线访问地址**（开启 GitHub Pages 后生效）：`https://huo-yihan.github.io/GeoSpatial-Toolkit-Hub/`
- **统一索引规模**：串联 3 大代码库共 **56 个标准化 Python / GEE 脚本 + 1 份方法论白皮书**：
  1. 🟢 **公开核心库** [`Huo-yihan/ArcPy-GeoSpatial-Core`](https://github.com/Huo-yihan/ArcPy-GeoSpatial-Core)（26 个日常高频空间统计、气象遥感与距离缓冲算子）
  2. 🟢 **公开扩展库** [`Huo-yihan/GeoSpatial-LUCC-Cloud-Viz`](https://github.com/Huo-yihan/GeoSpatial-LUCC-Cloud-Viz)（11 个分块转移矩阵、600 DPI 热力图/桑基图/位序规模图与 GEE 自动导出工具，10/11 免安装 ArcGIS）
  3. 🔒 **私密专题库** `Huo-yihan/Eco-Econ-Thematic-Pipelines`（19 个在研/审稿期论文专题管线脚本，门户展示架构流程图并提供受邀协作者与审稿人申请通道）

## 以后如何新增脚本或把某个私密库改为公开？

无需前端开发框架或编译步骤！直接用记事本或 VS Code 打开 `index.html`：
1. **将私密库切换为公开**：在 `REPOS_CONFIG` 中找到 `thematic`，把 `visibility: "private"` 改为 `visibility: "public"` 保存上传，全站 19 个脚本按钮会自动变成直接跳转 GitHub 源码！
2. **新增单个 `.py` 脚本**：点击网页右上角的 **“新增脚本向导 (Add Script Wizard)”** 填入脚本名与简介，点击复制生成的 JSON 条目，粘贴到 `index.html` 里的 `HUB_SCRIPTS = [` 数组内保存即可。
