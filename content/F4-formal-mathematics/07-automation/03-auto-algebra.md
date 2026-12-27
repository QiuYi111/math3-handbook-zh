---
title: 代数
---

手动展开$(a + b)^2$时，你会用到分配律、交换律和合并同类项。策略`ring`可以对交换环中的任何表达式完成这件事。本节讲它的工作原理，并介绍用于域、前提的线性组合以及群的策略。

## 环

```lean
example (a b : ℝ) : (a + b) ^ 2 = a ^ 2 + 2 * a * b + b ^ 2 := by ring
example (a b : ℝ) : (a + b) * (a - b) = a ^ 2 - b ^ 2 := by ring
example (a b : ℕ) : (a + b) ^ 3 = a ^ 3 + 3 * a ^ 2 * b + 3 * a * b ^ 2 + b ^ 3 := by ring
example {R : Type*} [CommRing R] (a b : R) : (a + b) ^ 2 = a ^ 2 + 2 * a * b + b ^ 2 := by ring
```

`ring`在每个交换环中都成立，也在每个交换半环（例如`ℕ`，其中没有减法）中成立。等式不成立时，`ring`会失败，并显示两边的标准形式：

```text
example (a b : ℝ) : (a + b) ^ 2 = a ^ 2 + b ^ 2 := by ring
Try this:
  [apply] ring_nf

  The `ring` tactic failed to close the goal. Use `ring_nf` to obtain a normal form.

  Note that `ring` works primarily in *commutative* rings. If you have a noncommutative ring, abelian group or module, consider using `noncomm_ring`, `abel` or `module` instead.
error: unsolved goals
a b : ℝ
⊢ a * b * 2 + a ^ 2 + b ^ 2 = a ^ 2 + b ^ 2
```

从左式可以看出右式缺少的项$2ab$。策略`ring_nf`把目标，或带有`ring_nf at h`的前提，化成这种标准形式，并保留在那里。

## 多项式的标准形式

每个由变量、整数、`+`、`-`、`*`以及常指数幂构成的表达式，都等于若干个单项式之和。单项式是一个系数乘以若干变量的乘积。用分配律展开每个乘积，按固定顺序排列每个单项式中的变量，再把相同单项式的系数相加。去掉系数为$0$的单项式，再按固定顺序排列各单项式。结果就是标准形式，@fig:auto-ring-normal展示了两个表达式的标准形式。

::: figure fig:auto-ring-normal {fig=f4-auto-ring-normal width=1.0}
两个表达式有相同的标准形式。每边都展开成单项式，单项式排好序，相同的单项式相加。两边都得到$a^2 + 2ab + b^2$，所以在每个交换环中它们都相等。
:::

::: proposition prop:auto-ring-normal-form (由标准形式判定相等) {lean="none: a statement about all commutative rings at once, proved with the polynomial ring"}
设$e_1$和$e_2$是由变量$x_1, \dots, x_n$、整数、加法、减法、乘法和常指数幂构成的表达式。那么，对所有变量的取值，在任意交换环中$e_1 = e_2$都成立，当且仅当$e_1$和$e_2$有相同的标准形式。
:::

::: proof
计算标准形式的每一步都用到了交换环的一条公理：分配律、结合律、交换律，或$0$和$1$的规则。所以，在每个交换环中，对所有变量的取值，每个表达式都等于它的标准形式。如果$e_1$和$e_2$的标准形式相同，那么在任意交换环中$e_1 = e_2$都成立。

对于逆命题，考虑整数系数多项式环$\mathbb{Z}[x_1, \dots, x_n]$，并给每个变量赋予它自身的值$x_i$。多项式是若干整数系数单项式的有限和，两个多项式相等当且仅当它们在每个单项式上的系数相同。正规形就是这样的和，按固定顺序书写。因此，如果$e_1$和$e_2$的正规形不同，则$e_1$和$e_2$是不同的多项式，且$e_1 = e_2$在此环中不成立。
:::

所以`ring`是交换环方程的判定过程（@def:auto-decision-procedure）。它计算两个正规形；当它们相等时，就构造出每一边都等于共同形式的证明。然后内核检查这个证明。正规形也说明了`ring`无法证明的内容：

- 在`ZMod 3`中，方程$a^3 = a$对所有$a$成立，但它并非在每个交换环中都成立，因此`ring`对其不成立。
- 在非交换环中，$(a + b)^2 = a^2 + ab + ba + b^2$成立，而`ring`不适用于这种交换形式。策略`noncomm_ring`可处理这类环。
- 在域中，`ring`几乎把$x^{-1}$当作一个新变量。它对$x \cdot x^{-1} = 1$不适用，因为这需要$x \ne 0$。

## 一个程序

程序`examples/F4/ringnf`计算整数上的正规形。单项式是其变量的有序列表，包含重复项，例如`a*a*b`对应$a^2 b$。多项式是将单项式映射到非零系数的函数。

::: algorithm alg:auto-ring-normal-form (多项式的正规形)
1. 给定一个表达式 $e$
2. 如果$e$是整数$c$，就返回多项式$\{1 \mapsto c\}$；如果$c = 0$，就返回空映射
3. 如果$e$是变量$x$，则返回$\{x \mapsto 1\}$
4. 如果$e = e_1 + e_2$，则对每个单项式，把$e_1$和$e_2$的形式在该单项式上的系数相加，并删去零项
5. 如果$e = e_1 \cdot e_2$，则对$e_1$的形式中的每一项$c_1 m_1$和$e_2$的形式中的每一项$c_2 m_2$
6. | 令$m$为$m_1$和$m_2$的变量排序后组成的列表
7. | 将$c_1 c_2$加到$m$的系数上，若结果为零则删除它
8. 如果$e = e_1^k$，则将$e_1$的形式自乘$k$次
9. 如果$e = -e_1$或$e = e_1 - e_2$，则根据需要把系数取相反数，再相加
:::

第 6 行是唯一用到交换律的地方：把乘积中的变量排序。在 Go 中：

```go file=examples/F4/ringnf/ringnf.go region=mul
// Mul returns p * q. The product of two monomials joins their lists of
// variables and sorts the result; this is where commutativity is used.
func Mul(p, q Poly) Poly {
    r := Poly{}
    for k1, c1 := range p {
        for k2, c2 := range q {
            var vs []string
            if k1 != "" {
                vs = append(vs, strings.Split(k1, "*")...)
            }
            if k2 != "" {
                vs = append(vs, strings.Split(k2, "*")...)
            }
            sort.Strings(vs)
            r.addTerm(Mono(vs).key(), new(big.Int).Mul(c1, c2))
        }
    }
    return r
}
```

方法`String`按次数排列单项式，因此容易比较形式。测试检查：$(a + b)(a - b) + b^2$得到`a^2`，$(a + b + c)^4$和$(c + b + a)^4$得到相同形式，$(a - b)^2$和$(b - a)^2 + 1$得到不同形式。$(a + b + c)^6$的形式有 28 个单项式，$a^2 b^2 c^2$的系数为 90，即从六个因子中选出两个贡献$a$、再从其余四个中选出两个贡献$b$的选法数目。

Mathlib 中的`ring`也是这样工作的。它的正规形是若干“原子”的幂的乘积之和，系数用数字表示；原子是指不是由环运算构成的子项。它同时为每一步生成证明。大小为$s$的形式所花的时间随$s$增长，第 7.6 节对此作了测量。

## 域

在域中，假设$x \ne 0$可以让你消去分母。策略`field_simp`会乘开它能证明非零的分母，留下一个不含除法的方程：

```lean
example (x : ℝ) (hx : x ≠ 0) : (x ^ 2 + x) / x = x + 1 := by field_simp
example (a b c d : ℝ) (hb : b ≠ 0) (hd : d ≠ 0) :
    a / b + c / d = (a * d + b * c) / (b * d) := by field_simp
```

这里`field_simp`自己就能完成目标。当它留下一个不含除法的方程时，在它后面写上`ring`。没有`hx`，`field_simp`无法消去$x$，于是留下目标`x * (x + 1) / x = x + 1`。

## 假设的线性组合

由$x + y = 3$和$x - y = 1$可得$x = 2$：将两式相加再除以2。策略`linear_combination`采用这种组合，并用`ring`验证其余部分：

```lean
example (x y : ℝ) (h1 : x + y = 3) (h2 : x - y = 1) : x = 2 := by
  linear_combination (h1 + h2) / 2
```

准确地说，当$e$是$a = b$的证明，并且$l - r - (a - b) = 0$由`ring`成立时，`linear_combination e`就证明了目标$l = r$。系数可以是任意表达式，不限于数字。由$xy = 1$和$x = 2$可得$y = 1/2$，其中第二个方程的系数为$y$：

```lean
example (x y : ℝ) (h : x * y = 1) (hx : x = 2) : y = 1 / 2 := by
  linear_combination (h - y * hx) / 2
```

这里$(xy - 1) - y(x - 2) = 2y - 1$，它的一半是$y - 1/2$。如果组合有误，`linear_combination`就会显示出`ring`无法完成的内容：

```text
example (x y : ℝ) (h1 : x + y = 3) (h2 : x - y = 1) : x = 2 := by
  linear_combination h1 + h2
error: ring failed, ring expressions not equal
x y : ℝ
h1 : x + y = 3
h2 : x - y = 1
⊢ 2 - x = 0
```

剩余部分是$x - 2 - (2x - 4) = 2 - x$，它不是$0$：系数必须是$1/2$。系数要手工求出，方法见 A1 第 2 章中的消元法，`ring`会检查这些系数。

## 群

策略`abel`用于证明交换加法群中的等式，策略`group`用于证明由群公理推出的等式：

```lean
example {G : Type*} [AddCommGroup G] (a b c : G) : a + b - (c + a) = b - c := by abel
example {G : Type*} [Group G] (a b : G) : a * b * b⁻¹ * a⁻¹ = 1 := by group
```

在非交换群中，$a b a^{-1} b^{-1} = 1$一般不成立，`group`会留下目标`a * b * a ^ (-1) * b ^ (-1) = 1`。这是对的：这个目标是 A3 的交换子，只有当$a$和$b$可交换时才等于$1$。

::: check chk:auto-algebra
1. `ring`能在`ZMod 2`中证明$(a + b)^2 = a^2 + 2ab + b^2$吗？它能证明那里的$(a + b)^2 = a^2 + b^2$吗？后者的确成立。
2. 求出用于由$2x + y = 3$和$x + y = 2$推导$x = 1$的`linear_combination`中的系数。
3. 为什么`field_simp`需要假设$x \ne 0$，而不能自己从目标中找到它？
:::
