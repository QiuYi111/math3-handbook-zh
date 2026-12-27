---
title: 哥德尔的 System T
---

第二章以在简单类型λ演算中加入自然数和递归器结束（@sec:stlc-expressive）。哥德尔在1958年用它来解释算术[@godel1958]。其递归器是@sec:indt-recursor方案中自然数 ℕ 的情形，其动机不依赖于该数本身。

::: definition def:indt-system-t (系统 T)
**系统T** 的类型由 $\mathbb{N}$ 和 $A \to B$ 组成，其中 $A$ 和 $B$ 是类型。它的项是以 Church 风格写出的简单类型 λ-演算的项，再加上常量 $0$ 和 $S$，以及对每个类型 $A$ 都有一个递归器 $R_A$。新增的规则是
$$ \frac{}{\Gamma \vdash 0 : \mathbb{N}} \qquad \frac{\Gamma \vdash n : \mathbb{N}}{\Gamma \vdash S\,n : \mathbb{N}} \qquad \frac{\Gamma \vdash a : A \quad \Gamma \vdash g : \mathbb{N} \to A \to A \quad \Gamma \vdash n : \mathbb{N}}{\Gamma \vdash R_A\,a\,g\,n : A} $$
常量 $S$ 和 $R_A$ 总是连同它们的全部参数一起写出。除 β 步外，递归器还有两个规则步骤：
$$ R_A\,a\,g\,0 \to a, \qquad R_A\,a\,g\,(S\,n) \to g\,n\,(R_A\,a\,g\,n). $$
数字$\underline{k}$是$S(S(\cdots(S\,0)))$，由$k$个符号$S$组成。
:::

::: lean def:indt-system-t
:::

递归器在每一类型上都是原始递归。对一个数，它每遇到一个 $S$ 就展开一次，结果是把 $g$ 应用相应的次数（@fig:indt-system-t）。前驱函数是 $\mathit{pred} = \lambda n{:}\mathbb{N}.R_{\mathbb{N}}\,0\,(\lambda k{:}\mathbb{N}.\lambda r{:}\mathbb{N}.k)\,n$，加法和乘法是 @exr:indt-add-mul。类型 $\mathbb{N} \to \mathbb{N}$ 上的递归器定义了阿克曼函数，它不是原始递归的，因为第 $m + 1$ 行是第 $m$ 行的迭代：
$$ \mathit{ack} = \lambda m{:}\mathbb{N}.R_{\mathbb{N} \to \mathbb{N}}\,(\lambda n{:}\mathbb{N}.S\,n)\,(\lambda k{:}\mathbb{N}.\lambda f{:}\mathbb{N} \to \mathbb{N}.\lambda n{:}\mathbb{N}.R_{\mathbb{N}}\,(f\,\underline{1})\,(\lambda j{:}\mathbb{N}.\lambda r{:}\mathbb{N}.f\,r)\,n)\,m. $$

::: figure fig:indt-system-t {fig=f7-indt-system-t width=1.0}
系统 T 的递归器作用于数字 3 的情形，其中 $a$ 和 $g$ 是自由变量。有三步各自从 $R$ 的参数中删去一个 $S$，并添上一个 $g$，第四步把 $R\,a\,g\,\underline{0}$ 替换为 $a$，得到 $g\,\underline{2}\,(g\,\underline{1}\,(g\,\underline{0}\,a))$，正如 `ExampleNormalize` 所打印的。
:::

`examples/F7/indt`的求值器读取这些项，检查它们的类型并进行化简。其在根节点的步骤就是该演算的定义：

```go file=examples/F7/indt/systemt.go region=indt-system-t
// Contract does the step at the root of m, if m is a redex, and names it.
func Contract(m *Term) (*Term, string, bool) {
    switch {
    case m.Kind == TApp && m.M.Kind == TLam: // (λx:A.b) n → b[x := n]
        return subst(m.M.Name, m.N, m.M.M), "β", true
    case m.Kind == TRec && m.K.Kind == TZero: // R a g 0 → a
        return m.M, "ι", true
    case m.Kind == TRec && m.K.Kind == TSucc: // R a g (S n) → g n (R a g n)
        n := m.K.M
        r := &Term{Kind: TRec, M: m.M, N: m.N, K: n}
        return &Term{Kind: TApp, M: &Term{Kind: TApp, M: m.N, N: n}, N: r}, "ι", true
    }
    return nil, "", false
}
```

`Step`若存在，则在根处约化红项；否则在$R_A\,a\,g\,n$中首先在$n$内进行。`ExampleNormalize_counts`给出每个项的类型、值及步骤：

```text
pred 3   : N = 2     3 β   1 ι
ack 2 2  : N = 7    47 β  31 ι
ack 3 1  : N = 13  176 β 117 ι
```

在 Lean 中，递归器 $R_A$ 就是 `Nat.rec`，取动机 `fun _ => A`，内核以此进行计算：

```lean
def predT (n : Nat) : Nat := Nat.rec (motive := fun _ => Nat) 0 (fun k _ => k) n
def ackT (m : Nat) : Nat → Nat :=
  Nat.rec (motive := fun _ => Nat → Nat) (fun n => n + 1)
    (fun _ f n => Nat.rec (motive := fun _ => Nat) (f 1) (fun _ r => f r) n) m
example : predT 3 = 2 := rfl
example : ackT 2 2 = 7 := rfl
```

## 归一化

泰特为这一演算引入了他在第二章中提出的方法 [@tait1967]。证明还需要一个关于递归器的新事实，而 @thm:stlc-tait 的其余证明保持不变。

::: theorem thm:indt-system-t-sn (系统T的强归约性) {lean="none: the proof by reducibility for the recursor of System T is long"}
系统T中的每一个类型项都是强归约的。
:::

::: proof
取 $\mathrm{Red}_{\mathbb{N}} = \mathrm{SN}$ 和 $\mathrm{Red}_{A \to B}$ 如 @def:stlc-reducible 中所述，把不是抽象、也不是 $0$ 或 $S\,n$ 的项称为中性项。中性项作用于一个参数不会产生新的可归约项，因为 $R_A$ 总是带有全部三个参数，所以 CR1 至 CR3 成立，证明见 @prop:stlc-reducible-sn。

项 $n \in \mathrm{SN}$ 只有有限多个可归约项，这一点由 König 引理得到，因为它的归约树是有限分支的，且没有无穷路径。设 $\ell(n)$ 为 $n$ 的任一可归约项开头处符号 $S$ 的最大个数。若 $n \to n'$，则 $\ell(n') \le \ell(n)$，且 $\ell(m) < \ell(S\,m)$。

新的事实是：$R_A\,a\,g\,n \in \mathrm{Red}_A$，对 $a \in \mathrm{Red}_A$、$g \in \mathrm{Red}_{\mathbb{N} \to A \to A}$ 和 $n \in \mathrm{SN}$ 成立。对二元组 $(\ell(n), \nu(a) + \nu(g) + \nu(n))$ 按字典序作归纳，其中 $\nu(M)$ 是 $M$ 的最长归约的长度，如第二章那样。该项是中性项，所以由 CR3，只需每个一步可归约项都属于 $\mathrm{Red}_A$。在 $a$、$g$ 或 $n$ 内部走一步时，由 CR2 它们仍保持可归约，且不增大 $\ell(n)$，并使总和减小。若 $n = 0$，则在根处的一步得到 $a \in \mathrm{Red}_A$。若 $n = S\,m$，则得到 $g\,m\,(R_A\,a\,g\,m)$。这里 $m \in \mathrm{SN}$ 且 $\ell(m) < \ell(n)$，因此根据归纳假设 $R_A\,a\,g\,m \in \mathrm{Red}_A$，再根据箭头类型上 $\mathrm{Red}$ 的定义得 $g\,m\,(R_A\,a\,g\,m) \in \mathrm{Red}_A$。这一情形需要第一个分量，因为 $\nu(m) = \nu(S\,m)$。

由 @thm:stlc-tait 的证明可知，对类型为 $M : A$ 且可归约的 $\vec{N}$，有 $M[\vec{x} := \vec{N}] \in \mathrm{Red}_A$，其中新增的三种情形 $0$、$S\,n$ 和 $R_A\,a\,g\,n$ 由上述事实以及 $0, S\,n \in \mathrm{SN}$ 在 $n \in \mathrm{SN}$ 下的情形给出。于是由 CR1 结合 $\vec{N} = \vec{x}$ 即得定理。
:::

相同的论证见 @exr:stlc-tait1967。该证明对每种类型对应的集合公式进行归纳，即 $\mathrm{Red}_A$，而没有一个一阶算术的归纳法能覆盖所有类型。系统 T 定义的函数与此成本相匹配。

::: theorem thm:indt-system-t-pa (哥德尔) {lean="none: the statement needs Peano arithmetic and provable totality, which are not defined in Lean"}
函数 $f : \mathbb{N}^k \to \mathbb{N}$ 可由系统 T 中类型为 $\mathbb{N} \to \cdots \to \mathbb{N} \to \mathbb{N}$ 的闭项定义，当且仅当它在皮亚诺算术中可证是全的。也就是说，有一个 $\Sigma_1$ 公式 $\varphi(\vec{x}, y)$ 定义它的图像，使得皮亚诺算术证明 $\forall \vec{x}\,\exists y\,\varphi(\vec{x}, y)$。
:::

该定理给出时未加证明@godel1958；@girard1989。其中一个方向是哥德尔的辩证法解释，它把 $\forall \vec{x}\,\exists y\,\varphi$ 的证明转换成一个计算 $y$ 的项。另一个方向则分别对每个项的形式化其归一化。对类型 $\mathbb{N} \to \mathbb{N}$ 的每个闭项，在其自身编号上求值的函数是全的，但不能由任何项来定义，理由同 @sec:stlc-expressive 中的对角线论证。因此皮亚诺算术不能证明它是全的。第六章对系统 F 和二阶算术发现了同样的模式。
