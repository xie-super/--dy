# --dy

抖音短视频剧本、电影感锚点图、漫剧大段连贯提示词与后期嵌屏素材统一交付仓库（供视频生成 Agent 直接读取执行）。

## 最新待生成项目

- **2026-12-14 v2（电影感漫剧重构版）｜《2008 年冬天，很小的一天》**：`projects/2026-12-14-shandong-winter-day-v2/`
  - **执行规格**：**单条 45 秒整片生成（`1×45s`，`16:9`，`720p`，`alibaba/happywan` 或 `happywan-prime`，`mode: reference`）**
  - **核心升级**：彻底抛弃 `1. 2. 3. 4.` 编号式 PPT 写法与监控全景图；改用 HappyWan 原生 `图1`–`图5` 语法 + **一整段连贯流转的电影漫剧叙述提示词** + 5 张高美感特写/微距/暗调光影锚点图，让模型自然调度推拉跟拍、景别呼吸与情绪收束。
  - 机读任务清单：`projects/2026-12-14-shandong-winter-day-v2/MANIFEST.json`
  - 完整大段提示词：`projects/2026-12-14-shandong-winter-day-v2/PROMPT.md`
  - 电影感锚点图（按顺序传入对应 `图1`–`图5`）：`projects/2026-12-14-shandong-winter-day-v2/frames/`
  - 后期专用真电视换屏素材（**严禁上传给视频生成模型**）：`projects/2026-12-14-shandong-winter-day-v2/tv-plates/`

## 历史归档

- `projects/2026-12-14-shandong-winter-day/`（v1 两段 32s 初版与回执留档）

## 视频生成 Agent 读取规范

1. 先读最新项目目录下的 `MANIFEST.json`，严格按 `segments[0].images` 顺序上传 5 张图，对应正文中的 `图1`、`图2`、`图3`、`图4`、`图5`。
2. 严禁上传 `tv-plates/` 目录内文件给视频生成模型——这些是后期显像管换屏专用片头素材。
3. 生成完毕保留原始无剪辑 MP4 与平台任务回执推回仓库，由导演端完成真显像管换屏（《大风车 2008版》切《喜羊羊》）、极简「鲸鲸~」括号字幕与统一配乐精剪。
