# 如何建造合金冶炼炉

（截至 2.0.22 版本）

目前，你可以使用以下五种材料来建造合金冶炼炉：砖块、石砖、黑石、深板岩和末地石。合金冶炼炉是动态生成的，你可以通过数据添加更多可用材料，本页面对此进行了说明。

合金冶炼炉的基本形状如下：

![forge1](https://github.com/MirrorTree-MC/MirrorWiki-CN/blob/bdc7a7c808d389913ff5814e2570103019f51e0b/mods/alloyforgery/forge_1.png)

它的底部是 3×3 的结构，并且整体形状类似于烟囱。你可以在其周围放置更多方块，甚至覆盖顶部。玻璃部分仅用于展示基本形状，并不属于任何默认冶炼炉的一部分。

## 冶炼控制器

冶炼控制器由相应等级的冶炼炉材料与中心的高炉合成而成：

![forge2](https://github.com/MirrorTree-MC/MirrorWiki-CN/blob/bdc7a7c808d389913ff5814e2570103019f51e0b/mods/alloyforgery/forge_2.png)

### 等级与材料

冶炼炉的等级对于制造更难的配方或提高生产效率至关重要。

模组和整合包可以添加自己的合金锻炉，但默认情况下，你可以使用以下材料来建造锻炉：

- 石砖（一级）
- 砖块（一级）
- 磨制黑石（二级）
- 深板岩砖（二级）
- 海晶石（二级）
- 末地石砖（三级）

### 燃料

默认情况下，锻炉可以使用原版 Minecraft 的材料作为燃料。目前，它们接受以下物品：

- 煤炭及煤炭块
- 木炭
- 烈焰棒
- 熔岩桶

### 自动化

从 Alloy Forgery 2.0.0 开始，自动化功能得到了改进。你现在可以使用漏斗来自动进行合金锻造。

![forge3](https://github.com/MirrorTree-MC/MirrorWiki-CN/blob/bdc7a7c808d389913ff5814e2570103019f51e0b/mods/alloyforgery/forge_3.png)

注意 —— 你也可以使用漏斗矿车代替普通漏斗。但某些模组添加的物品传输方式可能不受支持。

从 Alloy Forgery 2.0.8 开始，当冶炼炉正在工作时，漏斗会自动停止插入物品。在较大的自动化装置中，或者使用较旧版本的模组时，你可能需要使用红石来实现更高效的自动化控制。

![forge4](https://github.com/MirrorTree-MC/MirrorWiki-CN/blob/bdc7a7c808d389913ff5814e2570103019f51e0b/mods/alloyforgery/forge_4.png)

为此，你可以在冶炼控制器上使用比较器。你甚至可以将比较器放置在冶炼炉内部来使用。
