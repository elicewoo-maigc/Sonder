Sonder 星诗 · 正式版 v1.0.5
================================

上传方式
--------
把本压缩包内的所有文件（保持在同一层目录）整体上传到站点根目录或任意子目录，
必须用 https（PWA / Service Worker 只在 https 或 localhost 下生效）。

文件说明
--------
index.html              主应用（锁屏 / 键盘 / 助手 / 创意工坊 / 设置）
login.html              登录页（门禁：读取 my_web_token / my_entry）
assistant.html          助手页（my_entry = assist 时跳转到这里）
sw.js                   Service Worker（缓存 sonder-shell-v2，含自动更新）
manifest.json           主应用 PWA 清单
assistant-manifest.json 助手页 PWA 清单
*.png                   图标（含 apple-touch 与 maskable）

安装到主屏
----------
iOS：Safari 打开站点 → 分享 → 添加到主屏幕（全屏 + 顶部状态栏透明）。
Android：Chrome 打开 → 菜单 → 安装应用 / 添加到主屏幕。

本次更新
--------
1. 全屏：根节点改为「可滚动文档 + 一级页面按整屏高铺满」（照星曈做法），
   不再出现底部被切断的一条。
2. 壁纸改为 cover 居中裁切，不拉伸（拉伸会把图片糊掉）。
3. 锁屏输完密码 → 进主屏 → 按「锁屏模式跳转时间」自动跳转（可在设置里关）。
4. 键盘模式 / 助手模式：返回键与卡片不再叠在一起，内容整体回到正中。
5. 浅色 / 深色两套配色，设置 → 外观设置 → 系统设置 → 外观模式 切换。
