![zbioii · Gameplay 与引擎工具](./assets/cover.svg)

我主要用 Unreal Engine 5 和 C++ 做玩法系统与编辑器工具。我的本科毕业设计是一个小型 2D 引擎，我用它做了一款横版动作游戏，验证组件、碰撞和动画如何配合。

## [AshlandFarm](https://github.com/zbioii/AshlandFarm)　·　UE5 俯视角原型

<a href="https://github.com/zbioii/AshlandFarm/blob/main/docs/06_性能优化/08_Perspective_透视裁切.md"><img align="right" width="21%" src="https://raw.githubusercontent.com/zbioii/AshlandFarm/main/docs/screenshots/perspective_cut.png" alt="屋顶沿相机到角色的视线局部溶解"></a>

**屋顶已经消失，准星为什么还会打在屋顶上？**

材质裁掉了挡住角色的像素，屋顶的碰撞体却还在。我让准星也按相同的几何范围判断命中点。客户端能瞄准以后，服务端如何判定命中仍是一个独立的问题。

[遮挡与准星判定](https://github.com/zbioii/AshlandFarm/blob/main/docs/06_性能优化/08_Perspective_透视裁切.md) · [插件验收记录](https://github.com/zbioii/AshlandFarm/blob/main/docs/07_工具链/插件运行时验收.md) · [联机排查](https://github.com/zbioii/AshlandFarm/blob/main/docs/02_联机同步/联机跑通操作手册.md)

<br clear="right">

## [SilkSong1.0](https://github.com/zbioii/SilkSong1.0)　·　C++ 2D 引擎

<a href="https://github.com/zbioii/SilkSong1.0"><img align="right" width="21%" src="./assets/overlap.svg" alt="攻击框与目标重叠后，角色向上反弹的示意图"></a>

**角色下劈后弹了起来，敌人就一定扣血了吗？**

碰撞组件报告重叠后，角色先反弹，再请求结算伤害。敌人如果还在受击保护期内，就会跳过扣血。沿着这次攻击，可以看到引擎和玩法各自做了什么。

[主循环](https://github.com/zbioii/SilkSong1.0/blob/master/SilkSong/Source/Engine/Core/game.cpp#L71-L102) → [碰撞检测](https://github.com/zbioii/SilkSong1.0/blob/master/SilkSong/Source/Engine/Components/Collider.cpp#L147-L176) → [攻击反馈](https://github.com/zbioii/SilkSong1.0/blob/master/SilkSong/Source/Project/AttackBox.cpp#L46-L67) → [受击保护](https://github.com/zbioii/SilkSong1.0/blob/master/SilkSong/Source/Project/Enemy.cpp#L93-L115)

<br clear="right">

---

[封印深渊 · C++ 解谜与战斗](https://github.com/zbioii/C-Learn-demo)　/　[UE5 工程复盘与面试题库](https://github.com/zbioii/UE5-Gameplay-Interview-Guide)
