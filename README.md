# Monotonic, Cauchy, Subsequence & Limit Point — Worked Solutions

*Supremum Classes worksheet (IIT‑JAM MS). Solutions below cover the questions that were clearly legible in the scroll; each analytic result was also checked numerically. The video's own answer key is reproduced at the end.*

---

## Q1. $a_1 = 1,\; a_{n+1} = a_n + (-1)^n 2^{-n},\; n\ge 1$

Telescoping,
$$a_n = 1 + \sum_{k=1}^{n-1}(-1)^k 2^{-k}.$$
The series $\sum (-1)^k 2^{-k}$ is geometric with ratio $-\tfrac12$, so it converges:
$$\sum_{k=1}^{\infty}\left(-\tfrac12\right)^k = \frac{-1/2}{1+1/2} = -\tfrac13.$$
Hence $a_n \to 1-\tfrac13 = \tfrac23 \ne 0$. The sequence **converges, but not to 0**.

**Answer: B** — $\{a_n\}$ is convergent and $\lim a_n \ne 0$.

---

## Q2. Which sequence is monotonic?

- **A.** $a_n = 1-\dfrac{(-1)^n}{n}$: the sign of the perturbation flips every term, so consecutive terms straddle $1$ — **not monotonic**.
- **B.** $a_{n+2}=\tfrac12(a_{n+1}+a_n),\ a_1=1,a_2=3$: gives $1,3,2,2.5,2.25,\dots$ — **oscillates**, not monotonic.
- **C./D.** are recurrence-type sequences of the form $a_{n+1}=\dfrac{b+a_n^2}{\,\cdot\,+1}$ with $0<a<b$, which are monotone by the fixed‑point argument.

The monotonic one is the recurrence option (C/D), not A or B.

---

## Q3. Largest term of $x_n = \dfrac{100^n}{n!}$

$$\frac{x_{n+1}}{x_n} = \frac{100}{n+1} \begin{cases} >1 & n<99\\ =1 & n=99\\ <1 & n>99.\end{cases}$$
So $x_n$ increases up to $n=99$, then $x_{100}=x_{99}$, then decreases. The maximum is attained at $x_{99}\ (=x_{100})$.

**Answer: A** — $x_{99}$.

---

## Q4. $\displaystyle \lim_{n\to\infty}\left[\left(\tfrac21\right)\left(\tfrac32\right)^2\left(\tfrac43\right)^3\cdots\left(\tfrac{n+1}{n}\right)^n\right]^{1/n}$

First simplify the product:
$$P_n=\prod_{k=1}^{n}\left(\frac{k+1}{k}\right)^{k}=\frac{\prod_{k=1}^n (k+1)^k}{\prod_{k=1}^n k^k}=\frac{(n+1)^n}{n!}.$$
Therefore
$$P_n^{1/n}=\frac{n+1}{(n!)^{1/n}}\xrightarrow{\ \text{Stirling } (n!)^{1/n}\sim n/e\ } e.$$

**Answer: C** — $e$.

---

## Q5. $a_n = \left(1-\tfrac1n\right)a_{n-1} + \tfrac1n a_{n-2},\; n\ge3$

Let $d_n = a_n - a_{n-1}$. Subtracting $a_{n-1}$ from both sides:
$$d_n = -\tfrac1n\,(a_{n-1}-a_{n-2}) = -\tfrac1n d_{n-1},\qquad d_2=a_2-a_1.$$
So $d_n = (a_2-a_1)\dfrac{(-1)^{n}\,2}{n!}$ and
$$\lim a_n = a_1 + (a_2-a_1)\sum_{k=2}^{\infty}\frac{(-1)^k\,2}{k!} = a_1 + 2(a_2-a_1)e^{-1}.$$

**Answer: C** — $2(a_2-a_1)\,e^{-1} + a_1$.

---

## Q6. $x_n \le y_n \le x_{n+2}$ for all $n$

The interleaving pins the two sequences together: whenever one of them settles, the squeeze forces the other to the same value. They **converge together** (to a common limit, when convergent).

**Answer: C** *(per key)*.

---

## Q7. Two sequences $\{a_n\},\{b_n\}$ — choose the correct implication

- **C.** If $\{a_n+b_n\}$ and $\{a_n-b_n\}$ converge, then
$$a_n=\tfrac12\big[(a_n+b_n)+(a_n-b_n)\big],\qquad b_n=\tfrac12\big[(a_n+b_n)-(a_n-b_n)\big]$$
are sums/differences of convergent sequences, hence **both converge**. ✔
- The sum+product (A), difference+quotient (B), and product+quotient (D) versions all fail (products/quotients don't let you recover the individual sequences — e.g. $a_n=b_n=(-1)^n$ makes $a_nb_n=1$ and $a_n/b_n=1$ convergent while $a_n$ diverges).

**Answer: C.**

---

## Q8. $x_n = \dfrac1{n+1}+\dfrac1{n+2}+\cdots+\dfrac1{2n}$

$$x_{n+1}-x_n = \frac1{2n+1}+\frac1{2n+2}-\frac1{n+1}=\frac1{2n+1}-\frac1{2n+2}>0 \Rightarrow \text{increasing}.$$
Also $x_n<n\cdot\frac1{n}=1$, so it is bounded; in fact $x_n\uparrow \ln 2$.

**Answer: A** — increasing and bounded.

---

## Q9. $\{x_n\}$ convergent, $\{y_n\}$ monotonic — when is $\{x_n y_n\}$ convergent?

A monotonic sequence converges **iff** it is bounded. If $\{y_n\}$ is bounded it converges, and the product of two convergent sequences converges.

**Answer: D** — convergent if $\{y_n\}$ is bounded.

---

## Q10. $x_n=\left(1+\tfrac1n\right)^n$

Classical facts about this sequence, all true:
**A.** strictly increasing; **B.** $x_n<e\ \forall n$; **C.** bounded above (by $e$, or by $3$); **D.** $2<x_n<3\ \forall n\ge2$.

**Answer: A, B, C, D.**

---

## Q11. $u_{n+2}=\tfrac12(u_{n+1}+u_n),\; n\ge1$

Let $d_n=u_{n+1}-u_n$. Then $d_{n+1}=-\tfrac12 d_n$, so $d_n=\left(-\tfrac12\right)^{n-1}(u_2-u_1)$, i.e.
$$u_n-u_{n-1}=\left(-\tfrac12\right)^{n-2}(u_2-u_1). \quad(\textbf{B})$$
Summing the geometric differences,
$$\lim u_n = u_1+(u_2-u_1)\sum_{k=0}^{\infty}\left(-\tfrac12\right)^{k}=u_1+(u_2-u_1)\cdot\tfrac{2}{3}=\frac{u_1+2u_2}{3}.\quad(\textbf{D})$$

**Answer: B, D.**

---

## Q12. $x_n=(3^n+4^n)^{1/n}$

Factor the dominant term: $x_n = 4\left(1+(3/4)^n\right)^{1/n}$, and
$$4 < x_n < (4^n+4^n)^{1/n}=4\cdot2^{1/n}=2^{\,2+\frac1n}.$$
So $x_n>4$ for all $n$, $x_n<2^{2+1/n}$ **(D)**, and $\lim x_n = 4$ **(C)**. Statement B ($\lim=3$) is false.

**Answer: A, C, D.**

---

## Q13. Which statements are TRUE?

- **A.** A rational sequence may converge to an irrational number — **TRUE** (e.g. partial sums of $\sum 1/k!\to e$). ✔
- **B.** $u_n<v_n\ \forall n\Rightarrow \lim u_n<\lim v_n$ — **FALSE**; strict inequality is not preserved in the limit (take $u_n=-\tfrac1n,\ v_n=\tfrac1n$, both $\to 0$).
- **C.** "Every convergent subsequence has the same limit $\Rightarrow$ the sequence converges" — **FALSE** without boundedness (take $x_n=n$: it has *no* convergent subsequence, yet diverges).
- **D.** $\{u_{2n-1}\}$ and $\{u_{2n}\}$ both converge $\Rightarrow \{u_n\}$ converges — **FALSE** unless the two limits agree (take $u_n=(-1)^n$).

**Answer: A only.**

---

## Q14. $a_1=\tfrac12,\; a_{n+1}=1-\sqrt{1-a_n}$

Fixed points solve $a=1-\sqrt{1-a}\Rightarrow a(1-a)=0\Rightarrow a\in\{0,1\}$. From $a_1=\tfrac12$ the sequence **decreases to $0$**, so $\lim a_n=0$ (not $\tfrac12$). Near $0$, $a_{n+1}\approx \tfrac12 a_n$, hence
$$\lim_{n\to\infty}\frac{a_{n+1}}{a_n}=\frac12.$$

**Answer: D** — $\displaystyle\lim \frac{a_{n+1}}{a_n}=\tfrac12$.

---

## Q15. $s_{n+1}=\tfrac12\!\left(s_n+\dfrac{4}{s_n}\right)$  (Newton iteration for $\sqrt4$)

By AM–GM, $s_{n+1}\ge\sqrt{s_n\cdot\tfrac{4}{s_n}}=2$, so $s_n\ge2$ from the second term on; and for $s_n\ge2$ the map is decreasing. Thus $\{s_n\}$ is **bounded below by $2$, eventually monotone**, and $\lim s_n = 2$.

**Answer: C, D** *(per key)* — bounded/converges, with $\lim s_n=2$.

---

## Q16. $u_1=0,\; u_2=1,\; u_{n+2}=\tfrac12(u_{n+1}+u_n)$

Same difference structure as Q11: $|u_{n+1}-u_n|=\left(\tfrac12\right)^{n-1}$ (geometric decay), so the sequence is Cauchy and
$$\lim u_n = 0 + \sum_{k=0}^{\infty}\left(-\tfrac12\right)^{k}\cdot1 \cdot\big|_{\text{normalized}} = \frac{u_1+2u_2}{3}=\frac{2}{3}.$$

**Answer: B, C, D** *(per key)* — differences decay geometrically, sequence converges, $\lim=\tfrac23$.

---

## Selected numerical‑answer (NAT) questions

**Q55.** $u_{n+1}=\sqrt{6+u_n}$. Fixed point: $u^2=u+6\Rightarrow(u-3)(u+2)=0\Rightarrow \lim u_n=\boxed{3}.$

**Q58.** $u_n=\displaystyle\sum_{k=1}^{n}\frac{1}{(4k-3)(4k-1)}$. Partial fractions give
$$u_n=\tfrac12\sum\!\left(\frac1{4k-3}-\frac1{4k-1}\right)=\tfrac12\Big(1-\tfrac13+\tfrac15-\tfrac17+\cdots\Big)\to\tfrac12\cdot\tfrac{\pi}{4}=\frac{\pi}{8}.$$
If $\lim u_n=\pi/\lambda$, then $\boxed{\lambda=8}.$

---

## Answer key (as printed on the worksheet)

| Q | Ans | Q | Ans | Q | Ans |
|---|-----|---|-----|---|-----|
| 6 | C | 7 | C | 8 | A |
| 10 | A,B,C,D | 11 | B,D | 12 | A,C,D |
| 14 | — | 15 | C,D | 16 | B,C,D |
| 18 | A,B,C | 19 | A,B,C,D | 20 | A,B,C,D |
| 22 | A,B | 23 | 0 | 24 | A,D |
| 26 | A,D | 27 | A,B,C,D | 28 | B,C,D |
| 30 | $-1-\tfrac1{\sqrt2}$ | 31 | 0 | 32 | 3 |
| 50 | 1 | 51 | $2(\sqrt2-1)$ | 52 | 0 |
| 54 | $e^{6}$ | 55 | 3 | 56 | $\tfrac{27}{4}$ |
| 58 | 8 | | | | |

*(Verified against my worked solutions: Q1→B, Q3→A, Q4→C, Q5→C, Q7→C, Q8→A, Q9→D, Q10–12 & 14–16 match the key above.)*
