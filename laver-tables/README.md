# 经典 Laver 表与有界 Wholeness 公理

**首行周期无界性、统一算术反射与逐阶巨大基数**

中文研究稿 · 2026 年 12 月 13 日 · 77 页

[阅读 PDF](https://raw.githubusercontent.com/Rogerhu12/math-preprints/main/laver-tables/lt-n-huge.pdf) · [单文件 TeX](https://raw.githubusercontent.com/Rogerhu12/math-preprints/main/laver-tables/lt-n-huge.tex) · [分节源码](source/) · [全部预印本](../)

本稿由 AI 系统生成，完整证明尚待独立专家核查。

## English summary

*Classical Laver tables and the bounded Wholeness Axiom* is an AI-generated research draft in Chinese. Its proofs await independent expert review.

Let $p_n$ be the least positive period of the first row of the classical Laver table with $2^n$ elements. Write $\mathrm{LT}$ for the assertion that these periods are unbounded. Let $T_{\mathrm H}$ extend ZFC by a separate axiom asserting the existence of an $n$-huge cardinal for each fixed positive integer $n$.

Theorem 26.1 (p. 64) claims that Peano arithmetic proves the equivalence of $\mathrm{LT}$ with uniform arithmetic $\Sigma^0_1$ reflection for $T_{\mathrm H}$, and likewise with uniform arithmetic $\Pi^0_2$ reflection. The draft also compares the arithmetic consequences of $T_{\mathrm H}$ and the bounded Wholeness Axiom over ZF, both with and without choice. Section 26 distinguishes the axiom scheme from a single internally quantified assertion.

Corollary 27.11 (p. 75) concerns the first index $q(k)$ at which $p_n$ reaches at least $2^k$. In $\mathrm{PA}+\mathrm{LT}$, the draft claims that $q(k)-1$ eventually exceeds $g(k)$ for every deterministic recursive program $g$ whose totality is provable in $T_{\mathrm H}$.

## 主张与范围

把 $2^n$ 阶经典 Laver 表的首行循环延拓，记最小正周期为 $p_n$。例如，第一阶的首行恒为 $2$，第二阶的首行为 $2,4,2,4$，所以 $p_1=1$、$p_2=2$。论文研究的算术命题为

$$
\mathrm{LT}\quad\equiv\quad\forall k\in\mathbb N\ \exists n\ge 1\ (p_n\ge 2^k).
$$

令 $T_{\mathrm H}$ 为 ZFC 加上逐阶巨大基数方案。对每个固定的正整数 $n$，方案各含一条“存在 $n$-巨大基数”的公理。按论文第 1 节的编码，定理 26.1 给出的主张为

$$
\mathsf{PA}\vdash
\mathrm{LT}\longleftrightarrow
\operatorname{RFN}^{\mathrm{arith}}_{\Sigma^0_1}(T_{\mathrm H})\longleftrightarrow
\operatorname{RFN}^{\mathrm{arith}}_{\Pi^0_2}(T_{\mathrm H}).
$$

这里需要保留**统一反射**与**逐阶方案**两个条件。第 26 节分别讨论普通一致性、统一反射，以及把所有阶合成一条内部全称公理时的差别。

## 阅读路线

| 位置 | 内容 |
| --- | --- |
| [第 1 页](source/front.tex) · [第 1 节](source/setup.tex) | 主定理、两条证明路线与反射的编码 |
| [第 3 节](source/upper.tex) · 第 6 页 | 从秩层嵌入得到首行周期的下界 |
| [定理 13.1](source/graph.tex) · 第 28 页 | 在辅助结构中记录有界的像关系 |
| [第 19 节](source/lower.tex#L240) · 第 45 页 | 从内部见证返回统一算术反射 |
| [定义 23.1](source/huge.tex#L9) · 第 51 页 | 用正规精细测度表述逐阶巨大基数方案 |
| [第 24 节](source/forcing.tex) · [第 25 节](source/lift.tex) | 局部选择强迫与有限临界列上的选择转移 |
| [定理 26.1](source/comparison.tex) · 第 64 页 | 算术可证性、等一致性与统一反射的比较 |
| [定理 27.1](source/growth.tex#L13) 与 [推论 27.11](source/growth.tex#L333) · 第 66、75 页 | 首次达到周期门槛的表级与可证全函数的增长比较 |

## 编译 / Build

使用带 XeLaTeX 和 Fandol 字体的完整 TeX Live。源码会优先使用已安装的 Noto Serif CJK SC 和 Noto Sans CJK SC。不同字体可能改变分页，上表页码对应仓库内的 PDF。

Use XeLaTeX with a full TeX Live installation. Run the following command three times for the standalone file, or use `main.tex` in the [source directory](source/) for the multi-file version.

```sh
xelatex -no-shell-escape -halt-on-error -interaction=nonstopmode lt-n-huge.tex
```
