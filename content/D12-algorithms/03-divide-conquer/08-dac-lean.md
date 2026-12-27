---
title: 在Lean中分而治之
---

## 递推关系与变换在Lean中的应用 {#sec:dac-lean-link link=F4}

本节将本章与F4联系起来，其余部分不依赖于此。Lean库中包含阿克拉-巴齐定理、复数域中的单位根、模$N$的整数变换以及拉格朗日插值。下面的代码片段编译为一个文件，其头部包含`import Mathlib`和`set_option autoImplicit false`。

## 阿克拉-巴齐定理

结构`AkraBazziRecurrence T g a b r`保存了函数`T`满足@def:dac-akra-bazzi-recurrence所需的条件。各部分用一个有限类型`α`编号，各次调用的规模为`r i n`，字段`h_rec`是当`n`较大时的递推关系`T n = (∑ i, a i * T (r i n)) + g n`。字段`dist_r_b`说明`r i n - b i * n`的增长比`n / (log n) ^ 2`慢，这使取底和取顶成为可能。

```lean
open Asymptotics Filter in
example {α : Type*} [Fintype α] [Nonempty α] {T : ℕ → ℝ} {g : ℝ → ℝ}
    {a b : α → ℝ} {r : α → ℕ → ℕ} (R : AkraBazziRecurrence T g a b r) :
    T =Θ[atTop] AkraBazziRecurrence.asympBound g a b :=
  R.isTheta_asympBound

example {T : ℕ → ℝ} {g : ℝ → ℝ} {r : Fin 2 → ℕ → ℕ}
    (R : AkraBazziRecurrence T g ![1, 1] ![1/3, 2/3] r) :
    AkraBazziRecurrence.p ![1, 1] ![1/3, 2/3] = 1 := by
  apply R.injective_sumCoeffsExp
  show ∑ i, _ * _ ^ AkraBazziRecurrence.p _ _ = ∑ i, _ * _ ^ (1 : ℝ)
  rw [R.sumCoeffsExp_p_eq_one]
  simp [Fin.sum_univ_two]
  norm_num

example : AkraBazziRecurrence.GrowsPolynomially (fun x => x) :=
  AkraBazziRecurrence.growsPolynomially_id
```

第一个例子是@thm:dac-akra-bazzi。界`asympBound g a b n`为$n^p + n^p \sum_{u < n} g(u)/u^{p+1}$，即用求和代替积分，其中`p a b`是指数。第二个例子对@ex:dac-third-recurrence的递推关系求出$p = 1$。库中证明了$p \mapsto \sum_i a_i b_i^p$是单射，而`sumCoeffsExp_p_eq_one`说明`p a b`处和为 1，因此只需$p = 1$处和为 1 即可。最后一个例子说明恒等函数具有多项式增长，按@def:dac-polynomial-growth的意义理解。

## 单位根、变换与插值

```lean
open Complex in
example (n : ℕ) (hn : 1 < n) :
    ∑ k ∈ Finset.range n, exp (2 * Real.pi * I / n) ^ k = 0 :=
  (isPrimitiveRoot_exp n (by omega)).geom_sum_eq_zero hn

open Complex in
example (m : ℕ) (hm : 0 < m) :
    IsPrimitiveRoot (exp (2 * Real.pi * I / (2 * m : ℕ)) ^ 2) m :=
  (isPrimitiveRoot_exp (2 * m) (by omega)).pow (by omega) rfl

open ZMod in
example (N : ℕ) [NeZero N] (Φ : ZMod N → ℂ) :
    𝓕 (𝓕 Φ) = fun j => (N : ℂ) • Φ (-j) :=
  dft_dft Φ

example (s : Finset ℕ) (v r : ℕ → ℚ) (hv : Set.InjOn v s) (i : ℕ)
    (hi : i ∈ s) : (Lagrange.interpolate s v r).eval (v i) = r i :=
  Lagrange.eval_interpolate_at_node r hv hi

example (s : Finset ℕ) (v r : ℕ → ℚ) (hv : Set.InjOn v s) :
    (Lagrange.interpolate s v r).degree < s.card :=
  Lagrange.degree_interpolate_lt r hv
```

`Complex.isPrimitiveRoot_exp`指出$e^{2\pi i/n}$是一个$n$次本原单位根，`IsPrimitiveRoot.geom_sum_eq_zero`给出了它各次幂之和，这正是@prop:dac-inverse-transform背后的依据。第二个例子是@lem:dac-halving。`ZMod.dft`（记作`𝓕`）把整除模$N$上的函数$\Phi$映射为$k \mapsto \sum_j e^{-2\pi i jk/N} \Phi(j)$。它的根是$\omega^{-1}$，即我们所用根的逆。`ZMod.dft_dft`说明两个变换复合得到$N \Phi(-j)$，这就是逆变换。最后两个例子是@prop:dac-interpolation的存在性部分：`Lagrange.interpolate s v r`在点`v i`处取值为`r i`，且次数小于点的个数。

## 计算量

库中不涉及算法需要多少次运算。我们可以用各自的递推关系来定义@thm:dac-karatsuba和@thm:dac-fft的计数，再求出它们：

```lean
/-- Digit products of Karatsuba's method on `2 ^ k` digits. -/
def karatsubaCount : ℕ → ℕ
  | 0 => 1
  | k + 1 => 3 * karatsubaCount k

theorem karatsubaCount_eq (k : ℕ) : karatsubaCount k = 3 ^ k := by
  induction k with
  | zero => rfl
  | succ k ih => rw [karatsubaCount, ih, pow_succ, mul_comm]

/-- Additions of the FFT on `2 ^ k` inputs. -/
def fftAdds : ℕ → ℕ
  | 0 => 0
  | k + 1 => 2 * fftAdds k + 2 ^ (k + 1)

theorem fftAdds_eq (k : ℕ) : fftAdds k = k * 2 ^ k := by
  induction k with
  | zero => rfl
  | succ k ih => rw [fftAdds, ih, pow_succ]; ring

#eval (List.range 8).map fun k => (4 ^ k, karatsubaCount k)
-- [(1, 1), (4, 3), (16, 9), (64, 27), (256, 81), (1024, 243), (4096, 729), (16384, 2187)]
#eval (List.range 8).map fftAdds
-- [0, 2, 8, 24, 64, 160, 384, 896]
```

第一个`#eval`对$n = 2^k$给出$n^2 = 4^k$和$3^k$，这是@fig:dac-karatsuba的两种计数。第二个给出$n \log_2 n$。定义`karatsubaCount`和`fftAdds`以及相应的两条定理都是新增的，不在库中。它们说明的是递推关系的计数，而不是程序的运算次数：要用 Lean 证明程序产生这些运算次数，需要代价模型，这属于新的工作。
