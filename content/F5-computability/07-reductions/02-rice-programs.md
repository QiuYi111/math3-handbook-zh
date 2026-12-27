---
title: 关于程序的问题
---

编译器如果能测试一个程序是否对每个输入都停机，或两个程序是否计算同一函数，就会受益。本节说明这两种测试都不存在。两个证明用的是同一族程序。

设$P_c$为两输入程序：在输入$(e, y)$时，它运行$\Phi(e, e)$，然后输出$0$。设$g(e) = s^1_1(c, e)$。那么$P_{g(e)}$在输入$y$时运行$P_e$作用于$e$，忽略其返回值，并输出$0$。所以
$$ \varphi_{g(e)}(y) \simeq \begin{cases} 0 & \text{if } e \in K, \\ \text{undefined} & \text{if } e \notin K, \end{cases} $$ {#eq:rice-g}
对每个$y$都成立。函数$g$是原始递归的且是单射（@thm:halt-smn，@exr:halt-smn-length）。它把“$P_e$在一个输入上是否停机”的问题，变成“$P_{g(e)}$是否对所有输入都停机，或是否对某个输入停机”的问题。

::: proposition prop:rice-totality (全函数性是?)
集合$\mathrm{Tot} = \{ e : \varphi_e \text{ is total} \}$满足$K \le_1 \mathrm{Tot}$。所以$\mathrm{Tot}$是不可判定的。
:::

::: proof
由@eq:rice-g，$\varphi_{g(e)}$在$e \in K$时是全函数，在$e \notin K$时处处无定义。因此$e \in K \iff g(e) \in \mathrm{Tot}$，且$g$是一个一一归约。@prop:rice-down和@thm:halt-halting完成了证明。
:::

::: lean prop:rice-totality
:::

这回答了@exr:halt-total-set。第八章表明$\mathrm{Tot}$比$K$更难：不存在从$\mathrm{Tot}$到$K$的归约。

::: proposition prop:rice-equivalence (等价是不可判定的)
计算同一单变量函数的程序数对集合$\mathrm{Eq} = \{ \pi(a, b) : \varphi_a = \varphi_b \}$满足$K \le_1 \mathrm{Eq}$。因此$\mathrm{Eq}$是不可判定的。
:::

::: proof
空程序$P_0$立即停机于$R_0 = 0$，所以$\varphi_0$是常函数$0$。由@eq:rice-g，$\varphi_{g(e)} = \varphi_0$当且仅当$e \in K$。因此$e \mapsto \pi(g(e), 0)$把$K$归约到$\mathrm{Eq}$，且它是单射的，因为$g$和$\pi$都是单射。
:::

::: lean prop:rice-equivalence
:::

这个证明中的程序$P_0$是平凡的，因此就连“这个程序是否计算常函数$0$？”这样的测试也不存在。等价性测试只要把一个参数固定为$0$，就能回答这个问题。

同一个$g$还能判定更多问题。由@eq:rice-g，$e \in K$当且仅当$P_{g(e)}$在$0$上停机，当且仅当$W_{g(e)}$非空，当且仅当$\varphi_{g(e)}$是常函数$0$。所以$g$是从$K$到下面每个集合的一一归约：
$$ \{ e : \varphi_e(0) \downarrow \}, \qquad \{ e : W_e \neq \emptyset \}, \qquad \{ e : \varphi_e = \varphi_0 \} $$
而它们都不是可判定的。第一个是@exr:halt-zero-input。对于在任何输入上都不停机的程序集合$E = \{ e : W_e = \emptyset \}$，$g$给出$e \in K \iff g(e) \notin E$，所以$K \le_1 \mathbb{N} \setminus E$，且$E$也不可判定。

每个证明都有相同的形式：一个程序等待$P_e$在$e$上的计算，然后按所问性质的不同，表现出两种不同的行为。下一节把这一模式归结为一个定理。

::: check chk:rice-programs
1. 利用$g$，写出从$K$到$\{ e : \varphi_e(7) = 0 \}$的一个一一归约。
2. 集合$\{ e : P_e \text{ has at most } 10 \text{ instructions} \}$是可判定的吗？
3. @prop:rice-equivalence 的证明是否也表明 $\{ \pi(a, b) : W_a = W_b \}$ 是不可判定的？
:::
