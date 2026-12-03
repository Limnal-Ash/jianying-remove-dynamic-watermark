# 视频动态水印去除 / Dynamic Watermark Removal

一个给 AI Agent 用的技能（Skill）：去除视频里会移动、会漂移的水印、台标、Logo。
两条路线——**剪映遮挡式**（5 分钟，留一块模糊斑）和 **OpenCV 真实减除**（看不出补丁，需要跑脚本）。

> 面向 WorkBuddy / Claude Code 等支持 `SKILL.md` 的 Agent 环境。也可以完全不装技能，直接拿 `scripts/` 里的脚本当普通 Python 工具用。

---

## 两条路线怎么选

| | **A · 剪映遮挡式** | **B · OpenCV 真实减除** |
|---|---|---|
| 做法 | 画中画 + 满强度模糊 + 矩形蒙版 + 关键帧跟随 | 字形模板 + 逐帧定位 + 模板减除 / inpaint |
| 耗时 | 手动 5–15 分钟 | 写脚本 + 逐段调参，半天起 |
| 效果 | 留一块**模糊斑**，位置始终可见 | **看不出补丁**，可逐帧验收 |
| 适合 | 水印压在纯色/纹理区、能接受糊块 | 半透明水印、压在人脸/天空渐变/标题上、批量 |
| 门槛 | 会用剪映即可 | 需要 Python + OpenCV |

判断标准只有一句：**观者能不能接受那块是模糊的。** 能 → A；不能 → B。

---

## 安装

技能就是"一个带 `SKILL.md` 的文件夹"，复制过去即可。

**WorkBuddy**

```bash
git clone https://github.com/<you>/jianying-remove-dynamic-watermark.git \
  ~/.workbuddy/skills/jianying-remove-dynamic-watermark
```

**Claude Code**

```bash
git clone https://github.com/<you>/jianying-remove-dynamic-watermark.git \
  ~/.claude/skills/jianying-remove-dynamic-watermark
```

文件夹名必须与 `SKILL.md` 里的 `name` 字段一致（`jianying-remove-dynamic-watermark`），否则技能不会被加载。
重启客户端后，输入"帮我去掉这个视频的动态水印"即可触发。

---

## 快速上手

### 路线 A：剪映

```bash
# 把水印轨迹换算成关键帧执行清单
python scripts/mask_plan.py --video-w 1280 --video-h 720 --fps 25 \
    --points "0:1100,40 3:900,80 6:700,120"
```

输出每个关键帧的时间点、蒙版位置与羽化值，照着在剪映里打帧。

### 路线 B：脚本

```bash
pip install -r requirements.txt

# 1) 先探测：看每帧置信度与轨迹，确认区间和起始坐标
python scripts/wm_remove.py --video in.mp4 --template tmpl.npy --probe \
    --range 1740:1820 --seed 900,62 --mode chroma

# 2) 再渲染：音轨直接 copy，只编码一次
python scripts/wm_remove.py --video in.mp4 --template tmpl.npy --out out.mp4 \
    --range 1744:1818 --seed 900,62 --mode chroma
```

| 参数 | 说明 |
|---|---|
| `--mode gray` | 暗底 / 普通背景，有符号模板减除 + 残差 inpaint |
| `--mode chroma` | 彩色背景、只剩色偏的淡残影，只动 Lab 的 a/b 通道 |
| `--mode both` | 色偏和亮度都在 |
| `--r2-min` | 低于该解释方差视为无水印，自动跳过（默认 0.12） |
| `--template` | `.npy` 字形模板，或一张水印 `.png`（内部转高频） |

模板怎么来、参数怎么调、踩过哪些坑，全在 [`references/algorithmic-removal.md`](references/algorithmic-removal.md)。

---

## 依赖

- Python ≥ 3.8
- `numpy`、`opencv-python`
- `ffmpeg`：优先用系统 PATH 里的；没有则用 `imageio-ffmpeg` 自带的；也可以用 `--ffmpeg` 指定路径
- 路线 A 另需剪映（手机版或专业版）

---

## 目录结构

```
jianying-remove-dynamic-watermark/
├── SKILL.md                          # 技能入口：路线选择、步骤骨架、排错表
├── references/
│   ├── algorithmic-removal.md        # 路线 B 完整手册（诊断/模板/定位/减除/验收/踩坑）
│   └── jianying-ui-map.md            # 剪映手机版与专业版菜单路径对照
└── scripts/
    ├── mask_plan.py                  # 水印轨迹 → 关键帧执行清单
    └── wm_remove.py                  # 路线 B 一键脚本（探测/跟踪/减除/渲染）
```

---

## 这套方法是怎么磨出来的

来自一条 1280×720 / 25fps / 1893 帧的真实素材，前后返工四轮：

| 轮次 | 症状 | 真正原因 | 关键手段 |
|---|---|---|---|
| 1 | 水印整体还在 | 只做了遮挡，没做减除 | 转路线 B，提字形模板 |
| 2 | 2–14s 沙地段残留 | 背景随机纹理，单帧模板锁不住 | 61 帧对齐平均提字形 |
| 3 | 1:01–1:04 红底残留 | 红底上水印是"提亮的暗红"，粉色度检测失效 | 零均值高频 + 带符号匹配 |
| 4 | 1:12 蓝天段淡残影 | 只有色偏、没有亮度（Δ灰度 +3，Δ(R−B) +23） | 只动 Lab a/b 通道 |

教训写成了手册里的 **§0 四问诊断** 和 **§6 十条踩坑表**——最大的坑是：**同一个水印在一条片子里常有两三种不同表现**，一种检测器通吃全片是不现实的。

---

## 已知限制

- 需要人工给出处理区间和起始坐标，不做全自动检测（自动全片扫描误检率高，纯白背景会退化）。
- 水印压在细密纹理或人脸高光上时，inpaint 仍会留下轻微涂抹感，此时建议降低强度或只做色度通道。
- 多一次转码（除非直接处理源片），建议 `--crf 17` 起步。
- 只在 Windows + OpenCV 4.x 上实测；Linux/macOS 理论兼容，未回归。

---

## 合规声明

本工具仅用于**自己拍摄、自己制作或已获授权**的素材。

不得用于去除他人作品的水印后二次发布、搬运或商用——这属于侵犯著作权，且平台侧有原创识别与投诉机制。提这类需求的，请自行承担后果。

---

## License

MIT，见 [LICENSE](LICENSE)。
