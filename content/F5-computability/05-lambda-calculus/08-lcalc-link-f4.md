---
title: 链接：Lean 中的类型项
---

## 带类型的λ项 {#sec:lcalc-typed-link link=F4}

本节将本章与F4中的类型项联系起来（@def:typ-typed-term）。Lean 中的项`fun x => x + 1`是一个λ抽象，即$\lambda x.\, x + 1$；将它作用于`3`并进行计算，就是一个β步。Lean 的定义等价（@def:typ-definitional-equality）包含β转换，因此`rfl`能证明$(\lambda x.\, M) N = M[N/x]$。

区别在于类型。每个 Lean 项都有一个类型，函数的类型是函数类型$\alpha \to \beta$，用来指明它接受哪些参数。项$\lambda x.\, x x$没有类型：若$x \colon \alpha$，则$x x$也需要$x \colon \alpha \to \beta$，而不存在等于$\alpha \to \beta$的类型$\alpha$。正如 F7 所证明的，简单类型项总能归约到正规形式，因此它们无法定义所有部分递归函数。

Church 数保留类型。数$c_n$接受一个函数$f \colon \alpha \to \alpha$和一个起始值$x \colon \alpha$，所以它的类型是$(\alpha \to \alpha) \to \alpha \to \alpha$；$\mathsf{succ}$和$\mathsf{add}$在@eq:lcalc-arith中的项都带类型：

```lean
def Church (α : Type) := (α → α) → α → α

variable {α : Type}

def Church.add (m n : Church α) : Church α := fun f x => m f (n f x)

def two : Church α := fun f x => f (f x)
def three : Church α := fun f x => f (f (f x))
def five : Church α := fun f x => f (f (f (f (f x))))

example : Church.add (two : Church α) three = five := rfl
```

内核将两边都归约到$\lambda f x.\, f^5 x$。Lean 的递归来自递归器（recursor）和良基递归，而非不动点，并且它把标记为`partial`的程序排除在证明之外。

带$\mathsf{mult}$的数，以及证明$m + n$的数等于$m$与$n$两数之和的证明，见@exr:lcalc-lean。
