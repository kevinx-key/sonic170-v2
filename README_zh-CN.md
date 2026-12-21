<p align="center"><img src="logo.png" width="120" alt="kindlestar logo"></p>

# 🎹 CARRERA — 键盘灯光编辑工具

> 🔧 本仓库为 **kindlestar** 为客制化键盘 **CARRERA**（75% 配列，热插拔 + 焊接双版）定制的配套网页工具。
> 📌 本工具由 sonic170 v2 网页（v47.79）深度适配而来：CARRERA 灯区 = LED0 Caps + LED1 上电指示 + 左右灯条 58 灯（LED2-59）。

<p align="center"><img src="preview-cn.png" width="640" alt="CARRERA 灯光编辑工具 — 中文界面（预览图为 sonic170，待替换）"></p>

**🌐 English: [English](README.md)**

## 📄 文件说明

| 文件 | 说明 |
|---|---|
| `carrera-rgb-control.html` | **CARRERA 网页编辑器**（单文件、零依赖、WebHID、可离线使用，当前 **v1.39**） |
| `sonic170v2-rgb-control.html.bak` | 改造前的 sonic170 原版（对照/回滚用） |
| `CARRERA_HS_v1.8.4.bin` / `CARRERA_SD_v1.8.4.bin` | 热插拔 / 焊接版固件 |
| `CARRERA_HS_via.json` / `CARRERA_SD_via.json` | 热插拔 / 焊接版 VIA 定义；`SONIC170_*` / `sonic170_*` 为 sonic170 遗留资产 |

## ✨ 功能特性（v1.39）

- 🔅 **强对比测试（v1.39 / 固件 1.8.4）** — 光点保持 **100**，其余点亮块/底色/LED1 从 **40 降到 10**（10 倍对比）；用于确认光点与背景是否足够区分。

- 🔅 **提高光点对比（v1.38 / 固件 1.8.3）** — 光点保持 **100**，其余点亮块/底色/LED1 从 **70 降到 40**；100/40 = 2.5 倍，光点明显更亮、整体更暗。

- 🔅 **开机光点 150→100（v1.37 / 固件 1.8.2）** — HS/SD 统一 v2 开机剧本；移动光点 **100**，其余点亮块/底色/LED1 仍为 **70**。

- 🔅 **开机光点 200→150（v1.36 / 固件 1.8.1）** — HS/SD 统一 v2 开机剧本；移动光点改为 **150**，其余点亮块/底色/LED1 仍为 **70**。

- 💡 **HS/SD 开机灯效统一 + 亮度调整（v1.35 / 固件 1.8.0）** — 两版统一使用 v2 开机剧本（SD 原 v1 剧本已备份为 `boot_animation_v1.c`）；移动光点 **200**，其余点亮块/底色/LED1 统一 **70**。

- 🔢 **HS/SD 固件版本号统一（v1.34）** — 两版固件统一为 **1.7.0**（SD 不再单独用 1.6.0），网页内嵌固件、下载按钮、`latest.json` 与文档同步，避免把 SD 误认为旧版本。

- ✂️ **后部灯带灯效精简（v1.33 / 固件 HS 1.7.0、SD 1.7.0）** — 58 灯单行横条删除在单行上无可见效果的 mode：**2-14、23-27**；保留 **0/1、15-22、28/29、31**。网页 Pad 模式下拉、VIA Back Light 效果下拉、固件 allowlist 与 `PAD_MODE_NEXT` 快捷键同步；旧配置里的已删除模式自动回落单色。电源灯（单颗）不受影响。

- 🎞️ **固定 20 帧动画（v1.32）** — 动画帧数固定为 20 帧（单一缓冲）；5/10/30/60 只表示播放速度，不再分 5/10/30/60 帧档，也不再需要 “Copy to Bank”。导入/载入不足 20 帧自动补空白帧，超过 20 帧截断并提示；旧设置的 `banks` 格式仍可兼容读取。

- ⏱️ **FPS 档位修复（v1.31）** — 修复 30/60fps 档总被压成 10 帧的问题：`animSwitchBank` 按档位固定帧数建库（5/10→5/10 帧，30/60→20 帧硬件上限），目标为空时把当前帧重采样带过去；FPS 下拉、复制按钮、连接回读三处统一。30/60 是播放速率，不是 30/60 帧。

- 💡 **帧动画并入 Effect（v1.30 / 固件 HS 1.7.0、SD 1.7.0）** — VIA 删除 pattern 下拉；Back Light 的 Effect 下拉新增 **31 Frame Animation**；选中 31 时固件自动切动画槽，隐藏灯效速度/颜色，仅保留 **Animation Brightness**（ID 39，0-200）；选回 0-29 自动回 pattern 1；`PAD_MODE_NEXT` 循环 0..29→31→0；真正“一个效果列表”，不再需要 pattern 选择。

- 🎨 **每图案独立配置** — 8 图案槽（3 出厂 + 5 自定义，58 灯位图）各自保存灯效/颜色/亮度/速度
- 🖌️ **后部灯带图案编辑器** — 58 灯按固件**物理顺序单行左→右**显示（左板 x=0..28 + 右板 x=29..57），压缩灯距使整条在一屏内放得下；支持 橡皮/填充/反色/清空/Mirror H（整行镜像）/Rotate 180°（整链镜像）/左右平移（按物理位置跨板连续移动）/方向开关
- 🎯 **与实机一致的实时预览（v1.22 公式 + v1.25 数据原色）** — 逐模式复刻 QMK 0.33 效果公式与时间基准（`scale16by8` 时间轴、`FASTLED_SCALE8_FIXED`、方向 180° 坐标旋转、21/22/26/27/28 固件自绘节拍）；v1.25 预览改为**数据原色 1:1 显示**（拾色器 #ff0000 就显示 #ff0000；亮度滑块只作灯效相对亮度基准，不再把 255,0,0 压成 138,0,0）；移除 v1.22 的独立实机灯条（编辑区本身即物理单行）；**后部灯珠渲染参数对齐电源灯**（同 26%/74% 切角、去掉吃掉 30% 发光面积的透明边框、泛光按灯珠尺寸等比缩放，并统一由逐帧 `previewRgba` 写色）
- 🧩 **VIA Back Light 页修复（v1.29）** — `Rear Bar` 改名 `Back Light`；取消 `showIf` 隐藏逻辑，Back Light 的 ENABLE/方向/图案/亮度/灯效/速度/颜色始终可见可调（Power LED 同样全部可见），实现真正的“合并”而不是把控制项藏掉。
- 🧩 **VIA 灯光页合并（v1.28）** — VIA 只保留一个 `Lighting` 页，下分 `Rear Bar` / `Power LED` 两组；删除 `GIF Animation` 提示子页和 `Pattern Guide` 提示（pattern 下拉本身已标明 GIF/常规）；Power LED 亮度上限 255→200，移除无效的 FLICKER 选项。
- 🧩 **VIA 定义重建（v1.27）** — 以 9/10 前的紧凑定义为准：恢复 `layouts.labels` 与 Split Backspace / 7U / ISO 兼容配列页（修复底排 0.5u 短/错位）；删除 5 个 `CUSTOM_PATTERN_*` 菜单（不再出现 5 个自定义 pattern 页）；`Lighting` 页改为后部灯带自定义控制（亮度/灯效/速度/颜色，ID 0/22-25）；`RGB_CONTROL` 的 pattern 下拉只保留 **GIF 动画(3)** 与 **常规灯效(1)** 两项；HS/SD、仓库根目录与网页内嵌三处同步。
- 🧩 **VIA keycodes 修复（v1.26）** — VIA JSON 的 `keycodes` 由兼容回退 `qmk_lighting` 改为显式 `qmk_rgb_matrix_keycodes`（CARRERA 固件是 RGB Matrix）；消除 VIA 在 protocol 13 的 “lighting subsystem cannot be determined / UG_* 与 RM_* 同时暴露” 警告。网页内嵌 HS/SD 两份 VIA JSON、仓库根目录 JSON、固件目录 JSON 已同步。
- 🎞️ **帧动画**（58 灯条，单动画槽 = 图案 3，20 帧上限×174B）— 画笔/橡皮/油漆桶/取色/选择/洋葱皮/镜像/平移/预览、5/10/30/60 fps 档位（30/60 档帧数自动封顶 20）、PNG/GIF 导入、PNG/雪碧图/GIF 导出、库与文件、上传到键盘/从键盘读回/清除动画
- 💡 **电源灯(LED1) / CapsLock 灯(LED0) / 后部灯带(LED2-59) 独立控制**（亮度上限 200，与固件一致）
- 🔥 **网页内置 DFU 烧录**（已适配 CARRERA STM32F072：128KB = 64 页 × 2KB 逐页擦除）
- 🌐 中英双语界面 + 配置导入导出 + 固件下载（内嵌 CARRERA_HS v1.8.4 / CARRERA_SD v1.8.4）
- ⏫ **检查更新**（仓库可配置——首次点击会询问 owner/repo，发布时可在代码内设默认值）

### 与 sonic170 版的差异

| 项 | 处理 |
|---|---|
| 打字反馈灯效 | **产品无此功能** — UI/模式项已移除（sonic 的模式 30 Flicker/31 Caps 项已去） |
| 灯数/布局 | 13×13(169) → **后部灯带 58 灯，物理单行左→右（x=0..57）** |
| 方向/变换 | 按 58 链语义重定义：Direction=整链反转、MirrorH=整行镜像、Rotate=180° 整链镜像、左右平移=按物理位置跨板连续移动；**90° 旋转与上/下移在单链灯带物理上不存在 → 按钮保留可见但禁用并带说明**（避免假操作） |
| 动画 | 帧 = 58 灯 RGB（174B）、槽 = 图案 3 单槽、帧数上限 20（30/60fps 档自动封顶 20，档位值仍作为播放速率上传） |
| DFU | 擦除逻辑已切 F072（64 页 × 2KB） |
| 检查更新 | repo 首次点击询问配置（localStorage `carrera_gh_repo`）；资产名规则按 CARRERA_hs/CARRERA_sd |
| 固件下载 | 内嵌 CARRERA_HS v1.8.4 / CARRERA_SD v1.8.4（热插拔 + 焊接双板均可下载） |
| VIA JSON 下载 | 内嵌 CARRERA_HS_via.json（0x4351:0x0080） / CARRERA_SD_via.json（0x4351:0x0081） |

> ⚠️ **固件配套版本 = v1.8.4**（EEPROM 双域 + 分区渲染）：网页图案/灯效/动画/总开关全部经 value_id 1-47 写入固件 rgb_control 分区渲染系统（Caps/电源灯/后部灯带），上电 2s 开机灯效后进入分区渲染；**EEPROM 已实现板内记录（custom 驱动 carrera_eeprom.c）——网页设置关机重启保持**（总开关 OFF 按 B 计划不持久：宁开不灭）。升级自旧版 CC01 固件时页头 magic 不变，旧设置可沿用。

## 🚀 快速开始

1. 📂 用 **Chrome 或 Edge** 打开 `carrera-rgb-control.html`（双击即可，完全离线）。
2. 🔌 点击**连接**，选择键盘（0x4351:0x0080）。
3. 🎚️ 编辑灯效/图案 — 连接后改动实时生效（未连接也可本地预览）。
4. ⚡ 烧录固件：拔下 USB 按住 **Esc**（bootmagic）进 DFU，用 dfu-util：
   `dfu-util -d 0483:df11 -a 0 -s 0x08000000:leave -D CARRERA_HS_v1.8.4.bin`

> ⚠️ **重要**：本页内嵌固件为 **CARRERA_HS v1.8.4**（EEPROM 双域 + 分区渲染）。烧录：按住 Esc 插入进 DFU，用页面「烧录固件 (DFU)」或 dfu-util 写入。

## 📜 开源协议

[MIT No-Claude](LICENSE) © 2026 kindlestar (kevinxu)
