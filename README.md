修改.github/workflows/third-party-RustDeskTempTopMostWindow.yml的克隆地址为自己的，并且更改commit哈希为当前的，或者直接删掉


复刻https://github.com/rustdesk-org/RustDeskTempTopMostWindow到自己的仓库，修改WindowInjection/img.cpp为黑色一像素png


rustdesk/src/privacy_mode/win_input.rs找到200多行
根据隐私模式快捷键替换代码.txt的内容替换代码
