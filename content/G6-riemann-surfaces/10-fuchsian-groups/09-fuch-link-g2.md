---
title: 链接：铺砖
---

本节为G2读者准备。其余部分不会使用它。

## G2 的铺砖及其群 {#sec:fuch-link-g2-tilings link=G2}

G2研究圆盘这一几何，其中有直线、角和运动。它对三角形的面积公式（@thm:pdh-area-defect）就是我们的@prop:fuch-triangle-area。$\mathbb{D}$的自同构就是G2中保持定向的运动。

由@thm:pdh-tilings，正铺砌$\{ p, q \}$在@def:pdh-regular-tiling中恰好对满足$\frac{1}{p} + \frac{1}{q} < \frac{1}{2}$的情形存在。这就是@prop:fuch-triangle-groups对于数$2$、$p$、$q$的条件。从一块铺砌的中心到它的顶点和到各边中点的线，把这块分成$2p$个角为$\frac{\pi}{2}$、$\frac{\pi}{p}$、$\frac{\pi}{q}$的三角形。所以$\Delta(2, p, q)$由$\mathbb{D}$中保持这个铺砌的自同构组成。@fig:fuch-opening的八边形构成$\{ 8, 8 \}$，每块有$16$个三角形；七边形构成$\{ 7, 3 \}$，每块有$14$个。

@exr:pdh-fuchsian中的群由反射生成。偶数个这样的反射的乘积构成一个指数为$2$的子群，即第10.4节中的群$\Delta(l, m, n)$。所以，对一个三角形就是带反射的群的一块铺砌，而富克斯群需要两个三角形。在@def:wpg-fundamental-domain中，墙纸群的基本域与我们的相符，但面积的表现不同。墙纸群可以缩放，所以它的铺砌块可以有任意面积。由@prop:fuch-least-area，富克斯群的紧铺砌块面积至少为$\frac{\pi}{21}$；由@thm:fuch-area，面积只能取特征所给出的值。
