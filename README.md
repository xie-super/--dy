# --dy

抖音短视频剧本、定稿关键帧、视频生成提示词与后期嵌屏素材统一交付仓库（供视频生成 Agent 直接读取执行）。

## 最新待生成项目

- **2026-12-14｜《2008 年冬天，大肥鱼的农村小学一天》**：`projects/2026-12-14-shandong-winter-day/`
  - **执行规格**：**两段生成（`32s` ＋ `32s` = `64s`，`16:9`，`720p`，`mode: reference`）**
  - 机读任务清单：`projects/2026-12-14-shandong-winter-day/MANIFEST.json`
  - 视频生成提示词（`@图片1`…`@图片5` 槽位绑定 + 前 2 秒钩子 + 防张嘴约束）：`projects/2026-12-14-shandong-winter-day/PROMPT.md`
  - 完整分镜与后期括号字幕表：`projects/2026-12-14-shandong-winter-day/SCRIPT.md`
  - 定稿关键帧（纯 ASCII 编号，按顺序上传）：`projects/2026-12-14-shandong-winter-day/frames/`
  - 后期专用真电视换屏素材（**严禁上传给视频生成模型**）：`projects/2026-12-14-shandong-winter-day/tv-plates/`

## 视频生成 Agent 读取规范

1. 先读当前项目目录下的 `MANIFEST.json`，直接按顶层 `segments` 数组依次执行（每段严格按 `images` 顺序上传，使站内槽位与 `PROMPT.md` 的 `@图片1`…`@图片5` 一一对应）。
2. 严禁上传 `tv-plates/` 目录内文件给视频生成模型——这些是后期显像管换屏专用片头素材。
3. 严禁擅自给视频生成模型加字幕或水印指令；生成完毕保留原始无剪辑 MP4 与平台任务回执，回传给导演端做跨段滚珠无缝精剪、真电视四角跟踪换屏与极简括号字幕。
