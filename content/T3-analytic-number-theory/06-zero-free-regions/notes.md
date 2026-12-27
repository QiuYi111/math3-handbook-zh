---
title: 补充阅读
---

## 历史

de la Vallée Poussin 于1896年证明了素数定理 [@vallee1896]。1899年，他给出了@thm:anzr-zeta的区域，并由此得到第7章中的误差项 [@vallee1899]。他的证明使用了所有零点上的乘积 [@davenport2000，第13章]。通过圆盘中$\zeta(s)$的界来推导的方法属于兰道 [@titchmarsh1986，第3章]。

兰道于1918年证明了@thm:anzr-landau：用$\zeta(s)$和三个 L 函数的乘积 [@landau1918b]。1935年，佩奇（Page）把这一思想用于所有不超过$Q$的模 [@page1935]。同年，西格尔（Siegel）证明了他的定理 [@siegel1935]，这是第8章的内容。

Littlewood 于1922年得到了因子$\log\log t$ [@ford2002b]。科罗博夫 [@korobov1958] 和维诺格拉多夫 [@vinogradov1958] 于1958年独立找到了第6.8节最后一行的区域。@eq:anzr-kadiri和@eq:anzr-vinogradov-korobov中的数值分别来自 Kadiri [@kadiri2005] 和 Ford [@ford2002b]。

## 后续内容

第七章将经典区域发展为带有误差项的素数定理。第八章对等差数列中的素数做同样的处理。第九章证明了利特伍德区域所需的结果，第十二章则利用该区域研究短区间内的素数。关于黎曼ζ函数的部分从第六章第8节继续展开。

## 其他书籍

达文波特用零点上的乘积给出了这些区域 [@davenport2000，第13、14章]。蒙哥马利（Montgomery）和沃恩（Vaughan）像我们一样使用局部公式，并给出了许多练习题 [@montgomeryvaughan2007，第6、11章]。蒂奇马什（Titchmarsh）给出了通用定理和维诺格拉多夫的方法 [@titchmarsh1986，第3、6章]。伊万涅茨（Iwaniec）和科瓦尔斯基（Kowalski）把所有 L 函数放在一起处理 [@iwanieckowalski2004，第5章]。

Mathlib 有 @lem:anzr-borel-caratheodory作为 `Complex.borelCaratheodory_zero` 和 `Complex.borelCaratheodory` [@mathlib2026]。不存在具有 $\sigma \ge 1$ 的零是 `riemannZeta_ne_zero_of_one_le_re`，且对字符而言是 `DirichletCharacter.LFunction_ne_zero_of_one_le_re`。本章的 Lean 模块为 `Math3/T3/Ch06ZeroFree.lean`。
