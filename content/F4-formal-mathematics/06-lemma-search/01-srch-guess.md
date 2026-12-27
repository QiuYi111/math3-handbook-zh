---
title: 猜一猜，试一试
---

最快的搜索就是好的猜测。第5.5节的命名约定能从一个命题生成名称，所以你可以写出一个名称，问Lean它是否存在，再根据回答改正。每次测试只要一秒。

## 一个猜测，先错后对

假设证明需要不等式$\ln x \le x - 1$，条件是$x > 0$，它是@prop:log-rules的第4部分。在Lean中，对数是`Real.log`，所以这个引理在命名空间`Real`中。结论是`Real.log x ≤ x - 1`，其中的词是`log`、`le`、`sub`和`one`。所以第一个猜测是`Real.log_le_sub_one`。

```text
#check Real.log_le_sub_one
```

```text
error: Unknown constant `Real.log_le_sub_one`
```

这个猜测漏掉了假设$0 < x$。在Lean中，`Real.log x`对每个实数$x$都有定义：当$x \ne 0$时，它等于$\ln |x|$；当$x = 0$时，它等于$0$。在$x = -1$处，左边是$0$，右边是$-2$，所以没有这个假设，不等式不成立。按命名约定，这个引理的名称末尾要加`_of_pos`。

```lean
#check Real.log_le_sub_one_of_pos
#check @Real.log_le_sub_one_of_pos
```

```text
Real.log_le_sub_one_of_pos {x : ℝ} (hx : 0 < x) : Real.log x ≤ x - 1
@Real.log_le_sub_one_of_pos : ∀ {x : ℝ}, 0 < x → Real.log x ≤ x - 1
```

第一种形式打印命题，并带上假设的名称。第二种形式带`@`，打印该常量及其所有参数的类型，包括花括号中的隐式参数`x`。当你需要手动给出隐式参数时，就要用第二种形式，例如`Real.log_le_sub_one_of_pos (x := 3) three_pos`。

## 名字属于家族

当一个名称存在时，附近的名称也常常存在，只差一个词。严格不等式$\ln x < x - 1$对$x > 0$和$x \ne 1$成立，名称也随之变化：用`lt`代替`le`，再多一个假设。

```lean
#check Real.log_lt_sub_one_of_pos
```

```text
Real.log_lt_sub_one_of_pos {x : ℝ} (hx1 : 0 < x) (hx2 : x ≠ 1) : Real.log x < x - 1
```

假设按命题的顺序出现，所以名称中有`_of_pos`，到此为止：第二个假设$x \ne 1$不在名称里。许多名称省略了从上下文就能看出的假设，正如第5.5节所说。所以一个失败的猜测可能除了末尾之外都是对的。试着去掉最后的`_of_`部分，再去掉加上它的版本。

## 编辑协助

编辑器还提供三种检查方式，每一种都比一条`#check`命令快。

- **自动补全**。输入名称的开头，例如`Real.log_le`，编辑器会列出包含这些字母的名称，并显示每个名称的类型。用上下箭头键浏览列表。列表来自文件的导入，所以只显示你能用的名称。
- **悬停。** 把鼠标放在文件中的一个名称上。会出现一个框，显示它的类型和文档字符串，即 Mathlib 作者写在它上方的注释。
- **转到定义。** 在名称上按 F12，或按住 Ctrl 点击它。编辑器会打开声明它的 Mathlib 文件，并定位到声明所在的行。旁边的引理往往就是你接下来要用的。

第三种检查还会告诉你模块。第5.2节的函数`F4.moduleOf`在文件中给出同样的回答：`Mathlib.Analysis.SpecialFunctions.Log.Basic`。文件`Mathlib/Analysis/SpecialFunctions/Log/Basic.lean`包含对数的基本事实。使用对数时，把它从头到尾读一遍很值得。

## 何时停止猜测

猜两三次就够，不要再多了。第四次猜测比`exact?`慢，后者会尝试库中的每一个名称。还要检查猜测的内容，而不只是它存在：变量的类型、假设，以及不等式的方向。每次都要阅读命题。

::: check chk:srch-guess
1. 猜一猜引理$e^{\ln x} = x$对$x > 0$的名称，再用`#check`检查它。
2. 手动给出`Real.log_le_sub_one_of_pos`的隐式参数，以证明$\ln 3 \le 2$，使用`(x := 3)`。
3. 猜测得到`Unknown constant`。写出接下来要尝试的两处修改。
:::
