# Hammer 3.5.3 简体中文 完整免安装版

## 一、这是什么

Valve Hammer Editor 3.5.3（Yo Den 2015 改版）的完整程序 + 简体中文汉化。
解压后即可运行，不需要安装。界面、对话框、提示和帮助文档（hammer.chm）都已汉化。

## 二、运行

1. 建议解压到纯英文路径，例如 `D:\Hammer353` 或 `I:\Hammer353`。
2. 双击 `hammer.exe` 启动。
3. 首次启动会提示"没有可用的游戏配置"，点"否"，然后：
   工具 → 选项 → 游戏配置：
   - 游戏可执行文件：选你电脑上的 Half-Life 的 `hl.exe`
     （例如 `E:\SteamLibrary\steamapps\common\Half-Life\hl.exe`）
   - 游戏目录：`Half-Life\valve`
   - Mod 目录：按需填写（CS 等）
   - 游戏数据文件（FGD）：添加本目录下的
     `fgd\Half-Life\half-life_3.5.3.fgd` 和 `fgd\zhlt.fgd`
   - 编译程序：分别选本目录 `maps\` 下的 `hlcsg.exe`、`hlbsp.exe`、`hlvis.exe`、`hlrad.exe`
4. 如果你以前配置过 Hammer，可以把旧的 `GameCfg.wc` 复制到本目录，省去重新配置。

## 三、说明

- 本版不含 `GameCfg.wc`，避免把原作者的电脑路径带给你，所以需要按上面第 3 步配置一次。
- 不含 `hammer.exe.bak` / `hammer.chm.bak` 等英文备份。
- 不含 `hammer_default.exe` 和 16k/32k 实验版；需要时可在汉化补丁仓库的 `original/` 里找到原始文件。
- 帮助文档索引关键词保留英文，正文和目录是中文。
- 如果帮助里的图片显示红叉，是系统 IE"显示图片"设置问题，与汉化无关。

## 四、版权

Hammer 及 Half-Life 相关内容版权归 Valve Corporation 所有。
本包为非官方汉化整合，未获 Valve 授权，仅供学习交流，请支持正版。
