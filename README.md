# 真·雷霆枪 补丁：右闪突刺 → 斩刺二连

针对「真·雷霆枪」的一个小补丁。

## 功能

- 彻底禁用「轻击追击·右闪突刺」
- 跑 / 闪避 / 疾跑 / 连续闪避 / 完美闪避 后按轻击(X)，改为使出「斩刺二连」（第一段轻击，收枪时也会正常拔刀）

## 前置要求

必须先安装【真·雷霆枪 0.3.13】基础模组（含 EquipmentSkillFramework + TrueThunderSpear 等 DLL）。本补丁不含模组本体，只提供改好的数据文件。

## 安装方法

1. 退出游戏
2. 先备份原文件（见下方「还原方法」）
3. 下载本仓库的 `ThunderSpearChangHong.json`（文件页右上角 **Download raw file**），覆盖到：

   ```
   PBZ.exe 所在目录\ue4ss\Mods\EquipmentSkillFramework\Packs\ThunderSpearChangHong.json
   ```

4. 启动游戏即可，无需其他操作

## 还原方法

用备份的原始 `ThunderSpearChangHong.json` 覆盖回去；或重新安装真·雷霆枪 0.3.13。

## 改动说明（相对原版 0.3.13）

1. 7 处「跑/闪避+轻击」触发 tag：右闪突刺(BABA) → 斩刺二连(A.Draw)
2. 右闪突刺的 `ability_tags` 移除 3 个原生 tag：`ADash.Normal` / `ADash.Draw` / `Snap`
3. 斩刺二连的 `ability_tags` 加上这 3 个原生 tag，让原生闪避攻击 / 击杀追击也变成斩刺二连

详细改动见 `patch.diff`。

## 注意

- 本补丁只改 JSON 数据，不含个人伤害倍率/霸体等设置（那些在各自的 `ThunderSpearChangHong.csv` 存档里，互不影响）
- 覆盖前务必备份原文件
- 本补丁基于原作者数据，非官方，仅供学习交流

## 致谢

- **补丁作者**：kyogre
- **原模组**：真·雷霆枪 0.3.13
- **原作者**：M_o_n_d_a_y（[B站主页](https://space.bilibili.com/66873884)）
- 获取原模组请前往作者主页/视频，交流群 879633574
