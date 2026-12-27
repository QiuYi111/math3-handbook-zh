---
title: 数步数
---

一次运行的时间就是它的步数（@def:turm-configuration），作为输入长度的函数来度量。

::: definition def:pnp-time (时间)
1. 设$M$是图灵机，有一台或多台纸带（@def:turm-machine，@def:turm-multitape），且在其输入字母表$\Sigma$上的每个字上都停机。$M$在$w$上的时间$t_M(w)$是其对$w$的运行步数。$M$的**时间复杂度**是函数
$$ t_M(n) = \max \{ t_M(w) : w \in \Sigma^*, \ |w| = n \} . $$
2. 一个带有算术运算的寄存器程序包含 @def:rgm-program 和另外四项指令：$\mathrm{add}(i, j, k)$ 将 $R_i$ 设置为 $R_j + R_k$，将 $\mathrm{sub}(i, j, k)$ 设置为 $R_j \mathbin{\dot -} R_k$，将 $\mathrm{half}(i, j)$ 设置为 $\lfloor R_j / 2 \rfloor$，以及将 $\mathrm{mul}(i, j, k)$ 设置为 $R_j R_k$。运行的*单位成本*是其执行的指令数量，不包括 $\mathrm{halt}$。其*对数成本*对每条此类指令收取 $1$，再加上每个寄存器参数的二进制长度 $\ell(R)$，按重复计数且在指令执行前计算，其中 $\ell(0) = 0$ 和 $\ell(x) = \lfloor \log_2 x \rfloor + 1$ 适用于 $x \ge 1$。
:::

::: lean def:pnp-time
:::

时间复杂度是最坏情况。@prop:turm-binary-successor的后继元将$1$加到二进制数上。除$1^n$外，在每个长为$n$的字上它用$2n + 2$步，在$1^n$上用$2n + 3$步，对$n = 0$也是如此，所以$t_{\mathrm{Succ}}(n) = 2n + 3$。@prop:turm-palindromes的机器Pal在每个长为$n$的回文上用$(n + 1)(n + 2)/2 + 1$步，在其他字上用更少的步，所以这是$t_{\mathrm{Pal}}(n)$。`TestWorst`对$n \le 10$检查这两点。

数$x$按一元表示的长度为$x$，按二进制表示的长度为$\ell(x)$，所以@sec:rgm-computable的乘法程序的$7xy$步按二进制长度是呈指数增长的。从现在起，数都用二进制表示。

::: algorithm alg:pnp-steps (计算步数)
输入：一台图灵机$M$和一个长度$n$。

1. 对$\{ 0, 1 \}$上每个长为$n$的字$w$：在$w$上运行$M$，并数出步数。
2. 返回最大计数，即$t_M(n)$。
:::

@fig:pnp-steps画出三台识别回文的机器的图，输入为$0^n$，$n \le 64$。Pal有一台纸带，@sec:turm-variants中的Pal2有两台纸带，用$3n + 4$步，第三台机器在一台纸带上模拟Pal2（@thm:turm-multitape）。

::: figure fig:pnp-steps {fig=f5-pnp-steps width=1.0}
三台识别回文的机器在$0^n$、$n = 1, 2, 4, \dots, 64$上的步数，对数坐标，虚线为$n$和$n^2$。有两台纸带的Pal2沿斜率为$1$的直线。Pal和在一台纸带上模拟的Pal2沿斜率为$2$的直线。
:::

::: check chk:pnp-time
1. $t_{\mathrm{Pal}}(4)$是多少？长为$4$的哪些字能达到它？
2. 一台机器对$x$的二进制表示用$x + 1$步。它作为输入长度$n$的函数，时间复杂度是多少？
3. 当$R_1 = 12$时，$\mathrm{mul}(1, 1, 1)$的对数成本是多少？
:::
