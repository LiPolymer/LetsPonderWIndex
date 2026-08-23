# LetsPonderW Index
[本仓库](https://gitlab.com/LiPolymer/LetsPonderWIndex)是 [Let'sPonderW](https://github.com/LiPolymer/LetsPonderW) mod 默认引用的思索来源, 您可以将您制作的思索贡献到本仓库供所有人享用

### 如何贡献

1. 从 Ponderer 以资源包导出
2. 分叉本仓库并克隆到本地
3. 以您将贡献的 modId 为名创建文件夹 *如 `ae2`*
4. 从现有条目下复制一份 `fragment.json` 到您的目录
5. 修改 `author` 字段为您的署名
6. 打开资源包, 将其内部 `data/ponderer` 目录复制到您的目录下
7. 确认您的目录和现存条目长得差不多,即类似如下结构:
    ```
   `xxx`
    - data
        - scripts
            - abc.json
            - ...
        - structures
            - def.nbt
            - ...
    - fragment.json
    ```
8. 双击 `lpwig.exe`, 整理目录

    *或者在项目根目录打开终端, 执行 `./lpwig`*
9. 提交所有文件, 推送到您的分叉, 并打开 合并/拉取请求