---
title: Lean 会检查什么
---

当Lean接受一个证明时，其中每一步都依据逻辑规则、定义和公理进行推导。没有步骤被跳过，也没有任何情况被遗漏。这远超读者手动检查的能力。但Lean会检查你所写出的命题的证明过程，而不会验证该命题是否表达出你本意的内容。本节将说明Lean会检查什么，以及四种正确证明却得出错误结论的情形。

## 证明背后的公理

命令`#print axioms`会列出定理所用的公理，包括它的证明所用到的所有引理。下面把它用于`exists_prime_gt`，也就是@exr:pc-lean-euclid的定理：对每个$n$，都存在素数$p$，使得$n < p$。完整的证明见第9章的习题解答。

```lean
#print axioms exists_prime_gt
```

```text
'exists_prime_gt' depends on axioms: [propext, Classical.choice, Quot.sound]
```

这三个是 Mathlib 的标准公理。公理`propext`说明等价的命题相等，`Classical.choice`是选择公理，`Quot.sound`是商集的规则，第六章从等价类出发构建了商集。Mathlib 到处都用这三个公理，只用这三个公理的证明就是完整的。

使用了`sorry`的证明是不完整的。Lean 会接受这个文件，但会给出警告，而`#print axioms`会显示缺口：

```lean
theorem bad_sorry (n : ℕ) : n * n = n + n := by sorry
#print axioms bad_sorry
```

```text
'bad_sorry' depends on axioms: [sorryAx]
```

公理`sorryAx`能证明任何命题，连假命题也能证明：当$n = 1$时，上面这个命题是假的。所以检查一个 Lean 证明时，首先要确认它没有`sorry`，也没有关于它的警告。

## 陈述比名字说得少的定理

定理的名字只是一个名字。Lean 不会去读它。

```lean
theorem infinitely_many_primes : ∃ p : ℕ, p.Prime := ⟨2, Nat.prime_two⟩
```

Lean 接受这个，因为 2 是一个素数。但这个陈述只说明存在一个素数。要陈述素数有无穷多个，必须说明：对每个$n$，都有一个比$n$大的素数（如`exists_prime_gt`所做的那样），或者说素数集合是无限的。@fig:statement-intent把这两种陈述并排放在一起。

::: figure fig:statement-intent {fig=f1-statement-intent width=1.0}
Lean 都接受的两个陈述。（a）名为`infinitely_many_primes`的定理只陈述了$\exists p$，$p$是素数，而素数 2 就是证明。（b）定理`exists_prime_gt`陈述了$\forall n \; \exists p$，$n < p$，并且$p$是素数。只有（b）说了素数有无穷多个。
:::

## 无法成立的假设

一个假设矛盾的定理可以推出任何结论。

```lean
theorem odd_bad (n : ℕ) (h1 : n < 3) (h2 : 5 < n) : n = 100 := by
  omega
```

没有自然数既小于3又大于5，因此该定理对每个$n$成立，正如“若$P$则$Q$”在$P$为假时成立（第一章）。这样的定理是正确的但无用的。错误常常不太明显，例如一个假设`0 < x`与`x < 0`隐藏在定义之中。当一个难命题的证明显得异常简短时，应检查其前提是否可能成立，可通过给出满足所有前提的例子来验证。

## 与纸笔计算不同的运算

在 Lean 中，每个函数对所有输入都有定义。所以，当纸笔计算说“无定义”时，$\mathbb{N}$上的减法和除法也必须给出某个值。

```lean
#eval (2 : ℕ) - 5      -- 0
#eval (7 : ℕ) / 2      -- 3
#eval (1 : ℚ) / 0      -- 0
```

$\mathbb{N}$上的减法在 0 处停止，$\mathbb{N}$上的除法舍去余数，除以 0 得到 0。这些都是定义，不是错误，它们让许多引理更容易表述。但一个陈述可能在 Lean 中为真而在纸笔计算中为假，也可能反过来。例如，`a - b + b = a`在$\mathbb{N}$中当$a = 2$和$b = 5$时为假，而在加上假设`b ≤ a`后为真：

```lean
theorem sub_add_cancel' (a b : ℕ) (h : b ≤ a) : a - b + b = a := by
  omega
```

当一个命题包含减法或除法时，需检查纸张是否允许这些操作。

## 与本意不同的定义

一个定义可能像陈述一样出错。下面是一个质数的定义，它照搬了“它唯一的因数是 1 和它本身”这句话：

```lean
def MyPrime (p : ℕ) : Prop := ∀ d, d ∣ p → d = 1 ∨ d = p

example : MyPrime 1 := by
  intro d hd
  left
  exact Nat.dvd_one.mp hd
```

数 1 满足这个定义，但 1 不是质数。这句话漏掉了条件$p \geq 2$：质数是自然数$p \geq 2$，它唯一的正因数是 1 和$p$（@def:prime）。关于`MyPrime`的每个定理，现在都变成了关于另一组数的定理。检验一个定义的方法，是证明它与 Mathlib 的定义一致，或者在小例子上检查它：0、1、2、4。

::: check chk:lp-checks
1. `∀ n : ℕ, n - 1 < n`在Lean中是否成立？如果不成立，请给出反例，并修正该命题。
2. 在 Lean 中写一个带名字的陈述，Lean 能立刻证明它，而且它说得比名字少。
3. `MyPrime`接受哪个不是质数的数？0被接受吗？
:::
