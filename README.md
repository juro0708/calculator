# 计算器

多功能计算器，单个 HTML 文件，打开就能用，不用安装、不用联网。

## 三种模式

- **简洁模式**：日常加减乘除
- **复杂模式**：科学计算
- **程序员模式**：进制转换与位运算

## 在线使用

打开 GitHub Pages 地址即可使用：

https://juro0708.github.io/calculator/

手机上也可以用浏览器打开，点菜单里的"添加到主屏幕"，桌面上就有图标。

## Android APK

不想用网页版的话，去 [Releases](../../releases) 下载 `calculator.apk` 安装。安装时需要在手机设置里允许"安装未知来源应用"。

## 文件

- `index.html`：计算器全部代码（HTML + CSS + JS，一个文件）
- 安卓壳：把 `index.html` 放进 WebView 套壳即为 APK
