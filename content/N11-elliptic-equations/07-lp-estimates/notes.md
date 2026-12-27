---
title: 补充阅读
---

## 历史

Calderón 和 Zygmund 于1952年证明了该不等式@calderonzygmund1952。一维函数的此类结果早在20世纪20年代就已知道。他们的证明用到了全纯函数，而高维空间中没有全纯函数。停止立方体的划分取代了全纯函数。该论文研究了一般的核：其大小为$|x|^{-n}$，在球面上的平均值为$0$。位势的二阶导数是它的第一个应用。

Agmon、Douglis 和 Nirenberg 于1959年证明了任意偶数阶方程、一般边界条件的边界估计@agmon1959。@sec:ecz-variable中的冻结系数沿用了 Schauder 理论的同一思路。

John 和 Nirenberg 于1961年证明了@lem:ecz-exponential[@johnnirenberg1961]。随后几年表明，这类函数在许多问题中是替代有界函数的正确选择。

Meyers 于1963年发现了他的定理@meyers1963。他的证明与我们的不同（@exr:ecz-meyers-limit）。Gehring 十年后在一篇关于拟共形映射的论文中证明了他的引理@gehring1973。后来人们发现，将该引理与 Caccioppoli 不等式结合，就无需任何核即可得到 Meyers 定理。这个证明也适用于方程组和非线性方程，所以如今它是通常采用的方法。Astala 于1994年在平面上找到了最优指数@astala1994。

## 它在何处用

第八章用@thm:ecz-solvability证明特征函数以及$-\Delta u = f(u)$的解的正则性。第九章采用与@sec:ecz-meyers相同的系数，并用@lem:ecz-exponential完成从正幂次到负幂次的过渡。第十章回到强解：它的最大值原理只需要$u \in W^{2,n}$，之后@cor:ecz-uniqueness对一般系数成立。第十二章用@lem:ecz-gehring处理方程组。

## 其他书籍

[@gilbargtrudinger2001, 第9章] 是强解的标准参考，其中给出了@sec:ecz-variable在准确假设下的估计。[@stein1970, 第一章和第二章] 专门讨论这些算子本身。[@giaquinta1983, 第五章] 专门讨论反 Hölder 不等式和方程组。[@hanlin2011, 第3章] 用几页篇幅证明了 John 和 Nirenberg 的引理。

Mathlib 中有层饼公式和 Vitali 覆盖引理 [@mathlib2026]。撰写本文时，我们没有在其中找到 Calderón-Zygmund 不等式。停止立方体是一个很好的第一个目标，因为其证明是对二进立方体的递推。问题@exr:ecz-lean-cubes的解答证明了阶梯函数的中心估计。
