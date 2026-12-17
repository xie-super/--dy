# --dy

抖音短视频剧本、电影感锚点图、漫剧大段连贯提示词与后期嵌屏素材统一交付仓库（供视频生成 Agent 直接读取执行）。

## 鲸鲸的生活日记

- [《先别夸我呀》](projects/2026-12-17-jingjing-hopscotch/) · 48 秒跳房子，HappyWan 1080P 五段制作稿。[21 张剧情关键帧](projects/2026-12-17-jingjing-hopscotch/关键帧与生图提示词.md) · [视频提示词](projects/2026-12-17-jingjing-hopscotch/PROMPT.md) · [六跳落脚图](projects/2026-12-17-jingjing-hopscotch/C-六跳落脚顺序.png) · [机读清单](projects/2026-12-17-jingjing-hopscotch/MANIFEST.json)
- [《等吃完饭再切》](projects/2026-12-16-jingjing-watermelon/) · 45 秒夏日小院短片，七张定稿。[视频提示词](projects/2026-12-16-jingjing-watermelon/PROMPT.md) · [Seedance 三段](projects/2026-12-16-jingjing-watermelon/MANIFEST.json) · [HappyWan 整片](projects/2026-12-16-jingjing-watermelon/MANIFEST.happywan.json)
- [《鲸鲸发现了我的开关》](projects/2026-12-15-jingjing-shadow/) · 38 秒河堤夕阳短片，HappyWan 单段六镜制作稿。[视频提示词](projects/2026-12-15-jingjing-shadow/PROMPT.md) · [六张关键帧](projects/2026-12-15-jingjing-shadow/frames/) · [机读清单](projects/2026-12-15-jingjing-shadow/MANIFEST.json)
- [《两边都晒着呢》](projects/2026-12-15-jingjing-shade/) · 34 秒横屏制作稿，三段分别为 10、12、12 秒。[视频提示词](projects/2026-12-15-jingjing-shade/PROMPT.md) · [六张关键帧](projects/2026-12-15-jingjing-shade/frames/) · [机读清单](projects/2026-12-15-jingjing-shade/MANIFEST.json)
- [《今天大肥鱼请客》](projects/2026-12-15-jingjing-treats/) · 45 秒横屏短片素材，视频尚未生成。[三段视频提示词](projects/2026-12-15-jingjing-treats/PROMPT.md) · [五张参考图](projects/2026-12-15-jingjing-treats/frames/) · [机读清单](projects/2026-12-15-jingjing-treats/MANIFEST.json)

## 最新待生成项目

- **2026-12-14 v2（爆款主线重构版）｜《那年冬天，为了赶上 18:18 的大风车》**：`projects/2026-12-14-shandong-winter-day-v2/`
  - **执行规格**：**两段完整戏连贯漫剧生成（Part A `30s` ＋ Part B `28s` = 总长 `58s`，`16:9`，`720p`，`alibaba/happywan` 或 `happywan-prime`，`mode: reference`）**
  - **核心重构**：砍掉臃肿的平铺过场（长距离骑车与空旷饭厅全景），用「熬过冷冬、掉弹珠急捡狂奔赶 18:18 大风车」一条主线串起全片；全段采用 HappyWan 原生 `图1`–`图3` / `图1`–`图2` 语法与**一整段连贯电影叙述（零 `1. 2. 3. 4.` 编号）**；下段留足 **18 秒暗调堂屋大屁股电视沉浸近景**（含套透明塑料袋的老遥控器按台细节），后期嵌屏真版 4:3 **《大风车 2008版》9s → 换台 `咔哒` → 《奇思妙想喜羊羊》“蓝蓝天空晴朗，青青草地也芳香，慢慢长大的小羊，一天一天更坚强” 9s**！
  - 机读任务清单：`projects/2026-12-14-shandong-winter-day-v2/MANIFEST.json`
  - 两段完整大段提示词：`projects/2026-12-14-shandong-winter-day-v2/PROMPT.md`
  - 电影感锚点图：`projects/2026-12-14-shandong-winter-day-v2/frames/`
  - 后期专用 4:3 洁净真电视片头（**严禁上传给视频生成模型**）：`projects/2026-12-14-shandong-winter-day-v2/tv-plates/`

## 历史归档

- `projects/2026-12-14-shandong-winter-day/`（v1 初版与回执留档）

## 视频生成 Agent 读取规范

1. 先读最新项目目录下的 `MANIFEST.json`，严格按 `segments` 数组里每段的 `images` 顺序上传图片，使站内槽位与 `PROMPT.md` 正文中的 `图1`、`图2`、`图3` 一一对应。
2. 严禁上传 `tv-plates/` 目录内文件给视频生成模型——这些是后期显像管换屏专用片头素材。
3. 生成完毕保留原始无剪辑 MP4 与平台任务回执推回仓库，由导演端完成后期《大风车 2008版》＋《奇思妙想喜羊羊》真显像管四角跟踪换屏、极简「鲸鲸~」括号字幕与精剪成片。
