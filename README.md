# RustDesk 隐私模式1定制

目标：

- 隐私模式1下仅显示**纯黑遮挡窗口**
- 禁用 `Ctrl + P` 快捷键退出隐私模式

---

## 第 1 步：Fork 必要仓库

需要 fork **两个仓库**：

1. RustDesk 主仓库  
   https://github.com/rustdesk/rustdesk

2. 隐私模式遮挡窗口组件  
   https://github.com/rustdesk-org/RustDeskTempTopMostWindow

---

## 第 2 步：修改代码

### 2.1 纯黑遮挡窗口

仓库：`RustDeskTempTopMostWindow`  
文件：

WindowInjection/img.cpp


操作：

- 将该文件替换为本仓库的img.cpp纯黑一像素版本并提交

---

### 2.2 禁用 Ctrl + P

仓库：`rustdesk`  
文件：

rustdesk/src/privacy_mode/win_input.rs


操作：

- 按照本仓库的patchedcodes.rs文件的内容替换相关位置的代码
- 提交修改

---

## 第 3 步：更新构建引用

在 `rustdesk` 仓库中修改 workflow：

.github/workflows/third-party-RustDeskTempTopMostWindow.yml


操作：

- 只需要修改46行git clone https://github.com/rustdesk-org/RustDeskTempTopMostWindow RustDeskTempTopMostWindow
- 改成你fork的RustDeskTempTopMostWindow仓库地址
- 和51行cd RustDeskTempTopMostWindow && git checkout 53b548a5398624f7149a382000397993542ad796
- 从 &&开始删掉后面的
- 提交修改
---

完成后重新构建即可生效。
