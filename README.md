# Vitreous

一个原生 C 实现的液态玻璃材质演示：Win32 窗口 + WGL OpenGL 3.3 core，GLSL 330 片元着色器
逐像素算出玻璃的折射、色散、磨砂与高光，界面部分用 GDI 光栅化后当纹理合成。
单文件、无第三方依赖、不需要 Rust 工具链或任何下载。

两种玻璃风格：**Jelly**（柔和乳汁感）与 **Apple**（通透、边缘光收得更紧，按下会浮起发光）。
界面全部英文。

**下载**：从 [Releases](https://github.com/RSSeeker/Vitreous/releases/latest) 获取编译好的 `vitreous.exe`（Windows 10+，需要 OpenGL 3.3 驱动）。

![Vitreous](preview.png)

![Grid](preview2.png)

## 实现内容

- **玻璃形状**：48 个极径节点 + Catmull-Rom 插值，Circle / Pill / Squircle 三种基形；
  片元里用极坐标 SDF 求距离与法线，倒角处折射偏移、法线高光、边缘亮线、内阴影、外投影，
  以及 R/G/B 三通道分别偏移采样得到的色散。
- **两种风格**：
  - Jelly：`mix(col, 1, 0.035 + 0.06*blur)` 的乳汁色，边缘光带宽（`pow(rim, 12)`）；
  - Apple：饱和度 ×1.22、薄边高光（`pow(rim, 22)`）、按下时从触点扩散的内发光，
    以及随速度摆动的光向（`light` 时间常数 6）。
- **整体拉伸**：Apple 风格用无迹（traceless）形变张量 e1/e2 表示整颗玻璃的拉伸方向，
  由速度方向驱动、刹车/撞墙时沿冲击轴压扁；着色器通过 `uMinv` 把该仿射变换的逆转进 SDF 与法线，
  命中测试也用同一矩阵，所以拉伸后点击仍然准。
- **物理**：固定步长 1/240。拖拽弹簧 Apple K=700 / Jelly K=520；自由飞行阻尼、撞墙恢复系数 0.55；
  Jelly 走每节点径向弹簧（lap 平滑 + 均值归零），Apple 走 `-K2*off - 2*C2*offV` 的整体回弹；
  按下放大 Apple 1.14 / Jelly 1.07，指数逼近发光强度。
- **磨砂 / 高斯模糊**：半分辨率（W/2 × H/2）两遍可分离高斯，σ = blur × 26 / 2 输出纹素，
  半径 `ceil(3σ)` 上限 120，只在背景重建或滑块变化时重算；玻璃着色器按 `uUseBlur` 选清晰或模糊纹理。
- **背景**：Poster（加色径向光斑 + 网格 + `VITREOUS` 大标题 + 图例）、Grid（色带 + 坐标标签 +
  大号 `REFRACT`）、以及通过 WIC 解码的任意图片（cover 填充）。
- **底部面板**：24px 背景模糊 + 1.4 饱和度 + 62% 的 `rgb(22,24,34)` + 1px 内描边 + 投影；
  头部是 Jelly/Apple 分段控件 + Collapse，下面两组分段控件与四个滑块，
  排版按内容盒模型计算（content-box 440×172，外框 470×200 @ dpr 1）。
- **交互**：按住玻璃拖动 / 甩出撞墙、点击切换风格、形状与背景、滑块实时调参、收起面板、
  上传图片（文件对话框）、提示文字首次拖动后 0.6 s 淡出、窗口缩放与高 DPI 自适应。
- **桌面模式**：`--desktop` 把球和面板浮在真实桌面上，折射桌面实时内容（见下文）。

## 构建

需要 MinGW-w64 的 gcc（已在 gcc 16.1.0 上验证）：

```bat
build.bat
```

或手动：

```bat
gcc -std=c11 -O2 -Wall -Wextra -Wno-unused-parameter ^
    -D_WIN32_WINNT=0x0A00 -DWINVER=0x0A00 ^
    vitreous.c -o vitreous.exe ^
    -lopengl32 -lgdi32 -luser32 -lole32 -luuid -lshell32 -lcomdlg32 ^
    -mwindows -lm
```

MSYS / Git Bash 下用 `./build.sh`。产物为单个 `vitreous.exe`，无运行时依赖。

## 运行

```bat
vitreous.exe
```

默认 1180×780 可调窗口。头部 Jelly / Apple 切换风格；四个滑块是
Refraction、Dispersion、Blur、Jelly（0..1，默认 0.60 / 0.25 / 0.00 / 0.70）。

## 桌面模式

```bat
vitreous.exe --desktop
```

球不再待在窗口里，而是直接浮在桌面上，折射的是真实的桌面内容：终端文字、壁纸、正在播放的视频
都会被实时弯曲。屏幕底部还有一个浮空的控制面板，风格、形状、背景、四个滑块都能直接点，
除此之外屏幕上没有别的东西。

拖动球、甩到屏幕边缘会回弹；`1`/`2`/`3` 切换 Circle/Pill/Squircle，`Esc` 或右键退出。

实现方式：

- 两个 `WS_EX_LAYERED | WS_EX_TOPMOST` 弹出窗口共用一个 GL 上下文：球窗跟着球走，面板窗固定在底部居中；
- 用 `SetWindowDisplayAffinity(WDA_EXCLUDEFROMCAPTURE)` 把自己从系统捕获里排除，
  再用 `BitBlt` 抓取球下方的桌面作为背景纹理——不排除的话会抓到自己，形成白色反馈；
- 渲染结果先 `glReadPixels` 回来，预乘 alpha、翻转行序后交给 `UpdateLayeredWindow` 逐像素合成；
- 球窗只覆盖球 + 投影的范围（每帧像素比整屏少一个量级），面板按半帧率刷新以省 GPU。

限制与取舍：

- 需要 Windows 10 2004+（该 capture-exclusion 标志要求）和支持 OpenGL 3.3 的驱动；
- 正因为它对捕获不可见，录屏和截图里都拍不到这个球；
- 面板和球一样对截图/录屏不可见；
- 面板边缘的阴影区域会吃掉鼠标（分层窗口按 alpha 命中测试，半透明像素不再穿透）；
- 2560×1600、dpr 1.5 下大约 40 fps（球窗 768×768，每帧一次 BitBlt + 一次回读）。

## 命令行参数

| 参数 | 说明 |
| --- | --- |
| `--shot out.bmp` | 离屏渲染一帧并保存 24 位 BMP 后退出（截图 / 回归） |
| `--size WxH` | 渲染尺寸（默认 1180x780） |
| `--dpr X` | 设备像素比（默认取系统 DPI，上限 2） |
| `--ms N` | shot 模式先跑 N 毫秒物理（默认 600） |
| `--mode 0\|1` | jelly / apple（也接受名字，默认 apple） |
| `--shape 0\|1\|2` | circle / pill / squircle（也接受名字，默认 pill） |
| `--bg 0\|1\|2` | poster / grid / image（也接受名字） |
| `--collapse` | 启动时面板收起 |
| `--values r,d,b,j` | 折射、色散、模糊、Q 弹四个初值 |
| `--image PATH` | 启动时载入背景图片（png/jpg/bmp/webp） |
| `--click X,Y` | 在客户区坐标处模拟一次点击 |
| `--drag X0,Y0,X1,Y1` | 模拟一次拖拽 |
| `--hold X0,Y0,X1,Y1` | 模拟按住不放（调试按下发光/拉伸用） |
| `--desktop` | 桌面模式：球 + 控制面板浮在真实桌面上，折射实时桌面 |
| `--freeze` | 桌面模式调试：只抓取首帧桌面，窗口不排除捕获（便于截图验证） |
| `--debug-cap` | 桌面模式调试：不排除捕获（会看到白色自反馈） |
| `--log` | 日志写入 `vitreous.log` |

示例：

```bat
vitreous.exe --shot grid.bmp --bg grid --mode apple --ms 1500
vitreous.exe --shot hi.bmp --dpr 1.5 --size 1180x780 --shape pill --values 0.7,0.3,0.4,0.9
vitreous.exe --shot press.bmp --hold 400,300,700,420 --ms 900
```

## 代码结构（vitreous.c，约 2800 行）

| 区块 | 内容 |
| --- | --- |
| 画布 | 32 位 top-down DIB，自带 alpha 混合、圆角矩形、圆、盒子模糊 |
| 文本 | GDI 字体缓存（Segoe UI）+ 白色字形掩码，支持描边 |
| 图片 | WIC 解码为 BGRA，`load_image_wic` |
| 物理 | 48 节点极径、`stretch_inv`、`step_physics` |
| 布局 | `layout_update` 按内容盒模型计算面板与各控件矩形（含风格分段） |
| 界面 | `ui_rebuild` 把面板内容画进透明画布再上传纹理 |
| 渲染 | `blur_build` 半分辨率两遍高斯 → `glass_pass` 玻璃 pass → 场景 FBO；面板 pass 做 backdrop 模糊/染色/描边并与 UI 纹理合成 |
| 桌面模式 | 分层窗口跟随球体，`WDA_EXCLUDEFROMCAPTURE` 排除自身捕获，BitBlt 球下桌面 → 纹理，`UpdateLayeredWindow` 合成 |
| 窗口 | WGL 3.3 core 上下文、DPI 感知、鼠标/键盘、resize |
| 工具 | `--shot` 离屏 BMP、`--click/--drag/--hold` 合成事件、日志 |

## 渲染细节与限制

- 字体：GDI 最粗到 700，大标题的笔画比可变字体的 900 略细。
- 半分辨率高斯最多 120 抽样/遍，切换模糊强度时有 1 帧的重建。
- 提示文字的 `text-shadow` 用 alpha 通道三次盒式模糊近似（半径 4*dpr）。
- 玻璃投影按 10px 偏移 + 44px 平滑衰减近似。
- 桌面模式的球窗尺寸按 64 px 对齐，窗口比玻璃大一圈（透明边距用于投影与发光）。

玻璃内部取样色差 ≤5/255（dpr 1 下与参考渲染对比），面板几何偏差 ≤1 px。
