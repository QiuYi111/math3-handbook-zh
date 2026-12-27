---
title: 表面积
---

你需要多少张纸来做一个盒子？多少张纸能包裹一个礼物？展开图有帮助，因为它清楚地显示了每个面一次。

## 相加面

一个固体的**表面积**是其所有面的总面积。它等于其展开图的面积。我们以平方单位来测量它，例如$\text{cm}^2$或$\text{m}^2$，与其他面积的单位相同。

::: example ex:nets-cube-squares (一个边长为3厘米的立方体)
看@fig:nets-cube-grid。立方体的每个面都是边长为3厘米的正方形，因此面积为$3 \times 3 = 9\ \text{cm}^2$。立方体有6个面，所以它的表面积是$6 \times 9 = 54\ \text{cm}^2$。
:::

::: figure fig:nets-cube-grid {fig=s7-nets-cube-grid width=0.4}
一个边长为3厘米的立方体。每个面被切成9个1厘米×1厘米的正方形。
:::

## 一个盒子的表面积

一个盒子有三组相对的面，如@fig:nets-pairs所示。设这个盒子长为$l$，宽为$w$，高为$h$。上下两个面的面积各为$l$乘以$w$。前后两个面的面积各为$l$乘以$h$。左右两个面的面积各为$w$乘以$h$。

::: figure fig:nets-pairs {fig=s7-nets-pairs width=1}
同一个盒子三次，$l$长，$w$宽，$h$高。（a）顶部和底部被涂色。（b）前面和后面被涂色。（c）左边和右边被涂色。
:::

::: proposition prop:nets-box-surface (一个盒子的表面积)
一个长为$l$、宽为$w$、高为$h$的盒子，其表面积为
$$2 \times (l \times w + l \times h + w \times h).$$
边长为$a$的立方体，其表面积为$6 \times a \times a$。
:::

::: proof (为何可行)
盒子的六个面都是长方形，每一对面有两个相同的面。每对中的一个面的面积是$l \times w$、$l \times h$或$w \times h$（第六章）。这三个面积的和是表面积的一半，因此我们将其乘以2。对于正方体，三个长度都是$a$，且$2 \times (a \times a + a \times a + a \times a) = 6 \times a \times a$。
:::

::: example ex:nets-box-surface (@fig:nets-box-net的盒子)
盒子长 6 厘米，宽 4 厘米，高 2 厘米。顶部是 $6 \times 4 = 24\ \text{cm}^2$，前面是 $6 \times 2 = 12\ \text{cm}^2$，侧面是 $4 \times 2 = 8\ \text{cm}^2$。它们加起来是 $24 + 12 + 8 = 44\ \text{cm}^2$。表面积是 $2 \times 44 = 88\ \text{cm}^2$。
:::

::: pitfall pit:nets-units (平方单位，不是立方单位)
小金求出盒子的表面积，并写下$88\ \text{cm}^3$。但表面积是一个面积，它计算覆盖外表的平方单位，因此它的单位是$\text{cm}^2$。盒子的体积则计算填满它的小小立方体（第十章），其单位是$\text{cm}^3$。对于这个盒子来说，那就是$6 \times 4 \times 2 = 48\ \text{cm}^3$，一个数值不同、单位也不同的数。
:::

## 棱柱与棱锥

对于棱柱或棱锥，从展开图中求出每个面的面积，然后相加。

::: example ex:nets-tent (@fig:nets-prism-net的帐篷)
每个端面都是一个底边为6厘米、高为4厘米的三角形，其面积是$6 \times 4 \div 2 = 12\ \text{cm}^2$。两个端面的总面积是$24\ \text{cm}^2$。三个矩形组合成一个长为8厘米、宽为16厘米的矩形，面积是$8 \times 16 = 128\ \text{cm}^2$。表面积是$24 + 128 = 152\ \text{cm}^2$。
:::

::: example ex:nets-pyramid (@fig:nets-pyramid-net的金字塔)
底面是一个面积为$6 \times 6 = 36\ \text{cm}^2$的正方形。每个三角形的底边长为6厘米，高为5厘米，因此其面积是$6 \times 5 \div 2 = 15\ \text{cm}^2$。四个三角形的总面积是$4 \times 15 = 60\ \text{cm}^2$。表面积是$36 + 60 = 96\ \text{cm}^2$。
:::

::: pitfall pit:nets-which-height (使用三角形的高)
对于金字塔的各个面，使用每个三角形从其底边中点沿面到顶点的高度。不要使用从底面中点垂直向上到顶点的金字塔高度。金字塔@fig:nets-pyramid-net高仅4厘米，但每个三角形的高度为5厘米。
:::

对于一个罐子，加上两个圆面和标签。一个半径为 4 厘米、高为 10 厘米的罐子，其两个底面的面积各为 $3.14 \times 4 \times 4 = 50.24\ \text{cm}^2$（第九章）。它的标签面积是 $25.12 \times 10 = 251.2\ \text{cm}^2$。表面积是 $50.24 + 50.24 + 251.2 = 351.68\ \text{cm}^2$。

::: check chk:nets-surface
1. 求棱长为 5 cm 的正方体的表面积。
2. 求一个长为10厘米、宽为5厘米、高为4厘米的盒子的表面积。
3. 一个四棱锥的底面边长是 4 cm。每个三角形的高是 3 cm。求它的表面积。
4. 一个立方体的表面积是$150\ \text{cm}^2$。每条边的长度是多少？
:::
