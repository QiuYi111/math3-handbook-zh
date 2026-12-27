---
title: 柯尔莫哥洛夫复杂性
---

有些字符串有简短的描述，有些则没有。长度为$64$的字符串$0101 \cdots 01$描述起来就是“$01$重复三十二次”，但由$64$次抛硬币得到的字符串几乎总是找不到比它本身短多少的描述。本章用一个字符串的最短打印程序的长度来衡量这个字符串。

::: figure fig:kolm-opening {fig=f5-kolm-opening width=1.0}
三条长度为$64$的字符串：一个模式、$\pi$的前$64$个二进制数字，以及用SHA-256的$64$位代替抛硬币的结果。右侧是每条字符串在小语言$D$中的最短程序长度（见@sec:kolm-descriptions）。$D$只找到了这个模式，别的什么也没找到，所以$\pi$的代价和抛硬币的结果一样高。
:::

这个度量只依赖于机器，且最多差一个常数；大多数字符串都无法压缩。Berry悖论表明这个度量不可计算，并由此得出Chaitin的不完备性定理。Go包是`examples/F5/kolm`。

## 目标

学完本章后，你能够：

- 定义$C(x)$，并证明不变性定理。
- 数一数程序的数量，证明大多数字符串都接近不可压缩；
- 证明$C$不可计算，但能从上方计算；
- 证明Chaitin的不完备性定理；
- 定义$K(x)$和$\Omega$，根据$\Omega$的比特位决定停机；
- 用不可压缩字符串证明下界。

## 前置知识

图灵机与Pal（@def:turm-machine，@prop:turm-palindromes），通用函数（@thm:halt-universal），交错计算（@alg:halt-dovetail），可枚举集（@thm:cenum-equivalent-forms）以及$\Sigma_1$-完备性（@thm:ginc-sigma-one-complete）。D12的Kraft不等式（@prop:grd-kraft）在@sec:kolm-prefix中回顾。
