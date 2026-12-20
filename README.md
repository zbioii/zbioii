![zbioii · Gameplay 与引擎工具](./assets/cover.svg)

我用 C++ 做游戏开发。本科毕设时，我写了一个小型 2D 引擎，用横版动作游戏验证碰撞、动画和战斗。现在我主要在 Unreal Engine 5 里做玩法系统和编辑器工具。

## [AshlandFarm](https://github.com/zbioii/AshlandFarm)　·　UE5 俯视角原型

<a href="https://github.com/zbioii/AshlandFarm/blob/main/docs/06_性能优化/08_Perspective_透视裁切.md"><img align="right" width="26%" src="https://raw.githubusercontent.com/zbioii/AshlandFarm/main/docs/screenshots/perspective_cut.png" alt="屋顶沿相机到角色的视线局部溶解"></a>

**屋顶挡住角色时，能不能只切开挡住视线的那一块？**

Lua 把相机位置和角色焦点传给材质，材质再按像素裁切屋顶。画面里能看见角色以后，准星射线却仍可能打在已经看不见的屋顶上。为此，我又把裁切范围用在了准星判定里。

[遮挡与准星判定](https://github.com/zbioii/AshlandFarm/blob/main/docs/06_性能优化/08_Perspective_透视裁切.md) · [插件运行记录](https://github.com/zbioii/AshlandFarm/blob/main/docs/07_工具链/插件运行时验收.md) · [联机排查](https://github.com/zbioii/AshlandFarm/blob/main/docs/02_联机同步/联机跑通操作手册.md)

<br clear="right">

## [SilkSong1.0](https://github.com/zbioii/SilkSong1.0)　·　C++ 2D 引擎

**一次下劈命中，碰撞组件和游戏逻辑各做什么？**

动画事件生成攻击框，引擎检测重叠。命中敌人后，玩法层让角色反弹并结算伤害。攻击框到期后由 `World` 统一回收。

[主循环](https://github.com/zbioii/SilkSong1.0/blob/master/SilkSong/Source/Engine/Core/game.cpp#L71-L102) → [碰撞检测](https://github.com/zbioii/SilkSong1.0/blob/master/SilkSong/Source/Engine/Components/Collider.cpp#L147-L176) → [攻击反馈](https://github.com/zbioii/SilkSong1.0/blob/master/SilkSong/Source/Project/AttackBox.cpp#L46-L67) → [对象回收](https://github.com/zbioii/SilkSong1.0/blob/master/SilkSong/Source/Engine/Core/World.cpp#L83-L91)

---

[封印深渊 · C++ 解谜与战斗](https://github.com/zbioii/C-Learn-demo)　/　[UE5 工程复盘与面试题库](https://github.com/zbioii/UE5-Gameplay-Interview-Guide)
