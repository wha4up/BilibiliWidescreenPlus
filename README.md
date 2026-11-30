<div align="center">

![LOGO](https://raw.githubusercontent.com/wha4up/BilibiliWidescreenPlus/main/docs/LOGO.webp)

# B站宽屏+ (Bilibili Widescreen Plus)

[![适用站点](https://img.shields.io/badge/Site-bilibili.com-fb7299)](https://www.bilibili.com)
[![许可证](https://img.shields.io/badge/License-MIT-green)](https://opensource.org/licenses/MIT)
[![安装](https://img.shields.io/badge/Install-B站宽屏+-00A1D6)](https://raw.githubusercontent.com/wha4up/BilibiliWidescreenPlus/main/BilibiliWidescreenPlus.user.js)

</div>

> 自动宽屏 + 信息/评论/视频/弹幕多标签侧边栏，更高效地浏览视频信息。

<div align="center">

![UI diagram](https://raw.githubusercontent.com/wha4up/BilibiliWidescreenPlus/main/docs/ui-diagram.svg)

</div>

## 📖 简介

**B站宽屏+** 让 B 站播放页自动进入宽屏，并在播放器右侧展开一条多标签侧栏，依次放入**评论、视频信息、推荐列表和弹幕**。这些内容原本排在播放器下方，需要滚动才能看到；宽屏时播放器还会自动居中到视口顶部附近。

侧栏显示期间，脚本会接管页面滚动与相关模块的摆放；退出宽屏、进入全屏或小窗播放时，页面会恢复 B 站原样，不留残留样式。自动宽屏与侧栏可在脚本菜单中分别开关，默认只开启侧栏。

## ✨ 核心功能

### 1. 🖥️ 自动宽屏

* **自动宽屏**（可选，默认关闭）：打开视频后自动进入宽屏；手动退出后本页不再强制进入，双击画面可恢复。可在脚本菜单中开启。
* **播放器居中**（附带）：进入宽屏后自动滚动，让播放器停在视口顶部附近（默认距顶部 75px，可调）。

### 2. 📑 右侧聚合侧边栏

脚本将原本分散在页面下方的模块整合到播放器右侧的 Tab 栏中，包含：

* **📝 评论 (Comments)**：评论区。采用视觉投影方式贴合侧栏，保留 B 站原生的懒加载与分页，不破坏评论区的生命周期。
* **ℹ️ 信息 (Info)**：视频标题、播放数据、简介、标签、UP 主信息（番剧页为封面、标题、媒体信息与简介）。
* **▶️ 视频 (Videos)**：推荐视频列表（番剧页为选集列表、季度切换与相关推荐）。
* **💬 弹幕 (Danmaku)**：弹幕列表。

仅在宽屏或网页全屏时显示；退出时自动还原 B 站原样。

### 3. 🧰 底部工具栏抽屉 (Bottom Drawer)

* **智能隐藏**：点赞、投币、收藏、分享等“三连”工具栏被收纳至播放器底部隐藏。
* **悬停呼出**：鼠标移到**底部抽屉区域**时工具栏向上滑出，移开后自动收起，防止遮挡视频画面。

### 4. ⚙️ 个性化设置

* 独立的设置面板，可自定义侧栏宽度、圆角大小、边框、阴影、间距与播放器顶部偏移。
* 自动跟随 B 站原生的深色 / 浅色模式调整侧栏外观。

---

## 📄 支持的页面

| 页面 | 地址 |
|---|---|
| 普通视频 | `https://www.bilibili.com/video/*` |
| 列表播放 | `https://www.bilibili.com/list/*` |
| 番剧 / 影视 | `https://www.bilibili.com/bangumi/play/*` |

评论回复页（地址带 `#reply`）不自动进入宽屏，也不显示侧栏。

---

## 📥 安装与使用

1. **安装**：请确保浏览器已安装用户脚本管理器（如 **Violentmonkey** 或 **Tampermonkey**），然后安装[本脚本](https://greasyfork.org/zh-CN/scripts/492413-b%E7%AB%99%E8%87%AA%E5%8A%A8%E5%AE%BD%E5%B1%8F%E5%A2%9E%E5%BC%BA%E7%89%88)。
2. **生效**：打开支持的 B 站播放页即可使用。
3. **操作**：
   * **切换内容**：点击播放器右侧顶部的 Tab 图标切换评论 / 信息 / 视频 / 弹幕。
   * **三连操作**：鼠标移到播放器底部唤出工具栏。
   * **功能开关与设置**：点击脚本管理器菜单中的「自动宽屏模式」「侧边栏增强」或「⚙️ 打开设置面板」。

### 设置项

| 设置 | 默认值 | 说明 |
|---|---|---|
| 默认标签页 | 评论 | 侧栏打开时显示的标签 |
| 自动宽屏启动延迟 | 500 ms | 页面加载后多久进入宽屏，范围 0–5000 |
| 播放器居中偏移 | 75 px | 居中时播放器距视口顶部的距离 |
| 播放器与侧栏间距 | 12 px | 两者之间的水平间隔 |
| 浏览器边缘间距 | 12 px | 侧栏距窗口右边缘 |
| 侧栏最小 / 最大宽度 | 250 / 600 px | 最大宽度 0 表示不限制 |
| 圆角 / 边框 / 投影模糊 / 投影扩散 | 6 / 1 / 4 / 2 px | 侧栏外观 |

尺寸设置只接受 `px` 或纯数字（自动补 `px`）；`em`、`rem`、`%` 等单位会被判为非法并回退默认值。侧栏最小宽度不能大于最大宽度。

---

## ⚠️ 已知问题 (Known Issues)

* **番剧页**：切换选集后约 2 秒内如果手动滚动页面，播放器会被自动对齐回原位一次。普通视频页无此现象。
* 升级前若保存过非 `px` 尺寸（如 `1em`），升级后该项会静默回退为默认值。
* 与 [bilibili-evolved](https://github.com/the1812/Bilibili-Evolved) 的布局类功能同时开启时，两边会互相影响，建议关闭其中一方的相关功能。
* B 站改版后部分功能可能失效，欢迎反馈。

---

**免责声明**：本脚本仅供学习与交流使用，与 Bilibili 官方无关。

## 🤝 致谢

AI 协作者： Gemini、Deepseek、Hy
