---
title: 移位寄存器与包含256个元素的域
---

有限域内置在硬件中。一串按位移动并反馈的电路——线性反馈移位寄存器，计算$x$在$\mathbb{F}_2[x]/(f)$中的幂。包含256个元素的域将字节转化为一个域，而AES密码就在其中进行运算。

## 线性反馈移位寄存器

::: definition def:ffld-lfsr (线性反馈移位寄存器)
设$f = x^n + c_{n-1}x^{n-1} + \dots + c_1x + c_0 \in \mathbb{F}_2[x]$。以$f$为反馈多项式的**线性反馈移位寄存器**有$n$个单元$s_0, \dots, s_{n-1}$，每个单元存一位。每一步把状态$(s_0, \dots, s_{n-1})$替换为
$$ (c_0s_{n-1},\ s_0 + c_1s_{n-1},\ s_1 + c_2s_{n-1},\ \dots,\ s_{n-2} + c_{n-1}s_{n-1}) . $$
:::

::: lean def:ffld-lfsr
:::

每一位向上移动一个单元，从顶部单元移出的位加到满足$c_i = 1$的单元$i$中。在硬件中，这是一排触发器和几个异或门。

这里的代数运算就是乘以$x$。把状态看作$\mathbb{F}_2[x]/(f)$中的类$s = s_0 + s_1x + \dots + s_{n-1}x^{n-1}$。于是
$$ xs = s_0x + \dots + s_{n-2}x^{n-1} + s_{n-1}x^n , $$
并且$x^n = c_0 + c_1x + \dots + c_{n-1}x^{n-1}$模$f$，因为$-1 = 1$。所以寄存器的一步是映射$s \mapsto xs$，经过$k$步后，状态为$x^ks$。@fig:ffld-lfsr画出了$x^4 + x + 1$的寄存器，它的一步是$(s_0, s_1, s_2, s_3) \mapsto (s_3, s_0 + s_3, s_1, s_2)$。

::: figure fig:ffld-lfsr {fig=a5-ffld-lfsr width=0.95}
上部：以$f = x^4 + x + 1$为反馈多项式的寄存器，单元为$s_0, \dots, s_3$。$s_3$的位回到$s_0$，并加到$s_1$中。下部：从$1000$出发的十五个状态，代表类1，写作$s_0s_1s_2s_3$。经过$k$步后的状态是$x^k$模$f$，寄存器遍历每个非零状态各一次，经过15步后回到$1000$。
:::

::: proposition prop:ffld-lfsr-period (寄存器的周期）{lean=“none”：该命题需要确定 x 在 F_2[x]/(f) 中的阶) and the period of a register, and the proof is left to a later pass"}
设$f \in \mathbb{F}_2[x]$的次数为$n$和$f(0) = 1$。

1. $x$类在$\mathbb{F}_2[x]/(f)$中是一个单位。从状态$1$开始的寄存器，经过$e$步后第一次回到原来状态，其中$e$是$x$的阶。
2. 若$f$不可约，则每个非零状态的周期为$e$，且$e$整除$2^n - 1$。
3. 周期是$2^n - 1$，且寄存器经过所有非零状态，当且仅当$f$不可约且$x$生成$\mathbb{F}_{2^n}^\times$。
:::

::: proof
1. 由于商中有$c_0 = 1$，所以$x(x^{n-1} + c_{n-1}x^{n-2} + \dots + c_1) = f - 1 \equiv 1$，因此$x$是单位。这个环是有限的，因此$x$有有限阶$e$。经过$k$步后，状态$1$变为$x^k$。这恰好当$e$整除$k$时等于$1$。
2. 若$f$不可约，则商是域$\mathbb{F}_{2^n}$。对$s \neq 0$，$x^ks = s$当且仅当$x^k = 1$，因此$s$的周期为$e$。由拉格朗日定理，阶$e$整除$\lvert\mathbb{F}_{2^n}^\times\rvert = 2^n - 1$。
3. 状态构成一个有$2^n$个元素的集合，且$0$始终是$0$，因此周期$2^n - 1$意味着1的轨道包含所有非零状态。于是每个非零类都是$x$的幂，因此都是单位，商就是域。所以$f$不可约，且$x$生成单位群。逆命题即第2部分中取$e = 2^n - 1$的情形。
:::

::: algorithm alg:ffld-lfsr (寄存器的一步操作)
1. $t \gets s_{n-1}$，即移出寄存器的位
2. 对$i = 0, \dots, n - 1$：$s'_i \gets s_{i-1} - t\,f_i$，其中$s_{-1} = 0$，这里$f_i$是$x^i$在$f$中的系数
3. 返回 $s'$
:::

```go file=examples/A5/gf/gf.go region=lfsr
top := s[n-1] // the cell that leaves the register
next := make([]int, n)
for i := range n {
    prev := 0
    if i > 0 {
        prev = s[i-1] // each cell moves up by one
    }
    next[i] = ((prev-top*f.Coeff(i))%p + p) % p // x^n = -(f_0 + ... ) feeds back
}
return next
```

这个软件包适用于任意$\mathbb{F}_p$，因此它减去$t f_i$，其中$f_i$是$x^i$在$f$中的系数。在$\mathbb{F}_2$上，减法就是加法，且$-f_i = c_i$。

::: example ex:ffld-lfsr-four (所有长度为四的寄存器)
四次反馈多项式中满足$f(0) = 1$的有八个，即$x^4 + ax^3 + bx^2 + cx + 1$。从状态1出发的周期是$x$的阶（@fig:ffld-lfsr-period）。只有$x^4 + x + 1$和$x^4 + x^3 + 1$达到最大周期15。不可约的$x^4 + x^3 + x^2 + x + 1$周期为5，因为它整除$x^5 - 1$，如@pit:ffld-generator-words所示。其余的都是可约的。例如$x^4 + x^2 + 1 = (x^2 + x + 1)^2$的周期为6。
:::

::: figure fig:ffld-lfsr-period {fig=a5-ffld-lfsr-period width=0.95}
周期，即$x$模$f$的阶，针对八个反馈多项式$f = x^4 + ax^3 + bx^2 + cx + 1$，附带它们在$\mathbb{F}_2$上的因式分解。不可约的$x^4 + x + 1$和$x^4 + x^3 + 1$的周期为15。乘积$(x + 1)(x^3 + x^2 + 1)$和乘积$(x + 1)(x^3 + x + 1)$的周期为7。$(x^2 + x + 1)^2$和$(x + 1)^2(x^2 + x + 1)$的周期为6。不可约的$x^4 + x^3 + x^2 + x + 1$的周期为5，$(x + 1)^4$的周期为4。
:::

一个长度为64的寄存器，若选取适当的$f$，其周期为$2^{64} - 1$，且其输出比特在许多测试中看起来具有随机性。戈尔布姆的著作[@golomb1967]研究了这些序列。单独使用寄存器作为密码是不够的，因为$2n$个输出比特可通过线性代数确定$f$。但寄存器成本低廉，且广泛应用于许多协议的校验和与 scramble 模块中。

## AES的域

AES密码由Daemen和Rijmen设计[@daemen2002]，它处理对象是字节。一个字节$b_7b_6\dots b_0$代表下面的类$b_7x^7 + \dots + b_1x + b_0$：
$$ \mathbb{F}_{256} = \mathbb{F}_2[x]/(x^8 + x^4 + x^3 + x + 1) . $$
字节相加就是按位异或。要乘以$x$，把字节左移一位。若有位从最高位溢出，就加上$x^4 + x^3 + x + 1$，即十六进制的字节$\texttt{1B}$。于是乘积$ab$是在$b$中为1的那些位$k$所对应的移位$x^ka$之和。

::: algorithm alg:ffld-arith (AES域中的字节乘法)
1. $r \gets 0$
2. 当$b \neq 0$时：
3. | 若$b$的最后一位是1：$r \gets r + a$
4. | $a \gets xa$，方法是左移一位；若有位溢出，就与$\texttt{1B}$异或
5. | $b \gets$$b$右移一位
6. 返回 $r$
:::

```go file=examples/A5/gf/gf.go region=aesmul
for b != 0 {
    if b&1 == 1 {
        r ^= a // add a x^k when the bit k of b is 1
    }
    hi := a & 0x80
    a <<= 1 // a times x
    if hi != 0 {
        a ^= AESPoly & 0xFF // x^8 = x^4 + x^3 + x + 1
    }
    b >>= 1
}
```

AES标准给出了检验式$\texttt{57} \cdot \texttt{83} = \texttt{C1}$。非零字节的逆是$a^{254}$，因为由@prop:ffld-roots-xq可知$a^{255} = 1$。例如$\texttt{53}^{-1} = \texttt{CA}$。AES的替换步骤先取这个逆，再在$\mathbb{F}_2$上作用一个仿射映射。逆映射远非线性，这正是设置它的目的（@fig:ffld-aes）。

::: figure fig:ffld-aes {fig=a5-ffld-aes width=0.65}
$\mathbb{F}_{256}$的逆表，排成16×16的网格。第$h$行第$l$列的格子，按高半字节为$h$、低半字节为$l$的十六进制字节的逆来涂色，其中0映射到0。轮廓标出的格子是$\texttt{53}$，其逆为$\texttt{CA}$。涂色看不出规律。
:::

多项式$x^8 + x^4 + x^3 + x + 1$不可约，Rabin检验证实了这一点，但$x$不生成$\mathbb{F}_{256}^\times$：它的阶是51。元素$x + 1$，即字节$\texttt{03}$，是一个生成元，软件常用以$\texttt{03}$为底的对数表来乘法。

::: check chk:ffld-lfsr
1. 让$x^4 + x + 1$的寄存器从$1000$开始运行五步，检查状态是否为$x^5 = x^2 + x$。
2. $x^3 + x + 1$的寄存器周期是多少？$x^3 + x^2 + x + 1$的寄存器周期是多少？
3. 在AES的域中，计算$\texttt{02} \cdot \texttt{80}$和$\texttt{03} \cdot \texttt{03}$。
:::
