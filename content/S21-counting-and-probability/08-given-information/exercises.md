---
title: 练习
---

::: exercise exr:cnd-die {level=1}
掷一枚骰子，并得知点数大于3。求点数是（a）偶数、（b）六的概率。再求点数是偶数的条件下，点数大于3的概率。
:::

::: exercise exr:cnd-cards {level=1}
从一副52张牌中抽出一张牌。求（a）$P(\text{heart} \mid \text{red})$，（b）$P(\text{red} \mid \text{heart})$，（c）$P(\text{ace} \mid \text{not a face card})$，（d）$P(\text{face card} \mid \text{not an ace})$。
:::

::: exercise exr:cnd-numbers {level=1}
对两个事件，$P(A) = 0.6$，$P(B) = 0.5$和 $P(A \cap B) = 0.3$。求$P(A \mid B)$，$P(B \mid A)$，$P(A^{c} \mid B)$和 $P(A \mid B^{c})$。
:::

::: exercise exr:cnd-pets {level=1}
一个班有30名学生，其中15名女生，15名男生。女生中有8人养宠物，男生中有4人养宠物。为这个班制作一张表格。随机选一名学生。求$P(\text{pet} \mid \text{girl})$，$P(\text{girl} \mid \text{pet})$和 $P(\text{pet} \mid \text{boy})$。
:::

::: exercise exr:cnd-two-cards {level=1}
不放回地抽出两张牌。用乘法法则求概率：（a）两张都是红色，（b）两张都是黑桃，（c）第一张是红色，第二张是黑色。
:::

::: exercise exr:cnd-sum-ten {level=1}
掷两个骰子，一个红色，一个蓝色。求$P(\text{sum } 10 \mid \text{the red die shows } 6)$和 $P(\text{the red die shows } 6 \mid \text{sum } 10)$。
:::

::: exercise exr:cnd-firms {level=1}
一家商店从两家公司购买灯泡：70%来自公司1，30%来自公司2。公司1的灯泡中有1%是次品，公司2的灯泡中有4%是次品。画出树状图，并求这家商店的一个灯泡是次品的概率。
:::

::: exercise exr:cnd-boys {level=2}
一个家庭有两个孩子，四个家庭 BB、BG、GB 和 GG 的可能性相等。求两个都是男孩的概率，已知（a）至少有一个孩子是男孩，（b）较小的孩子是男孩。再求至少有一个孩子是女孩的条件下，一个男孩和一个女孩的概率。
:::

::: exercise exr:cnd-hearts-again {level=2}
抽出三张牌。求每次抽牌后把牌放回时，三张都是红桃的概率。再求不放回时，至少有一张红桃的概率。
:::

::: exercise exr:cnd-blue {level=2}
一个袋子里有4个红筹码和6个蓝筹码，不放回地抽出3个。用乘法法则求三个都是蓝色的概率，并按第七章的方法用计数来检验答案。再求恰好有一个红色筹码的概率。
:::

::: exercise exr:cnd-firm-back {level=2}
在@exr:cnd-firms中，商店的一个灯泡是次品。求它来自公司2的概率。将此结果与公司2销售的灯泡所占的30%进行比较。
:::

::: exercise exr:cnd-raise {level=2}
设 $P(A) > 0$ 和 $P(B) > 0$。证明若 $P(A \mid B) > P(A)$，则 $P(B \mid A) > P(B)$。用文字表述结果。
:::

::: exercise exr:cnd-subset {level=2}
设 $A \subseteq B$ 和 $P(B) > 0$。证明 $P(A \mid B) = \frac{P(A)}{P(B)}$，若 $P(A) > 0$，则 $P(B \mid A) = 1$。利用第一条规则求出点数为六的概率，已知该点数至少为五。
:::

::: exercise exr:cnd-product-even {level=2}
掷两个骰子，两个点数的乘积是偶数。求两个点数都是偶数的概率。
:::

::: exercise exr:cnd-simpson {level=3}
两所学校都教一门基础课程和一门高级课程。表中给出了通过的学生人数。在学校A，100人中有80人通过了基础课程，20人中有10人通过了高级课程。在学校B，20人中有17人通过了基础课程，100人中有60人通过了高级课程。证明学校B每门课程的通过率都更高，但学校A的总通过率更高。用全概率定律解释这一现象。
:::

::: exercise exr:cnd-three-cards {level=3}
帽子里有三张卡片。一张两面都是红色，一张两面都是白色，一张一面红色、一面白色。随机抽出一张卡片，随机一面朝上放在桌上。朝上的一面是红色。求另一面也是红色的概率。
:::

::: exercise exr:cnd-urn {level=3}
一个袋子里有$r$个红筹码和$b$个蓝筹码。取出一个筹码，将它放回袋子中，并加入$c$个同色的筹码。接着再取出一个筹码。证明第二个筹码是红色的概率为$\frac{r}{r + b}$，与第一个筹码相同。
:::

::: exercise exr:cnd-chain {level=4}
用对$n$的归纳法证明：对于满足$P(A_1 \cap \dots \cap A_{n-1}) > 0$的事件$A_1, \dots, A_n$，
$$ P(A_1 \cap \dots \cap A_n) = P(A_1) \cdot P(A_2 \mid A_1) \cdot P(A_3 \mid A_1 \cap A_2) \cdots P(A_n \mid A_1 \cap \dots \cap A_{n-1}). $$
用此规则求出一副洗好的牌中前五张没有A的概率，并用二项式系数检验答案。
:::

## 讨论

1. 大多数中彩票的人每周都买一张彩票。每周买彩票会使中奖更可能吗？写出这句话混淆的两个条件概率。
2. 一位有两个孩子的母亲说：“我的孩子中至少有一个是女孩。”另一位有两个孩子的母亲带着一个女孩走过，你不知道她是哪个孩子。这两条信息一样吗？两个孩子都是女孩的概率会不一样吗？
3. 保险公司对年轻司机收取更高的保费，因为给定驾驶员年龄的条件下，发生事故的概率更高。以年龄为条件是否公平？你愿意接受哪些条件？
4. 项目。和同学一起选择两个是或否的问题，例如“你有兄弟姐妹吗？”和“你步行上学吗？”。把答案填入一张表格。求出一个答案在另一个答案条件下的两个条件概率，并用文字说明每个概率的含义。
