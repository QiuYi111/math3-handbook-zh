---
title: 写出余数
---

本把14颗草莓按每4颗装一袋。他装满3袋，还剩2颗，如图@fig:rem-bags。我们写作：

$$14 \div 4 = 3 \text{ r } 2$$

大声读：“14除以4等于3，余2”。字母 r 是“余数”的简写。

::: figure fig:rem-bags {fig=s3-rem-bags width=0.8}
14颗草莓按每4颗一袋：3个满袋，剩下2颗。$14 \div 4 = 3 \text{ r } 2$。
:::

::: proposition prop:rem-check (用乘法和加法检查)
当$14 \div 4 = 3 \text{ r } 2$时，那么$3 \times 4 + 2 = 14$。满组和余数合在一起，就是一开始的那个数。
:::

::: proof (为什么这样算是对的)
3个满袋里有$3 \times 4 = 12$颗草莓。剩下的2颗没有装进袋子。所以草莓一共是$12 + 2 = 14$颗。
:::

::: example ex:rem-pencils-in-packs (铅笔装盒)
一家商店有23支铅笔，每5支装一盒。$4 \times 5 = 20$，再加上3支就是23支。所以$23 \div 5 = 4 \text{ r } 3$：4盒，还剩3支。检查：$4 \times 5 + 3 = 23$。
:::

::: pitfall pit:rem-forget-the-rest (别忘了剩下的)
小金写的是$14 \div 4 = 3$。但是$3 \times 4 = 12$，不是14。她的答案里少了2颗草莓。应该写$14 \div 4 = 3 \text{ r } 2$。
:::

::: check chk:rem-write
1. 大声读：$17 \div 5 = 3 \text{ r } 2$。
2. 为9只袜子每2只配成一双，写出一个除法算式。
3. 用乘法和加法检查$26 \div 4 = 6 \text{ r } 2$。
:::
