---
title: Lean 中的数系
---

本节在Lean中构建自然数的一个副本，用递归定义它上面的加法，并证明@sec:nat-arithmetic的两条规则。然后介绍Mathlib如何存储有理数，并陈述和证明@prop:rationals-gap。如同@sec:cardinality-in-lean，你不运行Lean也能阅读本节。所有代码清单都用Lean 4和Mathlib检查过。

## 皮亚诺系统作为归纳类型

Lean有自己的自然数，即@sec:induction-in-lean的类型`ℕ`。为了看公理如何起作用，我们给这个类型取一个新名字并复制一份，并且不使用Lean已知的关于`ℕ`的任何信息：

```lean
inductive MyNat where
  | zero : MyNat
  | succ (n : MyNat) : MyNat
  deriving Repr
```

`inductive`说明`MyNat`的元素恰好是这两行构造出来的：`zero`，以及对每个元素`n`的`succ n`。所以这些元素是`zero`、`succ zero`、`succ (succ zero)`，等等。行`deriving Repr`让Lean打印这些元素。

带有起点`zero`和步骤`succ`的类型`MyNat`是一个皮亚诺系统（@def:peano-system），Lean从定义证明这三条公理。两个不同的构造子给出不同的元素，所以`succ n ≠ zero`：这是公理2。每个构造子都是单射，Lean把这个引理命名为`MyNat.succ.inj`：这是公理1。Lean还生成一个归纳原理`MyNat.rec`，策略`induction`使用它：这是公理3。在Lean中，这些公理不是假设的，而是随类型的定义一起给出的。

## 递归定义

递归定理（@thm:recursion-theorem）也已内置。一个定义在`MyNat`上的函数，可以用一行定义它在`zero`处的值，用另一行定义它在`succ n`处的值，且后者使用`n`处的值。下面是加法，其两条规则为@eq:nq-add：

```lean
namespace MyNat

def add : MyNat → MyNat → MyNat
  | m, zero => m
  | m, succ n => succ (add m n)

def toNat : MyNat → Nat
  | zero => 0
  | succ n => toNat n + 1

#eval add (succ (succ zero)) (succ zero)
-- MyNat.succ (MyNat.succ (MyNat.succ (MyNat.zero)))
#eval toNat (add (succ (succ zero)) (succ zero))   -- 3
```

行`namespace MyNat`把后续的名称放在`MyNat`之下，因此`add`的全名是`MyNat.add`，并且不会与Lean自带的加法冲突。函数`toNat`把`MyNat`中的一个元素变成普通数字，以便读出结果：$2 + 1 = 3$。Lean检查每次递归调用都在更小的参数上进行，这里是`n`而不是`succ n`。然后它把这两行变成一次对`MyNat.rec`的使用，后者起递归定理的作用。

## 归纳法证明

@eq:nq-add的规则由定义成立，所以Lean用`rfl`证明它们，它检查两边是否算出同一个结果。@lem:nq-add-left和@prop:nat-add-comm的规则需要归纳法：

```lean
theorem add_zero (m : MyNat) : add m zero = m := rfl

theorem add_succ (m n : MyNat) : add m (succ n) = succ (add m n) := rfl

theorem zero_add (n : MyNat) : add zero n = n := by
  induction n with
  | zero => rfl
  | succ k ih => rw [add_succ, ih]

theorem succ_add (m n : MyNat) : add (succ m) n = succ (add m n) := by
  induction n with
  | zero => rfl
  | succ k ih => rw [add_succ, ih, add_succ]

theorem add_comm (m n : MyNat) : add m n = add n m := by
  induction n with
  | zero => rw [add_zero, zero_add]
  | succ k ih => rw [add_succ, succ_add, ih]
```

每条证明都和正文中的证明一样。策略`induction n with`把目标拆成基础情形`zero`和步骤`succ k`，其中`ih`是关于`k`的归纳假设。策略`rw`用等式从左到右改写目标。在`zero_add`中，步骤的目标是`add zero (succ k) = succ k`。用`add_succ`改写后，目标变为`succ (add zero k) = succ k`；再用`ih : add zero k = k`改写后，目标变为`succ k = succ k`，`rw`会自行完成。在`add_comm`中，步骤依次使用@eq:nq-add、@lem:nq-add-left的第2部分和归纳假设，顺序与@prop:nat-add-comm的证明一致。

乘法同样如此，规则为@eq:nq-mul：

```lean
def mul : MyNat → MyNat → MyNat
  | _, zero => zero
  | m, succ n => add (mul m n) m

theorem zero_mul (n : MyNat) : mul zero n = zero := by
  induction n with
  | zero => rfl
  | succ k ih =>
    show add (mul zero k) zero = zero
    rw [ih]
    rfl

end MyNat
```

行`show`把目标写成`mul`的定义所给出的形式，使`ih`的改写能找到`mul zero k`。练习接着涉及结合律、规则$s(m) \cdot n = mn + n$和消去律。自然数游戏用这种方式逐关证明@sec:nat-arithmetic的所有规则[@buzzard2023]。

## Mathlib 中的有理数

Mathlib 不把 `ℚ` 建成商集，而是采用@prop:nq-lowest-terms：一个有理数是一个结构，包含分子`num : ℤ`、分母`den : ℕ`、一个`den ≠ 0`的证明，以及一个`num`和`den`没有公因子的证明。每一类@def:rat-pair的数对恰好有一个这样的代表，所以这两种描述给出相同的数。约分形式使相等性容易检验：两个有理数相等，当且仅当它们的分子和分母分别相等。代价是每个运算都必须约分它的结果：

```lean
#eval (1 : ℚ) / 3 + 1 / 6      -- 1 / 2
#eval ((6 : ℚ) / 8).num        -- 3
#eval ((6 : ℚ) / 8).den        -- 4

example : (2 : ℚ) / 4 = 1 / 2 := by norm_num
```

策略`norm_num`用数字进行计算并证明等式。Mathlib 确实把实数建成一个商：一个实数就是有理数柯西序列的一个类，如@sec:reals-preview所述。

## Lean 的差距

这里是Lean中的@prop:rationals-gap。陈述`IsLUB S b`表示`b`是集合`S`的最小上界。第一个定理是@thm:no-rational-square-two，取自Mathlib的`irrational_sqrt_two`。

```lean
theorem no_rat_sq_two (q : ℚ) : q * q ≠ 2 := by
  intro h
  apply irrational_sqrt_two
  refine ⟨|q|, ?_⟩
  have h2 : (q : ℝ) * q = 2 := by exact_mod_cast h
  rw [Rat.cast_abs, ← Real.sqrt_mul_self_eq_abs, h2]

theorem rationals_gap : ¬ ∃ b : ℚ, IsLUB {q : ℚ | q * q < 2} b := by
  rintro ⟨b, hub, hlub⟩
  have h1 : (1 : ℚ) ≤ b := hub (show (1 : ℚ) * 1 < 2 by norm_num)
  have hb : 0 < b := by linarith
  rcases lt_trichotomy (b * b) 2 with h | h | h
  · -- b is in the set, and 4b/(b^2+2) is a larger element
    have hd : 0 < b * b + 2 := by positivity
    have hp : 4 * b / (b * b + 2) * (4 * b / (b * b + 2)) < 2 := by
      rw [div_mul_div_comm, div_lt_iff₀ (by positivity)]
      nlinarith [mul_pos (sub_pos.mpr h) (sub_pos.mpr h)]
    have hle := hub hp
    rw [div_le_iff₀ hd] at hle
    nlinarith [mul_pos hb (sub_pos.mpr h)]
  · exact no_rat_sq_two b h
  · -- (b^2+2)/(2b) is a smaller upper bound
    have hc0 : 0 < (b * b + 2) / (2 * b) := by positivity
    have hc2 : 2 < (b * b + 2) / (2 * b) * ((b * b + 2) / (2 * b)) := by
      rw [div_mul_div_comm, lt_div_iff₀ (by positivity)]
      nlinarith [mul_pos (sub_pos.mpr h) (sub_pos.mpr h)]
    have hc : (b * b + 2) / (2 * b) ∈ upperBounds {q : ℚ | q * q < 2} := by
      intro q hq
      simp only [Set.mem_ofPred_eq] at hq
      by_contra hqc
      push Not at hqc
      have := mul_lt_mul'' hqc hqc hc0.le hc0.le
      linarith
    have hbc := hlub hc
    rw [le_div_iff₀ (by positivity)] at hbc
    nlinarith
```

证明`no_rat_sq_two`把满足$q^2 = 2$的有理数$q$转化为“$\sqrt2 = \lvert q \rvert$是有理数”这一陈述，而Mathlib驳斥了这一陈述。证明`rationals_gap`与正文的证明相同。它假设有一个最小上界`b`，其中`hub`表示`b`是上界，`hlub`表示它是最小上界。因为$1$在集合中，所以$b \geq 1 > 0$。策略`rcases lt_trichotomy`把它分成三种情形：$b^2 < 2$、$b^2 = 2$和$b^2 > 2$。

- 若$b^2 < 2$，则第2部分的数$\frac{4b}{b^2 + 2}$在集合中，因此它至多为$b$，而`nlinarith`会与$b^2 < 2$找到矛盾。
- 情形$b^2 = 2$由`no_rat_sq_two`排除。
- 若$b^2 > 2$，则第3部分的数$c = N(b) = \frac{b^2 + 2}{2b}$是上界，所以由`hlub`得$b \leq c$，而`nlinarith`会与$c < b$找到矛盾。

策略`positivity`、`linarith`和`nlinarith`证明代数的各个步骤：`positivity`说明一个表达式为正，`linarith`合并线性不等式，`nlinarith`还会把假设相乘。引理`div_lt_iff₀`及其相关引理用来清除分母。正文用@eq:nq-newton手算的工作，由这些策略通过搜索完成。

::: check chk:nq-lean
1. 引理`MyNat.succ.inj`表达了三个皮亚诺公理中的哪一个？
2. 在证明`succ_add`中，步骤`succ k`第一次重写之前的目标是什么？
3. `#eval ((10 : ℚ) / (-4)).den`打印什么，以及为何不是$-4$？
:::
