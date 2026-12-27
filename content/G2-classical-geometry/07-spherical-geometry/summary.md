---
title: 本章小结
---

- 球面上的“直线”是大圆（@def:sph-great-circle），任意两条大圆交于两个对径点（@def:sph-antipodal，@prop:sph-great-circles-meet）。距离$d(x, y) = \arccos \langle x, y \rangle$满足三角不等式（@def:sph-distance，@thm:sph-triangle-inequality）。
- 球面的等距变换是正交矩阵（@def:sph-isometry，@thm:sph-isometries）。每一个变换最多可以表示为三个大圆反射的乘积（@def:sph-reflection，@thm:sph-three-reflections）。
- 球面三角形的边和角都在$(0, \pi)$中（@def:sph-triangle）。三条定律联系它们（@thm:sph-law-cosines，@thm:sph-dual-law-cosines，@thm:sph-law-sines）。极三角形交换边与角的补角（@def:sph-polar-triangle，@prop:sph-polar-duality）。
- 一个角为$\alpha$的月牙形区域的面积是$2\alpha$（@def:sph-lune，@prop:sph-lune-area）。吉拉德定理指出，球面三角形的面积等于其球面过剩角$A + B + C - \pi$（@def:sph-excess，@thm:sph-girard）。因此，两个角相等的三角形全等（@cor:sph-no-similar），欧拉公式$V - E + F = 2$由此得出（@thm:sph-legendre-euler）。
- 球极投影（@def:sph-stereographic）把圆映为圆或直线，并保持角度（@thm:sph-stereographic-circles，@thm:sph-stereographic-conformal）。
- 椭圆平面是将球面上的对径点等同处理得到的（@def:sph-elliptic-plane）。其两条直线恰好相交于一个点（@prop:sph-elliptic-lines）。
- @alg:sph-solve用 atan2 由三个角解三角形，@alg:sph-area用两种方法计算它的面积。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $S^2$ | $\mathbb{R}^3$的单位球，即长度为$1$的向量 | @sec:sph-great-circles |
| $d(x, y)$ | 两个单位球面上点的球面距离 $\arccos \langle x, y \rangle$ | @sec:sph-great-circles |
| $\sigma_C$ | 单位球在大圆上的反射 $C$ | @sec:sph-isometries |
