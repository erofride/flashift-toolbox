# 小闪工具箱 · FLASHIFT

> **图片来源**　小闪形象、表情和原创图标由 GPT 生成。界面截图来自程序的测试环境。Lucide 等第三方图标及组件的署名见随附许可。

一套可以拷走的 Windows 日常工具。把截图、计算器或常用换算放在工作台顶部，鼠标移过去就能用。默认显示 25 项，其余 26 项可以从「隐藏工具」中恢复。

[下载 Windows x64 便携版](https://github.com/erofride/flashift-toolbox/releases/latest) · [使用说明](windows/使用说明.txt) · 设计与制作 **ero fride**

![工作台](workbench.png)

## 快速开始

1. 下载 Flashift-Toolbox-1.3.0-Windows-x64.zip，完整解压到可写文件夹。
2. 运行「个人工具箱.exe」。程序适用于 64 位 Windows 10 / 11，需要 .NET Framework 4.8 和 Microsoft Edge WebView2 运行时。录制 MP4 还需要系统媒体组件。
3. 使用 Ctrl + K 搜索工具，支持拼音或首字母。左下角可切换工作台、小窗和效率模式。点「自定义常驻」选择直接在工作台操作的工具。

| 用途 | 示例 |
| --- | --- |
| 屏幕与图像 | 框选截图、文字与箭头标注、贴图、录屏、二维码识别、签名去白底 |
| 日常办公 | 中英文离线识别、表格提取、文本排序、图片水印、剪贴板历史 |
| 计算与换算 | 计算历史、带算式的单位输入、自选显示单位、小数位与结果复制 |
| 油田计量 | 桶、方和加仑互换，油气水指标、加药量、API 度和动液面估算 |
| 个人事务 | 日程与重复提醒、密码簿、分组电话本、便签 |

![纯净模式中直接使用常驻换算和计算器](pinned.png)

<details><summary>查看小窗</summary>

![小窗模式](mini.png)

</details>

## 拷贝和备份

「数据与备份」提供三种操作。

- **仅打包程序** 只包含 7 个程序与说明文件，适合分享。
- **带数据换机** 另外放入 Data/toolbox.json 与 Data/window.txt。只供本人迁移。也可关闭程序后直接复制整个文件夹。
- **导出备份** 单独保存 JSON。在另一台电脑上导入前可以预览。不同密码簿之间不直接覆盖。

密码簿加密保存。电话本、日程和便签等其他数据是明文。请保管好换机包和备份。录屏与手动另存的文件需另行保管。提醒需要程序保持运行。油田计算用于辅助核对，使用前请自行确认工况、单位口径与输入值。

## 从源码构建

需 Node.js 22.12 或更高版本与 Python 3.10 以上。首次运行 npm install 安装 package.json 中的构建依赖。图标和 OCR 语言资源已随项目提供。WebView2 SDK 组件取自 [Microsoft.Web.WebView2 1.0.3351.48](https://www.nuget.org/packages/Microsoft.Web.WebView2/1.0.3351.48)。

| 命令 | 作用 |
| --- | --- |
| npm run build | 生成单文件 HTML 和 Windows 主机用的离线资源 |
| npm run icons | 从矢量源稿生成多分辨率 ICO |
| npm test | 用无头 Edge 运行界面、数据导入和工具回归测试 |
| python windows/build.py | 调用 Windows .NET Framework 编译器构建 x64 便携包 |
| python windows/check_export.py | 从实际压缩包验证作者、程序清单、导出和异常恢复 |
| python windows/check_release.py | 在隔离目录检查 Windows 界面和数据迁移 |

HTML 版适合预览与本地图片处理。系统级框选、贴边与独立提醒请用 Windows 版。

第三方组件与许可见 [ThirdPartyNotices.txt](ThirdPartyNotices.txt) 和 [WebView2 许可](windows/webview2/LICENSE.txt)。
