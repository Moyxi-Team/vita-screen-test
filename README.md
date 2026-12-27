# Vita Screen Test v1.0.0 简体中文点阵版

PS Vita 屏幕测试工具 **Vita Screen Test v1.0.0** 的简体中文版。

- 原版项目：https://github.com/ibrahim-dogan/vita-screen-test
- TITLE_ID：`VSTA00001`

## 为什么这个汉化不是改字符串

原版界面**没有调用任何系统字库**，屏幕上的文字是用内置的 4×6 英文点阵逐像素画出来的。直接把提示语换成中文会全部渲染成空白方块，因此本版的做法是：

1. 新增 `src/zh_font.h`：内置 ASCII 8×16 点阵 + 34 个汉字点阵；
2. 重写文字渲染函数，按 UTF-8 解码后查点阵表绘制；
3. 界面提示、测试项名称与说明全部替换为简体中文。

## 文件

| 文件 | 大小 | 说明 |
| --- | --- | --- |
| `vita_screen_test_zh.vpk` | 149,079 B | 简体中文版（自带点阵字库，不依赖系统字库） |
| `vita_screen_test_original.vpk` | 72,545 B | 英文原版备份，便于对比/回退 |

## 安装

VitaShell 安装 VPK，TITLE_ID 与原版一致，会覆盖原版气泡。

## 署名

原版版权归 ibrahim-dogan；本仓库仅新增中文点阵字库与渲染逻辑，测试项与判定逻辑未改动。
