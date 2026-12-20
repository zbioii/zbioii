![zbioii · Gameplay 与引擎工具](./assets/cover.svg)

我用 Unreal Engine 5 和 C++ 做玩法系统与编辑器工具。这里记录三个开发问题，以及我如何用源码、测试和运行记录来回答它们。

## [AshlandFarm](https://github.com/zbioii/AshlandFarm) · UE5 玩法原型

<a href="https://github.com/zbioii/AshlandFarm/blob/main/docs/06_性能优化/08_Perspective_透视裁切.md"><img align="right" width="21%" src="https://raw.githubusercontent.com/zbioii/AshlandFarm/main/docs/screenshots/perspective_cut.png" alt="屋顶沿相机到角色的视线局部溶解"></a>

**屋顶已经消失，准星为什么还会打在屋顶上？**

材质裁掉了像素，屋顶的碰撞体却还在。准星射线也要检查命中点是否落在裁切区域内。半径设为 300 时，测试用 299 和 301 两个点检查边界内外的行为。

[C++ 源码](https://github.com/zbioii/AshlandFarm/tree/source/Source/AshlandFarm/Private/Reforge) · [Lua 判定](https://github.com/zbioii/AshlandFarm/blob/source/Content/Script/0_/Comp/PerspectiveCut.lua#L16-L50) · [边界测试](https://github.com/zbioii/AshlandFarm/blob/source/Tests/PerspectiveCut_spec.lua#L44-L99) · [联机排查](https://github.com/zbioii/AshlandFarm/blob/main/docs/02_联机同步/联机跑通操作手册.md)

<br clear="right">

## [编辑器工具](https://github.com/zbioii/UE5-Gameplay-Interview-Guide/blob/main/01_作品集/02-自研插件技术拆解.md) · 资产校验与烘焙

<a href="https://github.com/zbioii/AshlandFarm/blob/main/docs/07_工具链/插件运行时验收.md"><img align="right" width="21%" src="./assets/baking.svg" alt="足迹笔刷写入渲染目标的分层示意图"></a>

**导出了一张 PNG，怎么知道里面真的有足迹？**

先检查渲染目标，再对照导出图。一次 512 × 512 的像素回读中，有 8,944 个非零像素。这说明渲染目标里有内容，足迹的位置和形状还要对照 PNG 检查。

[足迹验收记录](https://github.com/zbioii/AshlandFarm/blob/main/docs/07_工具链/插件运行时验收.md) · [武器资产校验 C++](https://github.com/zbioii/AshlandFarm/blob/source/Source/AshlandFarm/Private/Reforge/Data/WeaponDataAsset.cpp#L98-L170)

<br clear="right">

## [SilkSong1.0](https://github.com/zbioii/SilkSong1.0) · 本科毕设

<a href="https://github.com/zbioii/SilkSong1.0"><img align="right" width="21%" src="./assets/overlap.svg" alt="攻击框与目标重叠后，角色向上反弹的示意图"></a>

**角色下劈后弹了起来，敌人就一定扣血了吗？**

本科毕设期间，我参考 [BitingStorm/SilkSong](https://github.com/BitingStorm/SilkSong) 学习和修改 2D 引擎项目。公开版本里，角色先反弹，再请求结算伤害。受击保护期内，敌人会跳过扣血。

[碰撞检测](https://github.com/zbioii/SilkSong1.0/blob/master/SilkSong/Source/Engine/Components/Collider.cpp#L147-L176) → [攻击反馈](https://github.com/zbioii/SilkSong1.0/blob/master/SilkSong/Source/Project/AttackBox.cpp#L46-L67) → [受击保护](https://github.com/zbioii/SilkSong1.0/blob/master/SilkSong/Source/Project/Enemy.cpp#L93-L115)

<br clear="right">

---

[封印深渊 · C++](https://github.com/zbioii/C-Learn-demo) / [UE5 工程笔记与题库](https://github.com/zbioii/UE5-Gameplay-Interview-Guide)
