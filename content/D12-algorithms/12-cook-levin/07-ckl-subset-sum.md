---
title: 子集和、背包问题与划分问题
---

## 数字作为工具

第8章的子集和问题问：正整数$a_1, \dots, a_k$中是否有一些数之和等于$t$。这里用来编码的工具是数字。从3-SAT的归约用十进制写数，每个变量占一位，每个子句占一位。设$\varphi$的变量为$x_1, \dots, x_n$，子句为$C_1, \dots, C_m$。

1. 每个变量$x_i$对应两个数：$y_i$对应$x_i = 1$，$z_i$对应$x_i = 0$。这两个数在$x_i$位上都含有数字1。此外，$y_i$在每个包含$x_i$的子句位上都含数字1，$z_i$在每个包含$\neg x_i$的子句位上都含数字1。
2. 每个子句$C_j$对应两个松弛数$g_j$和$h_j$，它们都在$C_j$位上含数字1。
3. 目标数$t$在每个变量位上都含数字1，在每个子句位上都含数字3。

其他位都是0。每一位上最多有五个数含数字1：变量的两个数，以及一个子句的三个文字和两个松弛数。因此这些数相加时不会向高位进位，和等于$t$当且仅当每一位上都等于$t$。图@fig:ckl-subset-sum给出了运行示例前两个子句对应的数。

::: figure fig:ckl-subset-sum {fig=d12-ckl-subset-sum width=0.85}
$C_1 = (x_1 \vee \neg x_2 \vee x_3)$和$C_2 = (\neg x_1 \vee x_2 \vee x_3)$对应的数，每个变量和每个子句各占一位。高亮的行，即$x_1 = x_2 = 1$和$x_3 = 0$，加上全部四个松弛数，总和为目标值11133。
:::

::: theorem thm:ckl-subset-sum (子集和问题是NP完全的。) {lean="none: the proof is a reduction from 3-SAT with numbers written digit by digit, and it is long"}
$\varphi$可满足，当且仅当上述这些数中有些之和等于$t$。所以 SUBSET-SUM 是 NP-完全的。
:::

::: proof
由第11章可知，SUBSET-SUM 属于 NP。设一个赋值满足$\varphi$。若$x_i = 1$，选$y_i$；若$x_i = 0$，选$z_i$。这样每个变量位上的和都是1。$C_j$位上的和等于$C_j$中真文字的个数，即1、2或3。再加上$C_j$的松弛数中的2、1或0个，使该位的和达到3。

反过来，设所选数字之和为$t$。没有进位，所以每一位的和由$t$确定。$x_i$位上的和为1，所以所选数字中恰好包含$y_i$和$z_i$之一，这就定义了一个赋值。$C_j$位上的和为3，而松弛数最多贡献2。所以，至少有一个被选中的$y_i$或$z_i$在$C_j$位上是数字1，也就是说，该赋值使$C_j$中的某个文字为真。

有$2n + 2m$个$n + m$位数，因此该实例有$O((n + m)^2)$位数字，并以多项式时间表示。
:::

```go file=examples/D12/sat/reduce.go region=three-sat-to-subset-sum
n, m := f.N, len(f.Clauses)
pow := make([]int64, n+m) // the clause j has the digit j, the variable i the digit m+i
pow[0] = 1
for d := 1; d < n+m; d++ {
    pow[d] = 10 * pow[d-1]
}
var nums []int64
var target int64
for i := range n {
    yes, no := pow[m+i], pow[m+i] // x_i true, x_i false
    for j, c := range f.Clauses {
        for _, l := range c {
            if l == Pos(i) {
                yes += pow[j]
            }
            if l == Neg(i) {
                no += pow[j]
            }
        }
    }
    nums = append(nums, yes, no)
    target += pow[m+i]
}
for j := range m {
    nums = append(nums, pow[j], pow[j]) // two slack numbers for each clause
    target += 3 * pow[j]
}
return nums, target
```

测试通过遍历所有子集来检验这个归约。注意目标数的大小：它有$n + m$位，所以$t \ge 10^{n+m-1}$。在这些实例上，第8章的表格需要$O(kt)$步，运行时间是指数级的。所以@thm:ckl-subset-sum并不与伪多项式算法（@def:dyp-pseudo-polynomial）矛盾。要得到 NP-难性，数字必须有很多位。如果数字用一进制表示，或受关于$k$的多项式限制，表格就能在多项式时间内跑完。图@fig:ckl-pseudo-polynomial比较了这两类限制。

::: figure fig:ckl-pseudo-polynomial {fig=d12-ckl-pseudo-polynomial width=0.85}
子集和表格的计算步数$n \cdot 2^b$（对应$n = 20$个$b$位数）随输入规模$n b$及其平方的变化，采用对数坐标。当$b$约为$\log_2 n$时，表格运行很快；一旦$b$像$n$那样增长，表格就变慢。
:::

本章其余问题即使其中所有数字都很小，也仍是 NP-完全的。这类问题称为强意义下的 NP-完全问题@garey1979。子集和问题不属于此类，除非$\mathrm{P} = \mathrm{NP}$，因为数字小时它的表格在多项式时间内就能跑完。

## 背包问题与划分问题

**分区问题**询问正整数$a_1, \dots, a_k$是否能分成两个和相等的集合。

::: corollary cor:ckl-knapsack-partition (背包问题与划分问题) {lean="none: the proof needs the NP-completeness of subset sum, which this library has not stated yet"}
背包问题的判定形式（@def:dyp-knapsack）“是否存在价值至少为$V$的可行集合？”与 PARTITION 问题都是 NP 完全的。
:::

::: proof
两者都属于 NP。对于背包问题，把 SUBSET-SUM 的一个实例$a_1, \dots, a_k$、$t$映射到物品上，其中$w_i = v_i = a_i$，容量为$W = t$，$V = t$。一个价值至少为$t$的可行集合，其总重量至多为$t$，总价值至少为$t$，而重量等于价值，所以其中各数之和为$t$。

对于划分问题，设$S = a_1 + \dots + a_k$。若$t > S$，答案就是否，因此把该实例映射到固定的否定实例$1, 2$。否则加上两个数$p = 2S - t$和$q = S + t$。新的总和为$4S$，所以划分的每一边和为$2S$。由于$p + q = 3S > 2S$，数$p$和$q$在不同的两边。$p$所在那一边的和为$2S$，当且仅当这一边其余各数之和为$t$。因此，新实例有划分，当且仅当$a_i$中某几个数之和为$t$。
:::

::: check chk:ckl-subset-sum
1. 写出单个子句$(x_1 \vee x_2 \vee \neg x_3)$所用的数及其目标值。
2. 为什么该构造使用十进制，而不是二进制？
3. 把这个归约应用到划分问题：数字为 3、5、7，目标为 10。
:::
