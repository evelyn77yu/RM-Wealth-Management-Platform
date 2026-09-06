# JB Compass Platform

[在线预览 GitHub Pages](https://evelyn77yu.github.io/RM-Wealth-Management-Platform/)

## 当前功能

- 首页默认仅显示优先级 Top 3 客户。Top 3 客户卡片补充三项关键指标与比例条，先看数据，再看原因与下一步。
- 顶部筛选可切换 `All 20 · compact`，全部客户以紧凑四列卡片展示。
- 左侧可切换至 Event Radar 页面，其中包含：
  - 全球事件地图占位与事件节点切换
  - 当前事件事实、严重度、影响窗口、传导路径
  - Impact Path 影响路径
  - 关联客户预警卡片
  - 与当前事件关联的 RM Notes 摘要
- 完整客户简报：将客户主卡、核心 KPI 与快照趋势图放至页面首屏中心；原有原因、核实问题、下一步和备注为补充说明。

## 当前明确的占位

- 地图底图使用公版世界地图；事件节点、新闻摘要和关联规则仍是演示数据。
- 客户头像没有抓取真实人物照片，沿用原始文字/身份信息。
- Event Radar 的新闻来源仍以 `event_log.csv` 和当前演示文案为准，未接入实时新闻 API。
