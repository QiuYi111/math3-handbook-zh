---
title: 补充阅读
---

## 历史

经典Hardy空间由单位圆盘内的解析函数构成。Hardy和F. Riesz开创了这一理论，这是N29的内容。1972年，Fefferman和Stein用极大函数和Riesz变换刻画了$H^1(\mathbb{R}^n)$，并证明了它与BMO的对偶性[@feffermanstein1972]。Fefferman于1971年宣布过这一对偶关系[@fefferman1971b]。Coifman于1974年在直线上发现了原子分解[@coifman1974]，Latter于1978年将其推广到$\mathbb{R}^n$[@latter1978]。2005年，Bownik证明，原子上的统一界并不推出$H^1$上的界[@bownik2005]。

Murat和Tartar的div-curl引理利用$E \cdot B$中的抵消性来处理弱极限[@murat1978]。设$E^k \to E$，$B^k \to B$在$L^2$中弱收敛，且$\operatorname{div} E^k = 0$，$\operatorname{curl} B^k = 0$。则在分布意义下$E^k \cdot B^k \to E \cdot B$。Coifman、Lions、Meyer和Semmes于1993年证明，这类乘积属于$H^1$[@coifmanlions1993]。

## 它去了哪里

第9章讨论带权的$L^p$上的Calderón-Zygmund算子的有界性。N29讨论圆盘上的Hardy空间，N11用二阶导数的行列式处理非线性方程。

## 其他书籍

[@stein1993，第III、IV章]讨论了所有$p \le 1$时的$H^p$以及与BMO的对偶性。[@grafakos2014b，第2、3章]有更多细节。

Mathlib 包含空间 $L^p$ 和卷积 [@mathlib2026]，但没有原子，也没有空间 $H^1(\mathbb{R}^n)$。
