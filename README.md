# ImagePlayer

基于 C++ / Qt Quick 的多视图图像查看与对比工具。通过动态分屏、拖放缩放、鸟瞰导航和像素查看，观察原图与处理后图像的差异。这是早期个人工程实践项目，不是医疗诊断软件。

## 实际运行画面

截图来自作者本地编译版本（VS2022 + Qt 5.9.7 Win32 构建验证通过）。已包含普通 PNG/JPG/BMP 的 RGB 通道取反与直方图重算修复，支持与 RAW 图像同台多视图对比。

### 双视图取反对比

![玩偶照片原图与取反结果](docs/screenshots/compare-toy.webp)

左右视图显示原图与取反结果，右下角为各视图的鸟瞰缩略图，底部显示像素坐标与数值。本地路径、打开提示中的文件名已遮盖，示例图原水印保留。

### 摄影图片对比

![摄影示例与取反结果](docs/screenshots/compare-photo.webp)

使用普通照片展示多视图、取反与鸟瞰导航，不以单一影像类型限定工具用途。

## 当前功能与边界

| 能力 | 实现范围 |
| --- | --- |
| 动态视图布局 | 按行列组织多个图像视图 |
| 图像打开 | 文件选择、拖放；界面列出 PNG/JPG/JPEG/BMP/RAW，具体解码受 Qt 图像插件影响 |
| 图像交互 | 拖动、以鼠标位置为中心的滚轮缩放，多个视图共享缩放/位置状态 |
| 鸟瞰导航 | 缩略图与当前可视区域联动 |
| 图像取反 | 支持 RAW 灰度映射反转，以及普通 PNG/JPG/BMP 的 RGB 通道取反（保留 Alpha）与直方图重算 |
| 像素查看 | 坐标与像素数值；普通 PNG/JPG/BMP 当前取红色通道，并非所有格式的统一灰度值 |
| 灰度与直方图 | RAW 读取/灰度映射、RAW 自动亮度；QCustomPlot 显示直方图 |
| 图片保存 | 使用 QImage 保存当前结果；并非所有格式都完成导出回归 |

注意：界面虽包含去噪参数入口，当前 `imageSever` 未提供对应的 `denoiseImage` 后端方法，不列为已完成能力。ROI 裁剪矫正、Plot Profile 等探索也不作为本版已验收交付。截图展示不等于所有功能、输入格式与异常路径均通过测试。

## 技术结构与架构说明

```mermaid
flowchart LR
    QML["QML 视图层 (qml/)<br/>多视图分屏 · 滚轮缩放/拖拽 · 鸟瞰联动 · 像素探针"]
    Sever["ImageSever (src/imagesever.*)<br/>QML-C++ 调度桥接 · QThread 生命周期管理"]
    Raw["RawImage (src/rawimage.*)<br/>子线程解码 · 16-bit RAW 映射 · RGB 取反 · 直方图统计"]
    Prov["ImageProvider (src/imageprovider.*)<br/>向 Qt Quick 提供实时图像纹理"]
    Plot["QCustomPlot / QmlPlot<br/>灰度直方图实时渲染"]

    QML <-->|"信号槽 / 属性绑定"| Sever
    Sever -->|"跨线程信号调用"| Raw
    Raw -->|"sendImage / sendMinMax"| Sever
    Sever -->|"更新图像缓存"| Prov
    Prov -->|"image:// 异步取图"| QML
    Sever -->|"直方图数据"| Plot
    Plot -->|"QQuickPaintedItem"| QML
```

- `qml/`：动态行列布局、工具栏、以鼠标为中心的缩放拖放、鸟瞰图和状态反馈。
- `src/imagesever.*`：作为视图与工作线程之间的调度中枢，通过信号槽连接 QML 界面与 `RawImage` 后台处理线程，避免大图读写与直方图计算阻塞 UI 线程。
- `src/rawimage.*`：负责 QImage 与 16-bit RAW 读取、灰度映射、自动亮度、像素查询、RGB/RAW 取反、越界保护及图片保存。
- `src/imageprovider.*`：继承 `QQuickImageProvider`，向 Qt Quick 视图提供按视图索引管理的图像数据。
- `src/qmlplot.*`、`src/qcustomplot.*`：将 `QCustomPlot` 封装为 QML 可用组件，实时展示当前图像灰度分布直方图。
- `t2d/`：仓库内置的 Toou2D 控件库及本项目适配。

## 构建与运行

需要 CMake 3.16+、C++11 编译器、Qt 5.9+。原项目使用 Qt 5.9.7；较新 Qt 5 Kit 可作为构建起点，但本轮未重新验证所有版本。Qt 6 不是当前 CMake 配置的直接替换项。

Qt 模块：Core、Gui、PrintSupport、Qml、Quick、Svg、Widgets，以及运行时使用的 Qt Quick Controls 2、Qt Graphical Effects、Qt Labs Platform。Windows 编译器与 Qt Kit 必须匹配架构（x86/x64）和工具链。

在匹配 Qt Kit 的开发者命令行中运行。下面的 Qt 路径只是示例，请改成自己的安装位置；Ninja 需已安装：

```powershell
cmake -S . -B build-cmake -G Ninja -DCMAKE_PREFIX_PATH="C:/Qt/5.15.2/msvc2019_64"
cmake --build build-cmake
.\build-cmake\ImagePlayer.exe
```

Windows 下，如 CMake 找到 `windeployqt`，可将 Qt DLL、插件与 QML 运行时复制到可执行文件旁：

```powershell
cmake --build build-cmake --target deploy
```

也保留 `ImagePlayer.pro` 供 Qt Creator/qmake 使用。请使用干净的构建目录，不混用不同 Qt Kit 的缓存。

## 使用方式

1. 从顶部布局按钮选择需要的行列数。
2. 点击目标视图，再通过打开按钮或拖放加载图片；RAW 文件需要正确的尺寸、位深与字节序。
3. 拖动、滚轮缩放，结合鸟瞰图定位；观察底部像素信息。
4. 在左右视图加载相同图片，选择其中一幅执行“取反”，进行前后对照。
5. 根据需要查看直方图或另存当前结果。处理重要原图前，请使用副本。

## 验证说明与许可

2026-12-04：合入 `src/rawimage.cpp` 普通图像 RGB 取反与直方图重算修复，在 VS2022 + Qt 5.9.7 (Win32) 下通过 CMake 编译验证，并补充模块架构图与公开示例截图说明。本轮未对所有输入格式与异常路径做全量自动化回归。

本仓库公开代码不代表所有依赖与示例素材均采用同一许可证。内置 `src/qcustomplot.h` 声明 GPL v3 或更新版本，不能用原 README 的 Public Domain 表述覆盖。复用前应分别核查 Qt、Toou2D、QCustomPlot 和其他文件自带的许可声明。本次文档更新不替任何依赖或示例图片新增授权。
