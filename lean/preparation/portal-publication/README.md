# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Large-product coefficient of the full Cauchy Bloch crossover profile

## Original statement

    Determine the first correction to the limiting full trace-norm profile as the product tends to infinity. Starting from the exact Bloch symbol, prove
    $$\Phi(c)-\frac4\pi=\frac{4\log^2(c/4)}{\pi c}
         +O\!\left(\frac{\log c}{c}\right)\qquad(c\to\infty).$$

## Source or original work

    loning, Trureturing Books, issue 10021, 2026. Opening paragraph and second checklist item, integrate the exact-cell law and find the large-product coefficient and error order.

## Definitions and assumptions

    Use complex Lebesgue $L^2(0,b)$ for $b>0$. Write $e_\xi(x)=e^{i\xi x}$ and let $e_\xi\otimes e_\xi$ act by $f\mapsto e_\xi\langle e_\xi,f\rangle$, with the inner product linear in its second argument. With $\xi_j=(\theta+2\pi j)/b$, define
    $$F_b(\theta)=\frac{2\pi}{b}\sum_{\substack{j\in\mathbb Z\\\xi_j>0}}e^{-\xi_j}(e_{\xi_j}\otimes e_{\xi_j}).$$
    The strict frequency cutoff applies also at the phase seam. Let $C_0(b)$ have kernel $[1-i(x-y)]^{-1}$ on the cell. Write $\|\cdot\|_1$ for the full trace norm and use natural logarithms. With normalized phase measure $d\mu=d\theta/(2\pi)$, set
    $$q(b)=\frac1b\int_0^{2\pi}\|F_b(\theta)-C_0(b)\|_1\,d\mu(\theta),\quad
    Q(c)=\frac4c\int_0^{c/4}q(b)\,db,\quad\Phi(c)=\frac2\pi\bigl(2+Q(c)\bigr).$$
    The physical crossover defining $\Phi(c)$ is taken at fixed $c>0$ first, along either depth floor.

## Source attribution

Authors: loning

Location: Opening paragraph and second checklist item, integrate the exact-cell law and find the large-product coefficient and error order. 首段与核对清单第二项，从精确胞元律积分求大乘积系数与误差阶。

loning supplied the subsequent written proof in the same issue thread. The theorem on large-product profiles and Integration of the endpoint estimate, using the phase-uniform estimate proved in the preceding subsections. loning 在同一议题的后续评论中给出了书面证明。大乘积剖面定理和端点估计的积分一节，使用前面各节已证的相位一致估计。

Previous manuscript commit: `04397cf8696481e96c30eb0e005da78836437dc5`

## 中文题面

确定乘积趋于无穷大时完整迹范数极限剖面的首个修正。从精确的布洛赫符号出发证明
$$\Phi(c)-\frac4\pi=\frac{4\log^2(c/4)}{\pi c}
     +O\!\left(\frac{\log c}{c}\right)\qquad(c\to\infty).$$
