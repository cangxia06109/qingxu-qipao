<div align="center">

<img src="app-icon.png" width="128" alt="情绪气泡应用图标">

# 情绪气泡

**点一下，把此刻的情绪放开。**

一款暖粉黄昏色的圣多纳释放提醒小玩具。纯 Canvas，零依赖，离线可玩。

<sub>网页版 · Android APK · 源码公开</sub>

</div>

---

![情绪气泡桌面端截图](screenshots/desktop.webp)

## 这是什么

「情绪气泡」把圣多纳释放法里那个简单的动作——**看见此刻的感受，允许它存在，然后松手**——画成了三个气泡和九颗星星：

- **3 个气泡**：想要控制、想要被认同、想要安全
- **9 颗星星**：万念俱灰、悲苦、恐惧、愤怒、贪求、骄傲、勇敢、接纳、平和

点一下气泡或星星，它会碎成光点和一圈涟漪；**5 秒后**，它会重新飘回来。

没有分数，没有失败，没有广告。情绪还会回来——没关系，可以再放开一次。

> 灵感来自 [圣多纳释放法（Sedona Method）](https://en.wikipedia.org/wiki/Sedona_Method)。这是一个自我提醒的小玩具，不构成任何医疗或心理治疗建议。

## 怎么玩

1. 点按任意气泡或星星——它会爆开、散成粒子、荡开一圈涟漪，还带一声轻响：气泡是「啵」，星星是「叮」
2. 等 **5 秒**，同一类对象重新飘回来
3. 想玩就玩，想停就停

所有气泡和星星都在整屏自由飘：随机位置、随机方向和速度，**匀速直线**前进；只有碰到彼此、屏幕边缘或右上角小喇叭时才改变方向——像小时候的泡泡屏保。右上角的小喇叭可以一键静音。没有分数，没有失败条件。

## 三种使用方式

### 在线玩 · GitHub Pages

**https://cangxia06109.github.io/qingxu-qipao/**

浏览器打开即可，手机竖屏已适配。

### 单文件网页版（离线）

下载根目录的 **[`index.html`](index.html)**，发到手机用浏览器打开。

- 页面、样式、脚本、图标（favicon / apple-touch-icon / manifest）全部内嵌在这一个文件里，**不联网也能玩**
- 鸿蒙 NEXT、iOS、桌面浏览器都能用
- 没有安装包；部分浏览器支持“添加到主屏幕”

### Android 安装包

下载 **[`qingxu-qipao-v1.4.apk`](qingxu-qipao-v1.4.apk)**（约 478 KB，Android 5.0+）

- 传到手机点开，允许「安装未知来源应用」即可；本地自签名，系统提示未知开发者属于正常
- 不申请任何权限，不联网
- **HarmonyOS NEXT（纯鸿蒙 5.x / 6.x）装不了 APK**——请用上面的网页版

<p align="center">
  <img src="screenshots/phone.webp" width="300" alt="情绪气泡手机竖屏截图">
</p>

## 界面与实现

- **暖粉黄昏配色**：暖白 → 桃粉 → 淡紫的对角渐变，右上暖光 + 左下紫雾
- **玻璃气泡**：径向渐变 + 白色高光 + 白边 + 柔和投影，深紫色文字
- **九种情绪色**：九类情绪各有一色；星星带径向渐变、发光描边，标签带浅色描边
- **点击音效**：Web Audio 实时合成——气泡是音调下坠的「啵」，九颗星按 C 大调五声音阶对应九个音高的「叮」；右上角喇叭按钮切换静音，不加载任何音频文件
- **纯 Canvas + 原生 JavaScript**：无框架、无依赖、无外部资源、无网络请求
- **手机适配**：viewport meta、`touch-action: none`、DPR 上限 2；所有对象按实际半径做圆碰撞，物理以 1/120s 子步积分防止穿透；星星标签始终留在画内
- **Android 壳**：一个 `Activity` + `WebView`，加载 `file:///android_asset/index.html`，沉浸式全屏、刘海屏短边延伸
- **零权限**：Android 清单里不申请任何权限（连 INTERNET 都没有）

## 项目结构

```text
.
├── index.html                    # 网页版（单文件，GitHub Pages 入口）
├── qingxu-qipao-v1.4.apk         # Android 安装包（约 478 KB）
├── app-icon.png                  # 1024×1024 图标
├── screenshots/
│   ├── desktop.webp
│   └── phone.webp
└── android/                      # Android 原生壳源码
    ├── AndroidManifest.xml
    ├── src/com/qingxu/qipao/MainActivity.java
    ├── res/                      # 主题、字符串、各密度图标
    └── assets/index.html         # 打包进 APK 的网页（与根目录 index.html 相同）
```

## 想自己改

- **玩法与速度**：都在 `index.html` 顶部的 `TYPES`（三个气泡）、`EMOTIONS`（九颗星）、`RESPAWN_DELAY`（重生延迟，默认 5.0 秒）、`MAX_SPEED` / `MIN_SPEED`、`STAR_MAX_SPEED` / `STAR_MIN_SPEED`、`PHYS_STEP`
- **配色**：`resize()` 里的 `bgGrad`、`duskGlow`、`violetGlow`
- **图标**：`app-icon.png`（1024px）；网页里内嵌的 favicon / apple-touch-icon / manifest 图标都由它缩放而来
- **Android 壳**：`android/` 是完整源码；构建用 Android SDK 34 的 `aapt2` → `javac` → `d8` → `zipalign` → `apksigner` 手工链，不依赖 Gradle

## 验证情况

| 项目 | 结果 |
|---|---|
| 桌面浏览器渲染 | 通过（Edge 1280×764，v1.4 实际画面已查看） |
| 物理与重生 | Node 模拟 60 秒（390×844、1280×764、20fps）：最大穿透 0px、越界 0、标签裁切 0；4.8s 未重生、5.05s 已重生 |
| 直线轨迹 | 单气泡隔离 60 秒：速度漂移 0、8 次方向变化全部发生在贴墙/撞按钮时 |
| 点击音效 | 桌面 Edge 已确认发声；触屏在 pointerup / touchend / click 再解锁（未在鸿蒙真机复测） |
| 静音按钮 | 通过（「关闭声音 / 打开声音」状态与图标同步切换） |
| APK 签名 | v1 / v2 / v3 均通过 |
| APK 对齐与资源 | `zipalign -c 4` 通过；`resources.arsc` 未压缩且 4 字节对齐 |
| Android 真机安装 | 未实测（制作时没有真机或模拟器） |
| HarmonyOS NEXT | APK 不支持，用网页版 |

## 更新记录

- **v1.4**：轨迹改成匀速直线，去掉定时随机转向；方向只在碰撞（彼此、屏幕边缘、声音按钮）后改变
- **v1.3**：碰撞重做（去掉 16px/26px 留白、按实际半径圆碰撞、所有对象互相弹开、1/120s 子步防穿透）；重生延迟 3 秒 → 5 秒；取消 3×3 格约束，气泡和星星全屏随机轨迹
- **v1.2**：修触屏设备点击无声——在 `pointerup` / `touchend` / `click` 时再解锁 AudioContext，取消静音时直接复位主音量；APK 版本 1.2
- **v1.1**：点击音效（气泡「啵」+ 星星「叮」）与右上角静音按钮；APK 版本同步到 1.1
- **v1.0**：首个版本

## 隐私

- 页面不加载任何第三方资源，没有统计、没有追踪、没有网络请求
- Android 版没有申请任何权限
