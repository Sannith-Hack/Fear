# 📚 MATHEMATICS-II — Complete Study Guide

### B.Tech II Semester | Kakatiya University | KUCE&T / KITSW

### All Previous Year Questions + Detailed Answers

---

> **Papers Covered:**

> - 2nd Semester July 2024 (4297/9)

> - 2024 1st Year 2nd Semester (4297/9)

> - 2023 2nd Sem 1st Mid (KU KUCET)

> - 2023 2nd Sem 2nd Mid (KU KUCET)

> - Additional Semester Paper (4297/11)

---

## 🔥 MOST IMPORTANT TOPICS (Repeated Multiple Times)

| Topic | Frequency | Marks |

|-------|-----------|-------|

| Laplace Transforms (finding L{f(t)}) | ★★★★★ | 12M |

| Solving ODE using Laplace | ★★★★★ | 12M |

| Reducing Matrix to Normal Form (Rank) | ★★★★★ | 12M |

| Eigenvalues & Eigenvectors | ★★★★ | 12M |

| Cauchy's Integral Formula | ★★★★ | 12M |

| Analytic Functions (C-R Equations) | ★★★★ | 12M |

| Laurent Series | ★★★★ | 12M |

| Residue Theorem | ★★★★ | 12M |

| Partial Differential Equations (Lagrange/Charpit) | ★★★ | 12M |

| Heat/Wave Equation | ★★★ | 12M |

| Convolution Theorem | ★★★ | 12M |

| Bilinear Transformation | ★★★ | 12M |

---

# ═══════════════════════════════════════

# UNIT 1: LAPLACE TRANSFORMS

# ═══════════════════════════════════════

---

## 📌 SECTION A — SHORT ANSWER QUESTIONS (1 Mark Each)

---

### Q1(a): Write a formula for L{eᵃᵗ sin bt} and L{tⁿ}

**Answer:**

**Formula 1:** L{eᵃᵗ sin bt}

Using the First Shifting Theorem: If L{f(t)} = F(s), then L{eᵃᵗ f(t)} = F(s−a)

We know L{sin bt} = b/(s² + b²)

Therefore:

$$L\{e^{at} \sin bt\} = \frac{b}{(s-a)^2 + b^2}$$

**Formula 2:** L{tⁿ}

$$L\{t^n\} = \frac{n!}{s^{n+1}} = \frac{\Gamma(n+1)}{s^{n+1}}, \quad \text{where } s > 0, \; n > -1$$

For example:

- L{t⁰} = L{1} = 1/s

- L{t¹} = 1/s²

- L{t²} = 2/s³

- L{tⁿ} = n!/sⁿ⁺¹

---

### Q1(b): If L{f(t)} = F̄(s), find a formula for L{tⁿ f(t)}

**Answer:**

This is the **Multiplication by tⁿ** property of Laplace Transform:

$$\boxed{L\{t^n f(t)\} = (-1)^n \frac{d^n}{ds^n} F(s) = (-1)^n F^{(n)}(s)}$$

**Derivation:**

We know that F(s) = ∫₀^∞ e^{-st} f(t) dt

Differentiating both sides n times with respect to s:

$$\frac{d^n F(s)}{ds^n} = \int_0^\infty \frac{\partial^n}{\partial s^n}\left[e^{-st}\right] f(t)\, dt = \int_0^\infty (-t)^n e^{-st} f(t)\, dt = (-1)^n \int_0^\infty e^{-st} t^n f(t)\, dt$$

Therefore:

$$(-1)^n \frac{d^n F(s)}{ds^n} = L\{t^n f(t)\}$$

**Example:** L{t sin at} = (-1)¹ d/ds [a/(s²+a²)] = -a·(-2s)/(s²+a²)² = 2as/(s²+a²)²

---

## 📌 SECTION B — LONG ANSWER QUESTIONS (12 Marks Each)

---

### Q2(a): Find the Laplace Transform of:

### (i) t sin 2t    (ii) F(t) = {eᵗ, 0<t≤1 ; 0, t>1}

---

#### Part (i): L{t sin 2t} — Step-by-Step

**Method:** Using the formula L{t f(t)} = -d/ds [L{f(t)}]

**Step 1:** Find L{sin 2t}

$$L\{\sin 2t\} = \frac{2}{s^2 + 4}$$

**Step 2:** Apply multiplication by t property

$$L\{t \sin 2t\} = -\frac{d}{ds}\left[\frac{2}{s^2 + 4}\right]$$

**Step 3:** Differentiate

$$= -2 \cdot \frac{d}{ds}\left[(s^2 + 4)^{-1}\right]$$

$$= -2 \cdot (-1)(s^2 + 4)^{-2} \cdot 2s$$

$$= \frac{4s}{(s^2 + 4)^2}$$

**Final Answer:**

$$\boxed{L\{t \sin 2t\} = \frac{4s}{(s^2+4)^2}}$$

---

#### Part (ii): L{F(t)} where F(t) = {eᵗ, 0<t≤1 ; 0, t>1}

**Method:** Express F(t) using Unit Step (Heaviside) functions.

**Step 1:** Write F(t) using Unit Step Functions

$$F(t) = e^t [u(t-0) - u(t-1)] = e^t \cdot u(t) - e^t \cdot u(t-1)$$

**Step 2:** Take Laplace Transform

$$L\{F(t)\} = L\{e^t u(t)\} - L\{e^t u(t-1)\}$$

**Step 3:** Compute L{eᵗ u(t)}

$$L\{e^t\} = \frac{1}{s-1}, \quad s > 1$$

**Step 4:** Compute L{eᵗ u(t-1)} using Second Shifting Theorem

We need to express eᵗ = e^{(t-1)+1} = e · e^{(t-1)}

$$L\{e^t \cdot u(t-1)\} = L\{e \cdot e^{(t-1)} \cdot u(t-1)\} = e \cdot e^{-s} \cdot L\{e^t\} = \frac{e^{1-s}}{s-1}$$

**Step 5:** Combine

$$\boxed{L\{F(t)\} = \frac{1}{s-1} - \frac{e^{1-s}}{s-1} = \frac{1 - e^{1-s}}{s-1}}$$

---

### Q2(b) [★★★ MOST IMPORTANT]: Solve using Laplace Transform:

### y'' + 2y' + y = cos t, y(0) = 1, y'(0) = 0

**Step 1:** Take Laplace Transform of both sides

Let L{y(t)} = Y(s)

- L{y''} = s²Y(s) - sy(0) - y'(0) = s²Y - s·1 - 0 = s²Y - s

- L{2y'} = 2[sY(s) - y(0)] = 2sY - 2

- L{y} = Y(s)

- L{cos t} = s/(s² + 1)

**Step 2:** Substitute into equation

$$(s^2Y - s) + (2sY - 2) + Y = \frac{s}{s^2+1}$$

$$Y(s^2 + 2s + 1) = \frac{s}{s^2+1} + s + 2$$

$$Y(s+1)^2 = \frac{s}{s^2+1} + s + 2$$

**Step 3:** Solve for Y(s)

$$Y(s) = \frac{s}{(s^2+1)(s+1)^2} + \frac{s+2}{(s+1)^2}$$

**Step 4:** Partial Fractions for the first term

$$\frac{s}{(s^2+1)(s+1)^2} = \frac{As+B}{s^2+1} + \frac{C}{s+1} + \frac{D}{(s+1)^2}$$

Multiply both sides by (s²+1)(s+1)²:

$$s = (As+B)(s+1)^2 + C(s^2+1)(s+1) + D(s^2+1)$$

**Finding D:** Set s = -1:

$$-1 = (0)(0) + 0 + D(1+1) \Rightarrow D = -\frac{1}{2}$$

**Expanding and comparing coefficients:**

Coefficient of s³: 0 = A + C

Coefficient of s²: 0 = 2A + B + C + D

Coefficient of s¹: 1 = A + 2B + C + 0 (using D already found)

Coefficient of s⁰: 0 = B + C - 1/2

From these: A = 1/2, B = 1/2, C = -1/2, D = -1/2

**Step 5:** Write Y(s) fully

$$Y(s) = \frac{\frac{1}{2}s + \frac{1}{2}}{s^2+1} + \frac{-\frac{1}{2}}{s+1} + \frac{-\frac{1}{2}}{(s+1)^2} + \frac{s+2}{(s+1)^2}$$

**Step 6:** Take Inverse Laplace Transform

$$y(t) = \frac{1}{2}\cos t + \frac{1}{2}\sin t - \frac{1}{2}e^{-t} + \frac{3}{2}t e^{-t} + e^{-t}$$

$$\boxed{y(t) = \frac{1}{2}(\cos t + \sin t) + \frac{1}{2}e^{-t}(2 + 3t - 1)}$$

Simplifying:

$$\boxed{y(t) = \frac{1}{2}\cos t + \frac{1}{2}\sin t + \frac{1}{2}e^{-t}(1 + 3t)}$$

---

### Q [★★★]: Solve (D² + 2D + 1)x = 3e⁻ᵗ, x(0) = 4, x'(0) = 2 using Laplace Transform

**Step 1:** Take Laplace Transform

Let L{x} = X(s)

- L{x''} = s²X - sx(0) - x'(0) = s²X - 4s - 2

- L{2x'} = 2[sX - x(0)] = 2sX - 8

- L{x} = X

Right side: L{3e⁻ᵗ} = 3/(s+1)

**Step 2:** Substitute

$$(s^2X - 4s - 2) + (2sX - 8) + X = \frac{3}{s+1}$$

$$(s+1)^2 X = \frac{3}{s+1} + 4s + 10$$

$$X(s) = \frac{3}{(s+1)^3} + \frac{4s+10}{(s+1)^2}$$

**Step 3:** Simplify second term

$$\frac{4s+10}{(s+1)^2} = \frac{4(s+1)+6}{(s+1)^2} = \frac{4}{s+1} + \frac{6}{(s+1)^2}$$

**Step 4:** Full expression

$$X(s) = \frac{3}{(s+1)^3} + \frac{4}{s+1} + \frac{6}{(s+1)^2}$$

**Step 5:** Take Inverse Laplace Transform

Using L⁻¹{n!/（s+a)ⁿ⁺¹} = tⁿ e⁻ᵃᵗ:

$$x(t) = \frac{3t^2}{2}e^{-t} + 4e^{-t} + 6te^{-t}$$

$$\boxed{x(t) = e^{-t}\left(4 + 6t + \frac{3t^2}{2}\right)}$$

---

### Q [★★★]: Convolution Theorem — Find L⁻¹{s²/[(s²+a²)(s²+b²)]}

**Convolution Theorem:** L⁻¹{F(s)·G(s)} = f(t) * g(t) = ∫₀ᵗ f(τ)g(t-τ)dτ

**Step 1:** Write as product of two transforms

$$\frac{s^2}{(s^2+a^2)(s^2+b^2)} = \frac{s}{s^2+a^2} \cdot \frac{s}{s^2+b^2}$$

**Step 2:** Identify inverse transforms

- L⁻¹{s/(s²+a²)} = cos at → f(t) = cos at

- L⁻¹{s/(s²+b²)} = cos bt → g(t) = cos bt

**Step 3:** Apply Convolution

$$L^{-1}\left\{\frac{s^2}{(s^2+a^2)(s^2+b^2)}\right\} = \int_0^t \cos(a\tau) \cos(b(t-\tau))\, d\tau$$

**Step 4:** Use product-to-sum formula

$$\cos A \cos B = \frac{1}{2}[\cos(A+B) + \cos(A-B)]$$

Let A = aτ, B = bt - bτ:

$$= \frac{1}{2}\int_0^t [\cos(aτ + bt - bτ) + \cos(aτ - bt + bτ)]\,dτ$$

$$= \frac{1}{2}\int_0^t [\cos((a-b)\tau + bt) + \cos((a+b)\tau - bt)]\,dτ$$

**Step 5:** Integrate each term

For a ≠ b:

$$= \frac{1}{2}\left[\frac{\sin((a-b)\tau + bt)}{a-b} + \frac{\sin((a+b)\tau - bt)}{a+b}\right]_0^t$$

$$= \frac{1}{2}\left[\frac{\sin(at) - \sin(bt)}{a-b} + \frac{\sin(at) + \sin(bt)}{a+b}\right]$$

**After simplification:**

$$\boxed{= \frac{a\sin(bt) - b\sin(at)}{a^2 - b^2}}$$

---

### Q [★★★]: Using Convolution Theorem, evaluate L⁻¹{S/[(s²+a²)²]}

**Step 1:** Write as:

$$\frac{s}{(s^2+a^2)^2} = \frac{s}{s^2+a^2} \cdot \frac{1}{s^2+a^2}$$

**Step 2:** Identify:

- f(t) = L⁻¹{s/(s²+a²)} = cos at

- g(t) = L⁻¹{1/(s²+a²)} = (1/a) sin at

**Step 3:** Convolve:

$$= \int_0^t \cos(a\tau) \cdot \frac{\sin a(t-\tau)}{a}\,d\tau$$

$$= \frac{1}{a}\int_0^t \cos(a\tau)\sin(at - a\tau)\,d\tau$$

**Step 4:** Using sin(A-B) = sinA cosB - cosA sinB:

$$= \frac{1}{a}\int_0^t \cos(a\tau)[\sin(at)\cos(a\tau) - \cos(at)\sin(a\tau)]\,d\tau$$

$$= \frac{\sin(at)}{a}\int_0^t \cos^2(a\tau)\,d\tau - \frac{\cos(at)}{a}\int_0^t \sin(a\tau)\cos(a\tau)\,d\tau$$

$$= \frac{\sin(at)}{a} \cdot \frac{t}{2} - \frac{\cos(at)}{a} \cdot \frac{-\cos(2at)}{4a}\Big|_0^t$$

$$\boxed{= \frac{t\sin(at)}{2a}}$$

---

# ═══════════════════════════════════════

# UNIT 2: MATRICES (Rank, Eigenvalues, Cayley-Hamilton)

# ═══════════════════════════════════════

---

## 📌 SECTION A — SHORT ANSWER QUESTIONS

### Q: Define Rank of a Matrix

**Answer:**

The **rank** of a matrix A is defined as the **maximum number of linearly independent rows (or columns)** in the matrix. Equivalently:

- The rank of A = the order of the largest non-zero minor of A.

- Denoted as ρ(A) or rank(A).

**Properties:**

1. rank(A) = rank(Aᵀ)

2. rank(A) ≤ min(m, n) for an m×n matrix

3. If A is an n×n matrix, rank(A) = n ⟺ A is non-singular (det ≠ 0)

4. Elementary row operations do not change the rank.

---

### Q: Find the Characteristic Polynomial of A = [3, -1; 2, -4]

**Answer:**

The characteristic polynomial is det(A - λI) = 0

$$A - \lambda I = \begin{bmatrix} 3-\lambda & -1 \\ 2 & -4-\lambda \end{bmatrix}$$

$$\det(A - \lambda I) = (3-\lambda)(-4-\lambda) - (-1)(2)$$

$$= -12 - 3\lambda + 4\lambda + \lambda^2 + 2$$

$$= \lambda^2 + \lambda - 10$$

**Characteristic Polynomial:** λ² + λ - 10 = 0

**Finding eigenvalues:**

$$\lambda = \frac{-1 \pm \sqrt{1 + 40}}{2} = \frac{-1 \pm \sqrt{41}}{2}$$

---

## 📌 SECTION B — LONG ANSWER QUESTIONS

### Q3(a) [★★★★★ HIGHEST PRIORITY]: Reduce the matrix A to its Normal Form and find the rank.

$$A = \begin{bmatrix} 3 & -1 & 2 \\ -6 & 2 & 4 \\ -3 & 1 & 2 \end{bmatrix}$$

**Step 1:** Write the augmented matrix and perform row operations. The goal is to reduce A to Normal (Canonical) Form Iᵣ.

The Normal Form of a matrix of rank r is:

$$\begin{bmatrix} I_r & 0 \\ 0 & 0 \end{bmatrix}$$

**Step 2:** Start with R₁ = [3, -1, 2], R₂ = [-6, 2, 4], R₃ = [-3, 1, 2]

**Operation R₂ → R₂ + 2R₁:**

R₂ = [-6+6, 2-2, 4+4] = [0, 0, 8]

**Operation R₃ → R₃ + R₁:**

R₃ = [-3+3, 1-1, 2+2] = [0, 0, 4]

Matrix becomes:

$$\begin{bmatrix} 3 & -1 & 2 \\ 0 & 0 & 8 \\ 0 & 0 & 4 \end{bmatrix}$$

**Operation R₃ → R₃ - (1/2)R₂:**

R₃ = [0-0, 0-0, 4-4] = [0, 0, 0]

Matrix becomes:

$$\begin{bmatrix} 3 & -1 & 2 \\ 0 & 0 & 8 \\ 0 & 0 & 0 \end{bmatrix}$$

**Operation R₁ → R₁ - (1/4)R₂:**

R₁ = [3, -1, 2 - 2] = [3, -1, 0]

Matrix becomes:

$$\begin{bmatrix} 3 & -1 & 0 \\ 0 & 0 & 8 \\ 0 & 0 & 0 \end{bmatrix}$$

**Column operations — C₁ ↔ C₂:**

$$\begin{bmatrix} -1 & 3 & 0 \\ 0 & 0 & 8 \\ 0 & 0 & 0 \end{bmatrix}$$

**R₁ → -R₁:**

$$\begin{bmatrix} 1 & -3 & 0 \\ 0 & 0 & 8 \\ 0 & 0 & 0 \end{bmatrix}$$

**C₂ → C₂ + 3C₁:**

$$\begin{bmatrix} 1 & 0 & 0 \\ 0 & 0 & 8 \\ 0 & 0 & 0 \end{bmatrix}$$

**C₂ ↔ C₃:**

$$\begin{bmatrix} 1 & 0 & 0 \\ 0 & 8 & 0 \\ 0 & 0 & 0 \end{bmatrix}$$

**R₂ → (1/8)R₂:**

$$\begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 0 \end{bmatrix} = \begin{bmatrix} I_2 & 0 \\ 0 & 0 \end{bmatrix}$$

This is the Normal Form with r = 2.

$$\boxed{\text{Rank}(A) = \rho(A) = 2}$$

---

### Q3(b) [★★★★★]: Investigate values of λ and μ for the system:

### 2x + 3y + 5z = 9; 7x + 3y – 2z = 8; 2x + 3y + λz = μ

### for (i) no solution (ii) unique solution (iii) infinite solutions

**Step 1:** Write Augmented Matrix [A|b]

$$[A|b] = \begin{bmatrix} 2 & 3 & 5 & | & 9 \\ 7 & 3 & -2 & | & 8 \\ 2 & 3 & \lambda & | & \mu \end{bmatrix}$$

**Step 2:** Row Operations

**R₂ → 2R₂ - 7R₁:**

R₂ = [14-14, 6-21, -4-35 | 16-63] = [0, -15, -39 | -47]

**R₃ → R₃ - R₁:**

R₃ = [2-2, 3-3, λ-5 | μ-9] = [0, 0, λ-5 | μ-9]

Matrix becomes:

$$\begin{bmatrix} 2 & 3 & 5 & | & 9 \\ 0 & -15 & -39 & | & -47 \\ 0 & 0 & \lambda-5 & | & \mu-9 \end{bmatrix}$$

**Step 3:** Analyze Cases

**Rank of A (coefficient matrix)** depends on λ:

- If λ ≠ 5: rank(A) = 3

- If λ = 5: rank(A) = 2

**Case (i): No Solution**

ρ(A) ≠ ρ([A|b])

This happens when λ = 5 and μ ≠ 9:

- Row 3 of A becomes [0, 0, 0] but row 3 of [A|b] = [0, 0, 0 | μ-9] ≠ 0

$$\boxed{\lambda = 5, \; \mu \neq 9 \Rightarrow \text{No Solution}}$$

**Case (ii): Unique Solution**

ρ(A) = ρ([A|b]) = n = 3 (number of unknowns)

This requires the last row to be non-zero, so λ ≠ 5 (any value of μ):

$$\boxed{\lambda \neq 5, \; \mu = \text{any} \Rightarrow \text{Unique Solution}}$$

**Case (iii): Infinite Solutions**

ρ(A) = ρ([A|b]) < n

This happens when λ = 5 AND μ = 9:

- Both rank(A) = rank([A|b]) = 2 < 3

$$\boxed{\lambda = 5, \; \mu = 9 \Rightarrow \text{Infinite Solutions}}$$

---

### Q7(b) [★★★★★]: Find Eigenvalues and Eigenvectors of:

$$A = \begin{bmatrix} 2 & 0 & 1 \\ 0 & 2 & 0 \\ 1 & 0 & 2 \end{bmatrix}$$

**Step 1:** Find Characteristic Equation — det(A - λI) = 0

$$A - \lambda I = \begin{bmatrix} 2-\lambda & 0 & 1 \\ 0 & 2-\lambda & 0 \\ 1 & 0 & 2-\lambda \end{bmatrix}$$

**Step 2:** Compute Determinant (expanding along row 2):

$$\det = (2-\lambda)\left[(2-\lambda)(2-\lambda) - 0\right] - 0 + 0$$

Wait — expanding properly along row 1:

$$\det = (2-\lambda)\det\begin{bmatrix}2-\lambda & 0 \\ 0 & 2-\lambda\end{bmatrix} - 0 + 1 \cdot \det\begin{bmatrix}0 & 2-\lambda \\ 1 & 0\end{bmatrix}$$

$$= (2-\lambda)(2-\lambda)^2 + 1(0 - (2-\lambda))$$

$$= (2-\lambda)^3 - (2-\lambda)$$

$$= (2-\lambda)[(2-\lambda)^2 - 1]$$

$$= (2-\lambda)(2-\lambda-1)(2-\lambda+1)$$

$$= (2-\lambda)(1-\lambda)(3-\lambda)$$

**Step 3:** Eigenvalues from det = 0:

$$\boxed{\lambda_1 = 1, \quad \lambda_2 = 2, \quad \lambda_3 = 3}$$

**Step 4:** Eigenvectors

**For λ₁ = 1:** Solve (A - I)X = 0

$$A - I = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 0 \\ 1 & 0 & 1 \end{bmatrix}$$

Row reduce: R₃ → R₃ - R₁:

$$\begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 0 \\ 0 & 0 & 0 \end{bmatrix}$$

Equations: x₁ + x₃ = 0, x₂ = 0

Let x₃ = t → x₁ = -t, x₂ = 0

$$\boxed{X_1 = \begin{bmatrix} -1 \\ 0 \\ 1 \end{bmatrix}}$$

**For λ₂ = 2:** Solve (A - 2I)X = 0

$$A - 2I = \begin{bmatrix} 0 & 0 & 1 \\ 0 & 0 & 0 \\ 1 & 0 & 0 \end{bmatrix}$$

Equations: x₃ = 0, x₁ = 0 → x₂ is free

$$\boxed{X_2 = \begin{bmatrix} 0 \\ 1 \\ 0 \end{bmatrix}}$$

**For λ₃ = 3:** Solve (A - 3I)X = 0

$$A - 3I = \begin{bmatrix} -1 & 0 & 1 \\ 0 & -1 & 0 \\ 1 & 0 & -1 \end{bmatrix}$$

R₃ → R₃ + R₁:

$$\begin{bmatrix} -1 & 0 & 1 \\ 0 & -1 & 0 \\ 0 & 0 & 0 \end{bmatrix}$$

Equations: -x₁ + x₃ = 0, -x₂ = 0

x₂ = 0, x₁ = x₃ = t

$$\boxed{X_3 = \begin{bmatrix} 1 \\ 0 \\ 1 \end{bmatrix}}$$

---

### Q [★★★★]: Verify Cayley-Hamilton Theorem for A = [1, 4; 2, 3]

**Cayley-Hamilton Theorem:** Every square matrix satisfies its own characteristic equation.

**Step 1:** Find Characteristic Polynomial

$$\det(A - \lambda I) = \det\begin{bmatrix}1-\lambda & 4 \\ 2 & 3-\lambda\end{bmatrix}$$

$$= (1-\lambda)(3-\lambda) - 8 = 3 - \lambda - 3\lambda + \lambda^2 - 8 = \lambda^2 - 4\lambda - 5$$

**Characteristic Equation:** λ² - 4λ - 5 = 0

**Step 2:** Verify A satisfies A² - 4A - 5I = 0

**Compute A²:**

$$A^2 = \begin{bmatrix}1&4\\2&3\end{bmatrix}\begin{bmatrix}1&4\\2&3\end{bmatrix} = \begin{bmatrix}1+8 & 4+12 \\ 2+6 & 8+9\end{bmatrix} = \begin{bmatrix}9&16\\8&17\end{bmatrix}$$

**Compute 4A:**

$$4A = \begin{bmatrix}4&16\\8&12\end{bmatrix}$$

**Compute 5I:**

$$5I = \begin{bmatrix}5&0\\0&5\end{bmatrix}$$

**Step 3:** Compute A² - 4A - 5I:

$$= \begin{bmatrix}9&16\\8&17\end{bmatrix} - \begin{bmatrix}4&16\\8&12\end{bmatrix} - \begin{bmatrix}5&0\\0&5\end{bmatrix}$$

$$= \begin{bmatrix}9-4-5 & 16-16-0 \\ 8-8-0 & 17-12-5\end{bmatrix} = \begin{bmatrix}0 & 0 \\ 0 & 0\end{bmatrix} = O$$

✅ **Cayley-Hamilton Theorem Verified!**

**Step 4:** Find A⁻¹ using Cayley-Hamilton

From A² - 4A - 5I = 0:

$$A^2 - 4A = 5I$$

$$A(A - 4I) = 5I$$

$$A \cdot \frac{A - 4I}{5} = I$$

$$A^{-1} = \frac{1}{5}(A - 4I) = \frac{1}{5}\begin{bmatrix}1-4 & 4 \\ 2 & 3-4\end{bmatrix} = \frac{1}{5}\begin{bmatrix}-3&4\\2&-1\end{bmatrix}$$

$$\boxed{A^{-1} = \begin{bmatrix}-3/5 & 4/5 \\ 2/5 & -1/5\end{bmatrix}}$$

---

# ═══════════════════════════════════════

# UNIT 3: PARTIAL DIFFERENTIAL EQUATIONS

# ═══════════════════════════════════════

---

## 📌 SECTION A — SHORT ANSWER

### Q: Form Partial Differential Equations from Z = 2f(x² + y²)

**Answer:**

Given: Z = 2f(x² + y²) ... (1)

where f is an arbitrary function.

**Step 1:** Differentiate Z partially w.r.t. x:

$$p = \frac{\partial Z}{\partial x} = 2f'(x^2+y^2) \cdot 2x = 4x f'(x^2+y^2)$$

**Step 2:** Differentiate Z partially w.r.t. y:

$$q = \frac{\partial Z}{\partial y} = 2f'(x^2+y^2) \cdot 2y = 4y f'(x^2+y^2)$$

**Step 3:** Divide the two equations to eliminate f':

$$\frac{p}{q} = \frac{4xf'}{4yf'} = \frac{x}{y}$$

$$yp = xq$$

$$\boxed{yp - xq = 0}$$

This is the required partial differential equation.

---

### Q: Solve ∂²z/∂x² - ∂²z/∂x∂y = 0

**Answer:**

Let D = ∂/∂x and D' = ∂/∂y.

The equation is: (D² - DD')z = 0 → D(D - D')z = 0

**Auxiliary equation:** m(m - 1) = 0 → m = 0, m = 1

where m comes from treating D → m, D' → 1 → m·1 factors.

**General Solution:**

$$\boxed{z = \phi_1(y) + \phi_2(y + x)}$$

where φ₁ and φ₂ are arbitrary functions.

---

## 📌 SECTION B — LONG ANSWER

### Q4(a) [★★★]: Lagrange's Method for PDE:

### x²(y-z)p + y²(z-x)q = z²(x-y)

**Lagrange's Linear PDE:** Pp + Qq = R

Here: P = x²(y-z), Q = y²(z-x), R = z²(x-y)

**Lagrange's Auxiliary Equations:**

$$\frac{dx}{P} = \frac{dy}{Q} = \frac{dz}{R}$$

$$\frac{dx}{x^2(y-z)} = \frac{dy}{y^2(z-x)} = \frac{dz}{z^2(x-y)}$$

**Step 1:** Use the multiplier method. Choose multipliers 1/x², 1/y², 1/z²

Numerator: dx/x² + dy/y² + dz/z²

Denominator: (y-z) + (z-x) + (x-y) = 0

Since denominator = 0, we have:

$$\frac{dx}{x^2} + \frac{dy}{y^2} + \frac{dz}{z^2} = 0$$

Integrating:

$$-\frac{1}{x} - \frac{1}{y} - \frac{1}{z} = c_1$$

$$\Rightarrow \frac{1}{x} + \frac{1}{y} + \frac{1}{z} = c_1 \quad \text{...(i)}$$

**Step 2:** Choose multipliers 1/x, 1/y, 1/z

Numerator: dx/x + dy/y + dz/z

Denominator: x(y-z) + y(z-x) + z(x-y) = xy - xz + yz - yx + zx - zy = 0

Again denominator = 0:

$$\frac{dx}{x} + \frac{dy}{y} + \frac{dz}{z} = 0$$

Integrating:

$$\ln x + \ln y + \ln z = \ln c_2$$

$$xyz = c_2 \quad \text{...(ii)}$$

**General Solution:**

$$\boxed{F\left(\frac{1}{x}+\frac{1}{y}+\frac{1}{z},\; xyz\right) = 0}$$

Or equivalently: φ(1/x + 1/y + 1/z) = xyz

---

### Q4(b) [★★★★]: Solve the Heat Equation:

### ∂u/∂t = ∂²u/∂x², u(x,0) = 3 sin nπx, u(0,t)=0, u(1,t)=0

**Step 1:** Assume solution by separation of variables

$$u(x, t) = X(x) \cdot T(t)$$

**Step 2:** Substitute into the PDE:

$$X \cdot T' = X'' \cdot T$$

$$\frac{T'}{T} = \frac{X''}{X} = -\lambda^2 \quad (\text{separation constant, negative for bounded solutions})$$

**Step 3:** Solve ODE for X(x):

$$X'' + \lambda^2 X = 0$$

General solution: X(x) = A cos(λx) + B sin(λx)

**Apply BCs:**

- u(0,t) = 0 → X(0) = 0 → A = 0 → X(x) = B sin(λx)

- u(1,t) = 0 → X(1) = 0 → B sin(λ) = 0 → λ = nπ, n = 1,2,3,...

So: Xₙ(x) = sin(nπx)

**Step 4:** Solve ODE for T(t):

$$T' + \lambda^2 T = 0 \Rightarrow T' + n^2\pi^2 T = 0$$

$$T(t) = C_n e^{-n^2\pi^2 t}$$

**Step 5:** General solution by superposition:

$$u(x,t) = \sum_{n=1}^{\infty} C_n \sin(n\pi x) e^{-n^2\pi^2 t}$$

**Step 6:** Apply initial condition u(x,0) = 3 sin(πx)

Wait — the problem says u(x,0) = 3 sin nπx. Comparing:

$$\sum_{n=1}^{\infty} C_n \sin(n\pi x) = 3\sin(n\pi x)$$

By inspection: C₁ = 3, Cₙ = 0 for n ≠ 1

(If the IC is exactly 3 sin nπx for a fixed n, then only that term contributes)

**Step 7:** Final Solution:

$$\boxed{u(x,t) = 3\sin(n\pi x)\, e^{-n^2\pi^2 t}}$$

**Physical Interpretation:** The temperature distribution decays exponentially in time with a sinusoidal spatial profile.

---

### Q [★★★]: Charpit's Method for (p² + q²)y - qz = 0

**Step 1:** Let F(x, y, z, p, q) = (p² + q²)y - qz = 0

**Charpit's Auxiliary Equations:**

$$\frac{dp}{F_x + pF_z} = \frac{dq}{F_y + qF_z} = \frac{dz}{-pF_p - qF_q} = \frac{dx}{-F_p} = \frac{dy}{-F_q}$$

**Compute partial derivatives:**

- Fₓ = 0

- Fᵧ = p² + q²

- F_z = -q

- F_p = 2py

- F_q = 2qy - z

**Charpit's equations:**

$$\frac{dp}{0 + p(-q)} = \frac{dq}{(p^2+q^2) + q(-q)} = \frac{dz}{-2p^2y - q(2qy-z)} = \frac{dx}{-2py} = \frac{dy}{-(2qy-z)}$$

Simplifying:

$$\frac{dp}{-pq} = \frac{dq}{p^2} = \ldots$$

From first two: p dp = -q dq → p² + q² = constant = a² (say)

**Step 2:** From F = 0:

a²y - qz = 0 → q = a²y/z

**Step 3:** From p² + q² = a²:

p² = a² - q² = a² - a⁴y²/z²

p = a√(1 - a²y²/z²)

**Step 4:** Use dz = p dx + q dy:

This gives the complete integral by integrating:

$$\boxed{z^2 = a^2(x + b)^2 + a^2 y^2}$$

which is a complete integral with arbitrary constants a and b.

---

# ═══════════════════════════════════════

# UNIT 4: COMPLEX ANALYSIS — ANALYTIC FUNCTIONS

# ═══════════════════════════════════════

---

## 📌 SECTION A — SHORT ANSWER

### Q: State Cauchy-Riemann Equations

**Answer:**

If f(z) = u(x,y) + iv(x,y) is analytic at a point z = x + iy, then the **Cauchy-Riemann (C-R) equations** must be satisfied at that point:

$$\boxed{\frac{\partial u}{\partial x} = \frac{\partial v}{\partial y} \quad \text{and} \quad \frac{\partial u}{\partial y} = -\frac{\partial v}{\partial x}}$$

Or in short notation: **uₓ = vᵧ** and **uᵧ = -vₓ**

**Necessity:** If f(z) is differentiable at z₀, then C-R equations hold at z₀.

**Sufficiency:** If uₓ, uᵧ, vₓ, vᵧ exist, are continuous, and satisfy C-R equations in a region D, then f(z) is analytic in D.

**In polar form (z = re^{iθ}):**

$$\frac{\partial u}{\partial r} = \frac{1}{r}\frac{\partial v}{\partial \theta}, \quad \frac{\partial v}{\partial r} = -\frac{1}{r}\frac{\partial u}{\partial \theta}$$

---

### Q: Define Harmonic Function

**Answer:**

A real-valued function u(x,y) is called a **harmonic function** in a domain D if:

1. u has continuous second-order partial derivatives in D

2. u satisfies **Laplace's equation:**

$$\boxed{\nabla^2 u = \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} = 0}$$

**Theorem:** If f(z) = u + iv is analytic in a domain D, then both u and v are harmonic in D.

**Harmonic Conjugate:** If u is harmonic, the function v such that f = u + iv is analytic is called the **harmonic conjugate** of u.

---

### Q: Define Laurent Series

**Answer:**

If f(z) is analytic in the annular region R₁ < |z - z₀| < R₂, then f(z) can be expanded as:

$$\boxed{f(z) = \sum_{n=0}^{\infty} a_n(z-z_0)^n + \sum_{n=1}^{\infty} \frac{b_n}{(z-z_0)^n}}$$

where:

$$a_n = \frac{1}{2\pi i}\oint_C \frac{f(z)}{(z-z_0)^{n+1}}\,dz, \quad b_n = \frac{1}{2\pi i}\oint_C f(z)(z-z_0)^{n-1}\,dz$$

- The first sum (positive powers) is the **analytic part**

- The second sum (negative powers) is the **principal part**

- b₁ is the **residue** of f at z₀

**Types of Singularities:**

- b_n = 0 for all n: **Removable singularity**

- Only finitely many bₙ ≠ 0 (say up to bₘ): **Pole of order m**

- Infinitely many bₙ ≠ 0: **Essential singularity**

---

### Q: Define Residue of a Function

**Answer:**

The **residue** of f(z) at an isolated singularity z = z₀ is the coefficient of (z - z₀)⁻¹ in the Laurent expansion of f(z) around z₀. It is denoted by:

$$\text{Res}[f(z), z_0] = b_1$$

**Formulas to Calculate Residues:**

**1. Simple Pole (order 1):**

$$\text{Res}[f, z_0] = \lim_{z \to z_0}(z - z_0)f(z)$$

**2. Pole of Order m:**

$$\text{Res}[f, z_0] = \frac{1}{(m-1)!}\lim_{z \to z_0}\frac{d^{m-1}}{dz^{m-1}}\left[(z-z_0)^m f(z)\right]$$

**3. f = g/h with simple pole:**

$$\text{Res}[f, z_0] = \frac{g(z_0)}{h'(z_0)}$$

---

## 📌 SECTION B — LONG ANSWER

### Q5(a) [★★★★]: If f(z) is analytic with constant modulus, show f(z) is constant.

**Proof:**

Let f(z) = u + iv be analytic in a domain D, and |f(z)| = c (constant).

**Case 1: c = 0**

|f(z)| = 0 → f(z) = 0 everywhere → f is constant. ✓

**Case 2: c ≠ 0**

We have |f(z)|² = u² + v² = c² = constant.

**Step 1:** Differentiate partially w.r.t. x:

$$2u u_x + 2v v_x = 0 \Rightarrow u u_x + v v_x = 0 \quad \text{...(1)}$$

**Step 2:** Differentiate partially w.r.t. y:

$$2u u_y + 2v v_y = 0 \Rightarrow u u_y + v v_y = 0 \quad \text{...(2)}$$

**Step 3:** Apply C-R equations: uₓ = vᵧ, uᵧ = -vₓ

Substituting in (2): u(-vₓ) + v(uₓ) = 0

$$-u v_x + v u_x = 0 \quad \text{...(3)}$$

**Step 4:** Solve equations (1) and (3) simultaneously:

From (1): u uₓ + v vₓ = 0

From (3): v uₓ - u vₓ = 0

This is a linear system in uₓ and vₓ:

$$\begin{bmatrix} u & v \\ v & -u \end{bmatrix}\begin{bmatrix}u_x \\ v_x\end{bmatrix} = \begin{bmatrix}0 \\ 0\end{bmatrix}$$

**Determinant of coefficient matrix:** -u² - v² = -(u² + v²) = -c² ≠ 0

Since the determinant ≠ 0, the only solution is:

$$u_x = 0 \quad \text{and} \quad v_x = 0$$

**Step 5:** Similarly differentiating w.r.t. y: uᵧ = 0 and vᵧ = 0

**Step 6:** Since all partial derivatives are zero:

$$f'(z) = u_x + i v_x = 0 + 0 = 0$$

Therefore f'(z) = 0 everywhere in D, which means **f(z) = constant**. ∎

---

### Q5(b) [★★★★]: Find analytic function f(z) whose real part is:

### u = x³ - 3xy² + 3x² - 3y² + 1

**Method:** Use Milne-Thomson method

**Step 1:** Compute uₓ and uᵧ

$$u_x = 3x^2 - 3y^2 + 6x$$

$$u_y = -6xy - 6y$$

**Step 2:** Verify u is Harmonic (∇²u = 0)

$$u_{xx} = 6x + 6$$

$$u_{yy} = -6x - 6$$

$$u_{xx} + u_{yy} = 6x + 6 - 6x - 6 = 0 \checkmark$$

u is harmonic. ✓

**Step 3:** Apply Milne-Thomson Method

Replace x by z and y by 0:

$$\phi_1(z) = u_x\big|_{x=z, y=0} = 3z^2 - 0 + 6z = 3z^2 + 6z$$

$$\phi_2(z) = -u_y\big|_{x=z, y=0} = -(-6z\cdot0 - 6\cdot0) = 0$$

Wait, let me redo:

$$u_y = -6xy - 6y = -6y(x+1)$$

$$\phi_2(z) = -u_y\big|_{y=0} = 0$$

Hmm, that gives φ₂ = 0. Let me use the standard method of finding v by integration.

**Step 4:** Find v using C-R equations

From vᵧ = uₓ:

$$\frac{\partial v}{\partial y} = 3x^2 - 3y^2 + 6x$$

Integrating with respect to y:

$$v = 3x^2 y - y^3 + 6xy + g(x)$$

From vₓ = -uᵧ:

$$\frac{\partial v}{\partial x} = 6xy + 6y + g'(x)$$

$$-u_y = 6xy + 6y$$

Comparing: g'(x) = 0 → g(x) = constant = c

$$v = 3x^2y - y^3 + 6xy + c$$

**Step 5:** Write f(z) = u + iv

$$f(z) = (x^3 - 3xy^2 + 3x^2 - 3y^2 + 1) + i(3x^2y - y^3 + 6xy + c)$$

**Step 6:** Express in terms of z

Note: x³ - 3xy² = Re(z³), 3x²y - y³ = Im(z³)

And: 3x² - 3y² = Re(3z²), 6xy = Im(3z²)

$$\boxed{f(z) = z^3 + 3z^2 + 1 + ic}$$

---

### Q6(a) [★★★★★]: Apply Cauchy's Integral Formula to evaluate:

### ∮_C e²ᶻ/(z+1)⁴ dz, where C: |z| = 2

**Cauchy's Integral Formula (Generalized):**

$$\oint_C \frac{f(z)}{(z-z_0)^{n+1}}\,dz = \frac{2\pi i}{n!} f^{(n)}(z_0)$$

**Step 1:** Identify the function and singularity

The integrand is e²ᶻ/(z+1)⁴

Here: f(z) = e²ᶻ, z₀ = -1, n = 3 (since power is 4 = n+1)

**Step 2:** Check if z₀ is inside C

|z₀| = |-1| = 1 < 2 = |C| ✓ Yes, z₀ = -1 is inside C.

**Step 3:** Apply the formula

$$\oint_C \frac{e^{2z}}{(z+1)^4}\,dz = \frac{2\pi i}{3!} f'''(-1)$$

**Step 4:** Find f'''(z)

f(z) = e²ᶻ

f'(z) = 2e²ᶻ

f''(z) = 4e²ᶻ

f'''(z) = 8e²ᶻ

f'''(-1) = 8e⁻²

**Step 5:** Final Answer

$$\oint_C \frac{e^{2z}}{(z+1)^4}\,dz = \frac{2\pi i}{6} \cdot 8e^{-2} = \frac{8\pi i e^{-2}}{3}$$

$$\boxed{\oint_C \frac{e^{2z}}{(z+1)^4}\,dz = \frac{8\pi i}{3e^2}}$$

---

### Q6(b) [★★★★]: Show that ∫₀²π cos2θ/(1 - 2a cosθ + a²) dθ = 2πa²/(1-a²) for |a| < 1

**Step 1:** Substitute z = e^{iθ}, so dz = ie^{iθ}dθ → dθ = dz/(iz)

$$\cos\theta = \frac{z + z^{-1}}{2}, \quad \cos 2\theta = \frac{z^2 + z^{-2}}{2}$$

**Step 2:** Transform the denominator

$$1 - 2a\cos\theta + a^2 = 1 - a(z + z^{-1}) + a^2 = 1 - az - az^{-1} + a^2$$

Multiplying numerator and denominator by z:

$$= \frac{z - az^2 - a + a^2 z}{z} = \frac{-az^2 + (1+a^2)z - a}{z} = \frac{-(az-1)(z-a)}{z}$$

**Step 3:** Transform the integral

$$I = \oint_{|z|=1} \frac{\frac{z^2+z^{-2}}{2}}{\frac{-(az-1)(z-a)}{z}} \cdot \frac{dz}{iz}$$

$$= \oint_{|z|=1} \frac{z^2+z^{-2}}{2} \cdot \frac{z}{-(az-1)(z-a)} \cdot \frac{dz}{iz}$$

$$= \oint_{|z|=1} \frac{(z^4+1)}{2z^2} \cdot \frac{1}{-(az-1)(z-a)} \cdot \frac{dz}{i}$$

$$= \frac{1}{2i} \oint_{|z|=1} \frac{z^4+1}{-z^2(az-1)(z-a)}\,dz$$

$$= \frac{1}{2i} \oint_{|z|=1} \frac{z^4+1}{z^2(1-az)(z-a)}\,dz$$

**Step 4:** Find poles inside |z| = 1

- z = 0: pole of order 2 ✓ (|0| = 0 < 1)

- z = a: simple pole ✓ (|a| < 1 given)

- z = 1/a: |1/a| > 1 since |a| < 1 ✗ (outside)

**Step 5:** Compute Residues

Let f(z) = (z⁴+1) / [z²(1-az)(z-a)]

**Residue at z = a (simple pole):**

$$\text{Res}[f,a] = \lim_{z\to a}(z-a)f(z) = \frac{a^4+1}{a^2(1-a^2)}$$

**Residue at z = 0 (pole of order 2):**

$$\text{Res}[f,0] = \lim_{z\to 0}\frac{d}{dz}\left[z^2 \cdot \frac{z^4+1}{z^2(1-az)(z-a)}\right] = \lim_{z\to 0}\frac{d}{dz}\left[\frac{z^4+1}{(1-az)(z-a)}\right]$$

Using quotient rule at z = 0:

Let N = z⁴+1, D = (1-az)(z-a) = z - a - az² + a²z = (a²+1)z - a - az²

D at z=0: D(0) = -a

N at z=0: N(0) = 1

N' at z=0: 4z³ → 0

D' = (a²+1) - 2az → (a²+1) at z=0

$$\text{Res}[f,0] = \frac{N'D - ND'}{D^2}\bigg|_{z=0} = \frac{0 \cdot(-a) - 1 \cdot(a^2+1)}{a^2} = \frac{-(a^2+1)}{a^2}$$

**Step 6:** Apply Residue Theorem

$$I = \frac{1}{2i} \cdot 2\pi i \cdot \left[\frac{a^4+1}{a^2(1-a^2)} + \frac{-(a^2+1)}{a^2}\right]$$

$$= \pi \left[\frac{a^4+1}{a^2(1-a^2)} - \frac{a^2+1}{a^2}\right]$$

$$= \frac{\pi}{a^2}\left[\frac{a^4+1 - (a^2+1)(1-a^2)}{1-a^2}\right]$$

**Simplify numerator:**

$$(a^4+1) - (a^2+1-a^4-a^2) = a^4+1 - 1 + a^4 = 2a^4$$

$$I = \frac{\pi}{a^2} \cdot \frac{2a^4}{1-a^2} = \frac{2\pi a^2}{1-a^2}$$

$$\boxed{\int_0^{2\pi}\frac{\cos 2\theta}{1-2a\cos\theta+a^2}\,d\theta = \frac{2\pi a^2}{1-a^2}}$$ ✓

---

### Q6: Evaluate ∮_C (z²-z+1)/(z-1) dz, C: |z| = 1/2

**Step 1:** Find singularity: z = 1

**Step 2:** Check if inside C: |1| = 1 > 1/2 → z=1 is **outside** C

**Step 3:** Since f is analytic everywhere inside C, by Cauchy's Theorem:

$$\oint_C \frac{z^2 - z + 1}{z-1}\,dz = 0$$

(No singularities inside the contour)

---

### Q [★★★★]: Laurent Series of f(z) = z/[(z-1)(z-3)]

Find Laurent series in regions:

**(i) |z| < 1, (ii) 1 < |z| < 3, (iii) |z| > 3**

**Step 1:** Partial Fractions

$$\frac{z}{(z-1)(z-3)} = \frac{A}{z-1} + \frac{B}{z-3}$$

A = z/(z-3)|_{z=1} = 1/(1-3) = -1/2

B = z/(z-1)|_{z=3} = 3/(3-1) = 3/2

$$f(z) = \frac{-1/2}{z-1} + \frac{3/2}{z-3}$$

**Region (i): |z| < 1**

$$\frac{-1/2}{z-1} = \frac{1/2}{1-z} = \frac{1}{2}\sum_{n=0}^\infty z^n = \sum_{n=0}^\infty \frac{z^n}{2}$$

$$\frac{3/2}{z-3} = \frac{-1/2}{1-z/3} = -\frac{1}{2}\sum_{n=0}^\infty \frac{z^n}{3^n} = -\sum_{n=0}^\infty \frac{z^n}{2\cdot3^n}$$

$$\boxed{f(z) = \sum_{n=0}^\infty \frac{z^n}{2}\left(1 - \frac{1}{3^n}\right), \quad |z|<1}$$

**Region (ii): 1 < |z| < 3**

$$\frac{-1/2}{z-1} = \frac{-1/2}{z(1-1/z)} = \frac{-1}{2z}\sum_{n=0}^\infty \frac{1}{z^n} = -\sum_{n=0}^\infty \frac{1}{2z^{n+1}} = -\sum_{n=1}^\infty \frac{1}{2z^n}$$

$$\frac{3/2}{z-3} = -\frac{1/2}{1-z/3} = -\frac{1}{2}\sum_{n=0}^\infty \frac{z^n}{3^n}$$

$$\boxed{f(z) = -\sum_{n=1}^\infty \frac{1}{2z^n} - \sum_{n=0}^\infty \frac{z^n}{2\cdot3^n}, \quad 1<|z|<3}$$

**Region (iii): |z| > 3**

$$\frac{-1/2}{z-1} = -\sum_{n=0}^\infty \frac{1}{2z^{n+1}}$$

$$\frac{3/2}{z-3} = \frac{3/2}{z(1-3/z)} = \frac{3}{2z}\sum_{n=0}^\infty \frac{3^n}{z^n} = \sum_{n=0}^\infty \frac{3^{n+1}}{2z^{n+1}}$$

$$\boxed{f(z) = \sum_{n=0}^\infty \frac{3^{n+1} - 1}{2z^{n+1}} = \sum_{n=1}^\infty \frac{3^n - 1}{2z^n}, \quad |z|>3}$$

---

### Q [★★★★★]: Residue Theorem — Evaluate ∫_{-∞}^{∞} dx/[(x²+9)(x²+16)]

**Step 1:** Consider the contour integral of f(z) = 1/[(z²+9)(z²+16)] over the semicircular contour (upper half-plane).

**Step 2:** Find poles in upper half-plane

Poles: z = ±3i, z = ±4i

In upper half-plane (Im(z) > 0): **z = 3i** and **z = 4i**

**Step 3:** Compute Residues

**At z = 3i (simple pole):**

$$\text{Res}[f, 3i] = \frac{1}{(z+3i)(z^2+16)}\bigg|_{z=3i} = \frac{1}{6i(9i^2+16)} = \frac{1}{6i(-9+16)} = \frac{1}{6i \cdot 7} = \frac{1}{42i}$$

**At z = 4i (simple pole):**

$$\text{Res}[f, 4i] = \frac{1}{(z^2+9)(z+4i)}\bigg|_{z=4i} = \frac{1}{(-16+9)(8i)} = \frac{1}{-7 \cdot 8i} = \frac{-1}{56i}$$

**Step 4:** Apply Residue Theorem

$$\oint_C f(z)\,dz = 2\pi i \left[\frac{1}{42i} + \frac{-1}{56i}\right] = 2\pi i \cdot \frac{1}{i}\left[\frac{1}{42} - \frac{1}{56}\right]$$

$$= 2\pi\left[\frac{4-3}{168}\right] = 2\pi \cdot \frac{1}{168} = \frac{\pi}{84}$$

**Step 5:** As R → ∞, the integral over the semicircular arc → 0

Therefore:

$$\boxed{\int_{-\infty}^{\infty}\frac{dx}{(x^2+9)(x^2+16)} = \frac{\pi}{84}}$$

---

### Q [★★★]: Show f(z) = √|xy| satisfies C-R at origin but is NOT analytic there

**Given:** f(z) = √|xy| at z = 0

f(0,0) = 0, f(x,y) = √|xy|

**Step 1:** Compute partial derivatives at (0,0) using definition

$$u_x(0,0) = \lim_{h\to 0}\frac{u(h,0) - u(0,0)}{h} = \lim_{h\to 0}\frac{\sqrt{|h\cdot 0|}-0}{h} = \lim_{h\to 0}\frac{0}{h} = 0$$

$$u_y(0,0) = \lim_{k\to 0}\frac{u(0,k)-u(0,0)}{k} = 0$$

Since f is real, v = 0, so vₓ = vᵧ = 0.

**Step 2:** Check C-R equations at origin:

uₓ = 0 = vᵧ ✓ and uᵧ = 0 = -vₓ ✓

**C-R equations are satisfied at origin!**

**Step 3:** Show f is NOT differentiable at origin

$$f'(0) = \lim_{z\to 0}\frac{f(z)-f(0)}{z-0} = \lim_{(x,y)\to(0,0)}\frac{\sqrt{|xy|}}{x+iy}$$

Along y = mx:

$$= \lim_{x\to 0}\frac{\sqrt{|mx^2|}}{x+imx} = \lim_{x\to 0}\frac{|x|\sqrt{|m|}}{x(1+im)} = \frac{\pm\sqrt{|m|}}{1+im}$$

This depends on m → the limit is **not unique** → f is **NOT differentiable** at origin.

**Hence f is NOT analytic at origin.** ∎

---

# ═══════════════════════════════════════

# UNIT 5: BILINEAR TRANSFORMATIONS & CONFORMAL MAPPING

# ═══════════════════════════════════════

---

### Q8(b) [★★★★]: Find transformation mapping z-plane points -1, i, 1 to w-plane points 1, i, -1

**Bilinear (Möbius) Transformation:**

$$w = \frac{az+b}{cz+d}$$

**Method:** Use cross-ratio formula. The cross-ratio is preserved under bilinear transformation:

$$(w, w_1, w_2, w_3) = (z, z_1, z_2, z_3)$$

$$\frac{(w-w_1)(w_2-w_3)}{(w-w_3)(w_2-w_1)} = \frac{(z-z_1)(z_2-z_3)}{(z-z_3)(z_2-z_1)}$$

**Given:** z₁ = -1, z₂ = i, z₃ = 1; w₁ = 1, w₂ = i, w₃ = -1

**Step 1:** Substitute into cross-ratio formula

$$\frac{(w-1)(i-(-1))}{(w-(-1))(i-1)} = \frac{(z-(-1))(i-1)}{(z-1)(i-(-1))}$$

$$\frac{(w-1)(i+1)}{(w+1)(i-1)} = \frac{(z+1)(i-1)}{(z-1)(i+1)}$$

**Step 2:** Cross multiply

$$(w-1)(i+1)^2(z-1) = (z+1)(i-1)^2(w+1)$$

**Compute:** (i+1)² = i²+2i+1 = -1+2i+1 = 2i

(i-1)² = i²-2i+1 = -1-2i+1 = -2i

$$(w-1)(2i)(z-1) = (z+1)(-2i)(w+1)$$

Divide both sides by 2i:

$$(w-1)(z-1) = -(z+1)(w+1)$$

**Step 3:** Expand

$$wz - w - z + 1 = -wz - w + z(-1) - z - 1$$

Wait, let me expand carefully:

LHS: (w-1)(z-1) = wz - w - z + 1

RHS: -(z+1)(w+1) = -(wz + z + w + 1) = -wz - z - w - 1

Setting LHS = RHS:

$$wz - w - z + 1 = -wz - z - w - 1$$

$$wz + 1 = -wz - 1$$

$$2wz = -2$$

$$wz = -1$$

$$\boxed{w = \frac{-1}{z}}$$

**Verification:**

- z = -1: w = -1/(-1) = 1 ✓

- z = i: w = -1/i = -1/i · i/i = i ✓

- z = 1: w = -1/1 = -1 ✓

---

### Q: Complex Potential — If w = φ + iψ represents complex potential and ψ = x² - y² + x/(x²+y²), find φ

**Step 1:** ψ = x² - y² + x/(x²+y²)

**Step 2:** Find φ using C-R equations: φₓ = ψᵧ, φᵧ = -ψₓ

**Compute ψₓ:**

$$\psi_x = 2x + \frac{(x^2+y^2) - x \cdot 2x}{(x^2+y^2)^2} = 2x + \frac{y^2-x^2}{(x^2+y^2)^2}$$

**Compute ψᵧ:**

$$\psi_y = -2y + \frac{-2xy}{(x^2+y^2)^2} = -2y - \frac{2xy}{(x^2+y^2)^2}$$

**Step 3:** φₓ = ψᵧ:

$$\phi_x = -2y - \frac{2xy}{(x^2+y^2)^2}$$

**Integrate w.r.t. x:**

$$\phi = -2xy - \frac{-1}{(x^2+y^2)} \cdot (-y) + g(y)$$

Hmm, let me integrate more carefully using the result:

∫ 2xy/(x²+y²)² dx: let u = x²+y², du = 2x dx:

= ∫ y/u² du = -y/u = -y/(x²+y²)

So:

$$\phi = -2xy + \frac{y}{x^2+y^2} + g(y)$$

**Step 4:** Use φᵧ = -ψₓ to find g(y):

$$\phi_y = -2x + \frac{(x^2+y^2)-y\cdot2y}{(x^2+y^2)^2} + g'(y) = -2x + \frac{x^2-y^2}{(x^2+y^2)^2} + g'(y)$$

$$-\psi_x = -2x - \frac{y^2-x^2}{(x^2+y^2)^2} = -2x + \frac{x^2-y^2}{(x^2+y^2)^2}$$

Comparing: g'(y) = 0 → g(y) = C (constant)

**Result:**

$$\boxed{\phi = -2xy + \frac{y}{x^2+y^2} + C}$$

---

# ═══════════════════════════════════════

# UNIT 6: WAVE EQUATION & ADDITIONAL PROBLEMS

# ═══════════════════════════════════════

---

### Q4(a) [★★★★]: Wave Equation — Stretched String Problem

**Problem:** A tightly stretched string of length l is fastened at ends. Initially at rest in equilibrium at y = a sin³(πx/l). Released at t=0. Find displacement y(x,t).

**Governing Equation:**

$$\frac{\partial^2 y}{\partial t^2} = c^2 \frac{\partial^2 y}{\partial x^2}$$

**Boundary Conditions:** y(0,t) = 0, y(l,t) = 0

**Initial Conditions:** y(x,0) = a sin³(πx/l), yₜ(x,0) = 0

**Step 1:** General solution by separation of variables

$$y(x,t) = \sum_{n=1}^{\infty}\sin\left(\frac{n\pi x}{l}\right)\left[A_n\cos\left(\frac{n\pi ct}{l}\right) + B_n\sin\left(\frac{n\pi ct}{l}\right)\right]$$

**Step 2:** Apply yₜ(x,0) = 0

$$y_t(x,0) = \sum_{n=1}^\infty \sin\left(\frac{n\pi x}{l}\right)\left[\frac{n\pi c}{l}B_n\right] = 0 \Rightarrow B_n = 0$$

**Step 3:** Apply y(x,0) = a sin³(πx/l)

Use identity: **sin³θ = (3sinθ - sin3θ)/4**

$$a\sin^3\left(\frac{\pi x}{l}\right) = a\cdot\frac{3\sin(\pi x/l) - \sin(3\pi x/l)}{4}$$

$$= \frac{3a}{4}\sin\left(\frac{\pi x}{l}\right) - \frac{a}{4}\sin\left(\frac{3\pi x}{l}\right)$$

**Comparing with:** ∑ Aₙ sin(nπx/l):

$$A_1 = \frac{3a}{4}, \quad A_3 = -\frac{a}{4}, \quad A_n = 0 \text{ otherwise}$$

**Step 4:** Final Solution

$$\boxed{y(x,t) = \frac{3a}{4}\sin\left(\frac{\pi x}{l}\right)\cos\left(\frac{\pi ct}{l}\right) - \frac{a}{4}\sin\left(\frac{3\pi x}{l}\right)\cos\left(\frac{3\pi ct}{l}\right)}$$

---

### Q4(b) [★★★★]: Insulated Rod — Heat Equation with Non-Homogeneous BCs

**Problem:** Insulated rod of length l, ends at 0°C and 100°C (steady state). Then B end suddenly reduced to 0°C. Find T(x,t).

**Step 1:** Find Steady-State Solution

When BCs are T(0) = 0 and T(l) = 100:

The steady state satisfies d²v/dx² = 0 → v = Ax + B

v(0) = 0 → B = 0

v(l) = 100 → A = 100/l

$$v(x) = \frac{100x}{l}$$

**Step 2:** Set up Transient Solution

Let T(x,t) = v(x) + u(x,t)

Where u satisfies: ∂u/∂t = k ∂²u/∂x²

With homogeneous BCs: u(0,t) = 0, u(l,t) = 0

Initial condition: T(x,0) = v(x) + u(x,0) = 100x/l

So u(x,0) = 0 - 100x/l... wait. Actually:

New problem: T(0,t) = 0, T(l,t) = 0, T(x,0) = 100x/l (the previous steady state)

**Step 3:** General solution

$$u(x,t) = \sum_{n=1}^\infty B_n \sin\left(\frac{n\pi x}{l}\right) e^{-n^2\pi^2kt/l^2}$$

**Step 4:** Find Bₙ from initial condition u(x,0) = 100x/l

$$B_n = \frac{2}{l}\int_0^l \frac{100x}{l}\sin\left(\frac{n\pi x}{l}\right)dx$$

$$= \frac{200}{l^2}\int_0^l x\sin\left(\frac{n\pi x}{l}\right)dx$$

Integrating by parts: ∫x sin(nπx/l)dx = -xl cos(nπx/l)/(nπ) + l²sin(nπx/l)/(n²π²)

$$B_n = \frac{200}{l^2}\left[-\frac{xl\cos(n\pi x/l)}{n\pi} + \frac{l^2\sin(n\pi x/l)}{n^2\pi^2}\right]_0^l$$

$$= \frac{200}{l^2}\left[-\frac{l^2\cos(n\pi)}{n\pi} + 0\right] = \frac{200}{l^2}\cdot\frac{-l^2(-1)^n}{n\pi}$$

$$= \frac{200(-1)^{n+1}}{n\pi}$$

**Step 5:** Final Answer

$$\boxed{T(x,t) = \frac{200}{\pi}\sum_{n=1}^\infty \frac{(-1)^{n+1}}{n}\sin\left(\frac{n\pi x}{l}\right)e^{-n^2\pi^2kt/l^2}}$$

---

# ═══════════════════════════════════════

# UNIT 7: ADDITIONAL EXAM PROBLEMS (From Scanned PDFs)

# ═══════════════════════════════════════

---

### Q [★★★★]: Find the Laplace Transform of t cos at

**Step 1:** Formula for L{cos at}

$$L\{\cos at\} = \frac{s}{s^2 + a^2}$$

**Step 2:** Apply multiplication by t property: L{t f(t)} = -d/ds F(s)

$$L\{t \cos at\} = -\frac{d}{ds}\left[ \frac{s}{s^2 + a^2} \right]$$

**Step 3:** Differentiate using Quotient Rule

$$= -\left[ \frac{1 \cdot (s^2 + a^2) - s \cdot (2s)}{(s^2 + a^2)^2} \right]$$

$$= -\left[ \frac{s^2 + a^2 - 2s^2}{(s^2 + a^2)^2} \right] = -\left[ \frac{a^2 - s^2}{(s^2 + a^2)^2} \right]$$

$$\boxed{L\{t \cos at\} = \frac{s^2 - a^2}{(s^2 + a^2)^2}}$$

---

### Q [★★★★★]: Solve y''' + 2y'' - y' - 2y = 0 given y(0)=0, y'(0)=0, y''(0)=6 using Laplace transforms

**Step 1:** Take Laplace transform of both sides. Let L{y(t)} = Y(s)

- L{y'''} = s³Y - s²y(0) - sy'(0) - y''(0) = s³Y - 6

- L{2y''} = 2[s²Y - sy(0) - y'(0)] = 2s²Y

- L{y'} = sY - y(0) = sY

- L{2y} = 2Y

**Step 2:** Substitute into equation

$$(s^3Y - 6) + 2s^2Y - sY - 2Y = 0$$

$$Y(s^3 + 2s^2 - s - 2) = 6$$

**Step 3:** Factor the polynomial

$$s^2(s + 2) - 1(s + 2) = (s^2 - 1)(s + 2) = (s - 1)(s + 1)(s + 2)$$

$$Y(s) = \frac{6}{(s - 1)(s + 1)(s + 2)}$$

**Step 4:** Partial Fractions

$$\frac{6}{(s - 1)(s + 1)(s + 2)} = \frac{A}{s - 1} + \frac{B}{s + 1} + \frac{C}{s + 2}$$

- $A = \frac{6}{(1 + 1)(1 + 2)} = \frac{6}{6} = 1$

- $B = \frac{6}{(-1 - 1)(-1 + 2)} = \frac{6}{-2} = -3$

- $C = \frac{6}{(-2 - 1)(-2 + 1)} = \frac{6}{3} = 2$

**Step 5:** Inverse Laplace Transform

$$Y(s) = \frac{1}{s - 1} - \frac{3}{s + 1} + \frac{2}{s + 2}$$

$$\boxed{y(t) = e^t - 3e^{-t} + 2e^{-2t}}$$

---

### Q [★★★★★]: Find eigenvalues and eigenvectors of A = [1 1 3; 1 5 1; 3 1 1]

**Step 1:** Characteristic Equation: det(A - λI) = 0

$$\lambda^3 - S_1\lambda^2 + S_2\lambda - S_3 = 0$$

- $S_1 = \text{Trace} = 1 + 5 + 1 = 7$

- $S_2 = \text{Sum of principal minors} = (5-1) + (1-9) + (5-1) = 4 - 8 + 4 = 0$

- $S_3 = \text{det}(A) = 1(5-1) - 1(1-3) + 3(1-15) = 4 + 2 - 42 = -36$

Char. Eq: **λ³ - 7λ² - 36 = 0**

**Step 2:** Find roots (eigenvalues)

By inspection, λ = -2 is a root (-8 - 28 + 36 = 0).

Dividing by (λ+2) gives λ² - 9λ + 18 = 0 → (λ-3)(λ-6) = 0

Eigenvalues: **λ₁ = -2, λ₂ = 3, λ₃ = 6**

**Step 3:** Find Eigenvectors

**For λ = -2:** Solve (A + 2I)X = 0

$$\begin{bmatrix} 3 & 1 & 3 \\ 1 & 7 & 1 \\ 3 & 1 & 3 \end{bmatrix} \begin{bmatrix} x \\ y \\ z \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ 0 \end{bmatrix}$$

$3x + y + 3z = 0$ and $x + 7y + z = 0$

Solving these: $y = 0$, $x = -z$. Let $z = -1 \Rightarrow X_1 = \begin{bmatrix} 1 \\ 0 \\ -1 \end{bmatrix}$

**For λ = 3:** Solve (A - 3I)X = 0

$$\begin{bmatrix} -2 & 1 & 3 \\ 1 & 2 & 1 \\ 3 & 1 & -2 \end{bmatrix} \begin{bmatrix} x \\ y \\ z \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ 0 \end{bmatrix}$$

$-2x + y + 3z = 0$ and $x + 2y + z = 0$

Using cross-multiplication: $\frac{x}{1-6} = \frac{-y}{-2-3} = \frac{z}{-4-1} \Rightarrow \frac{x}{-5} = \frac{-y}{-5} = \frac{z}{-5} \Rightarrow \frac{x}{1} = \frac{y}{-1} = \frac{z}{1}$

$X_2 = \begin{bmatrix} 1 \\ -1 \\ 1 \end{bmatrix}$

**For λ = 6:** Solve (A - 6I)X = 0

$$\begin{bmatrix} -5 & 1 & 3 \\ 1 & -1 & 1 \\ 3 & 1 & -5 \end{bmatrix} \begin{bmatrix} x \\ y \\ z \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ 0 \end{bmatrix}$$

$-5x + y + 3z = 0$ and $x - y + z = 0$

$\frac{x}{1+3} = \frac{-y}{-5-3} = \frac{z}{5-1} \Rightarrow \frac{x}{4} = \frac{y}{8} = \frac{z}{4} \Rightarrow \frac{x}{1} = \frac{y}{2} = \frac{z}{1}$

$X_3 = \begin{bmatrix} 1 \\ 2 \\ 1 \end{bmatrix}$

$$\boxed{X_1 = \begin{bmatrix} 1 \\ 0 \\ -1 \end{bmatrix}, X_2 = \begin{bmatrix} 1 \\ -1 \\ 1 \end{bmatrix}, X_3 = \begin{bmatrix} 1 \\ 2 \\ 1 \end{bmatrix}}$$

---

### Q [★★★★]: Find A⁸ if A = [1 2; 2 -1] using Cayley-Hamilton Theorem

**Step 1:** Find Characteristic Equation

$$\det(A - \lambda I) = (1-\lambda)(-1-\lambda) - 4 = -(1-\lambda^2) - 4 = \lambda^2 - 1 - 4 = \lambda^2 - 5$$

Characteristic equation: **λ² - 5 = 0**

**Step 2:** Apply Cayley-Hamilton

A satisfies its own characteristic eq: **A² = 5I**

**Step 3:** Find A⁸

$$A^4 = (A^2)^2 = (5I)^2 = 25I$$

$$A^8 = (A^4)^2 = (25I)^2 = 625I$$

$$\boxed{A^8 = \begin{bmatrix} 625 & 0 \\ 0 & 625 \end{bmatrix}}$$

---

### Q [★★★]: Form a partial differential equation from Z = f(x+at) + g(x-at)

**Step 1:** Differentiate with respect to x

$p = \frac{\partial Z}{\partial x} = f'(x+at) + g'(x-at)$

$r = \frac{\partial^2 Z}{\partial x^2} = f''(x+at) + g''(x-at)$

**Step 2:** Differentiate with respect to t

$q = \frac{\partial Z}{\partial t} = a f'(x+at) - a g'(x-at)$

$t = \frac{\partial^2 Z}{\partial t^2} = a^2 f''(x+at) + a^2 g''(x-at)$

**Step 3:** Substitute r into t

$$t = a^2[f''(x+at) + g''(x-at)] = a^2 r$$

$$\boxed{\frac{\partial^2 Z}{\partial t^2} = a^2 \frac{\partial^2 Z}{\partial x^2}} \quad \text{(This is the 1D Wave Equation)}$$

---

### Q [★★★]: Solve ∂²z/∂x² - ∂²z/∂x∂y - 6∂²z/∂y² = 0

**Step 1:** Write in operator form (D = ∂/∂x, D' = ∂/∂y)

$$(D^2 - DD' - 6D'^2)z = 0$$

**Step 2:** Auxiliary Equation (put D = m, D' = 1)

$$m^2 - m - 6 = 0$$

$$(m - 3)(m + 2) = 0 \Rightarrow m = 3, -2$$

**Step 3:** General Solution

$$\boxed{z = \phi_1(y + 3x) + \phi_2(y - 2x)}$$

---

### Q [★★★★]: Evaluate ∮_C sin(z)/(z - π/4)² dz, |z|=1

**Step 1:** Identify singularity

$z_0 = \pi/4 \approx 0.785$, which lies inside the circle |z| = 1.

**Step 2:** Apply Cauchy's Integral Formula for Derivatives

$$\oint_C \frac{f(z)}{(z-z_0)^{n+1}} dz = \frac{2\pi i}{n!} f^{(n)}(z_0)$$

Here, f(z) = sin(z), n = 1, z₀ = π/4

**Step 3:** Evaluate

$f'(z) = \cos(z)$

$f'(\pi/4) = \cos(\pi/4) = 1/\sqrt{2}$

$$\oint_C \frac{\sin z}{(z-\pi/4)^2} dz = \frac{2\pi i}{1!} \left(\frac{1}{\sqrt{2}}\right) = \sqrt{2}\pi i$$

$$\boxed{\text{Answer} = \sqrt{2}\pi i}$$

---

### Q [★★★★]: Find analytic function f(z) = u + iv such that v(r,θ) = r²cos 2θ - r cos θ + 2

**Step 1:** Use Polar C-R Equations

$$u_r = \frac{1}{r} v_\theta \quad \text{and} \quad v_r = -\frac{1}{r} u_\theta$$

Given: $v = r^2\cos 2\theta - r\cos\theta + 2$

$v_r = 2r\cos 2\theta - \cos\theta$

$v_\theta = -2r^2\sin 2\theta + r\sin\theta$

**Step 2:** Find u

$u_r = \frac{1}{r} v_\theta = -2r\sin 2\theta + \sin\theta$

Integrate w.r.t r:

$$u = -r^2\sin 2\theta + r\sin\theta + g(\theta)$$

**Step 3:** Differentiate u w.r.t θ to find g(θ)

$u_\theta = -2r^2\cos 2\theta + r\cos\theta + g'(\theta)$

But from C-R: $u_\theta = -r v_r = -r(2r\cos 2\theta - \cos\theta) = -2r^2\cos 2\theta + r\cos\theta$

Comparing both: $g'(\theta) = 0 \Rightarrow g(\theta) = C$

$$u = -r^2\sin 2\theta + r\sin\theta + C$$

**Step 4:** Construct f(z)

$f(z) = u + iv = (-r^2\sin 2\theta + r\sin\theta + C) + i(r^2\cos 2\theta - r\cos\theta + 2)$

$f(z) = i(r^2\cos 2\theta + i r^2\sin 2\theta) - i(r\cos\theta + i r\sin\theta) + C + 2i$

$f(z) = i r^2 e^{2i\theta} - i r e^{i\theta} + c'$

$$\boxed{f(z) = i z^2 - i z + c'}$$

---

### Q [★★★★]: Evaluate ∫_0^{2+i} (\bar{z})² dz along the real axis to 2 and then vertically to 2+i

**Path 1 (C₁):** Along real axis from (0,0) to (2,0)

$z = x \Rightarrow dz = dx, \bar{z} = x$. Limits: $x = 0$ to $2$

$$\int_{C_1} (\bar{z})^2 dz = \int_0^2 x^2 dx = \left[\frac{x^3}{3}\right]_0^2 = \frac{8}{3}$$

**Path 2 (C₂):** Vertically from (2,0) to (2,1)

$z = 2 + iy \Rightarrow dz = i\,dy, \bar{z} = 2 - iy$. Limits: $y = 0$ to $1$

$$\int_{C_2} (\bar{z})^2 dz = \int_0^1 (2-iy)^2 i\,dy = i \int_0^1 (4 - 4iy - y^2) dy$$

$$= i \left[4y - 2iy^2 - \frac{y^3}{3}\right]_0^1 = i \left(4 - 2i - \frac{1}{3}\right) = i \left(\frac{11}{3} - 2i\right) = 2 + \frac{11}{3}i$$

**Total Integral:**

$$\boxed{\int_C = \frac{8}{3} + 2 + \frac{11}{3}i = \frac{14}{3} + \frac{11}{3}i}$$

---

### Q [★★★★]: Find Laurent expansion of f(z) = 1/[(z-1)(z+3)] in the region 1 < |z| < 3

**Step 1:** Partial Fractions

$$f(z) = \frac{1}{(z-1)(z+3)} = \frac{1/4}{z-1} - \frac{1/4}{z+3}$$

**Step 2:** Expand in given region (1 < |z| < 3)

Since |z| > 1, expand first term in powers of 1/z:

$$\frac{1/4}{z-1} = \frac{1/4}{z(1 - 1/z)} = \frac{1}{4z} \sum_{n=0}^\infty \frac{1}{z^n} = \sum_{n=0}^\infty \frac{1}{4z^{n+1}}$$

Since |z| < 3, expand second term in powers of z/3:

$$-\frac{1/4}{z+3} = -\frac{1/4}{3(1 + z/3)} = -\frac{1}{12} \sum_{n=0}^\infty (-1)^n \left(\frac{z}{3}\right)^n = \sum_{n=0}^\infty \frac{(-1)^{n+1}}{4 \cdot 3^{n+1}} z^n$$

**Step 3:** Combine

$$\boxed{f(z) = \sum_{n=1}^\infty \frac{1}{4z^n} + \sum_{n=0}^\infty \frac{(-1)^{n+1}}{4 \cdot 3^{n+1}} z^n}$$

---

# ═══════════════════════════════════════

# 🎯 MOST IMPORTANT QUESTIONS (EXAM PREDICTION)

# ═══════════════════════════════════════

Based on frequency analysis across all papers:

## ⭐⭐⭐⭐⭐ 5-Star Priority (100% likely to appear)

| # | Topic | Type | Marks |

|---|-------|------|-------|

| 1 | Reduce matrix to Normal Form + find rank | Long | 12M |

| 2 | Investigate λ, μ for system of equations (no/unique/infinite solutions) | Long | 12M |

| 3 | Laplace Transform of t sin 2t and piecewise function | Long | 12M |

| 4 | Solve ODE using Laplace (y''+2y'+y=cost) | Long | 12M |

| 5 | Cauchy's Integral Formula evaluation | Long | 12M |

| 6 | Eigenvalues and Eigenvectors of 3×3 matrix | Long | 12M |

## ⭐⭐⭐⭐ 4-Star Priority (Very likely)

| # | Topic |

|---|-------|

| 7 | Analytic function with constant modulus → f is constant |

| 8 | Find analytic function given real/imaginary part |

| 9 | Bilinear transformation mapping 3 points |

| 10 | Contour integral (cos2θ type) using residue theorem |

| 11 | Laurent Series in different annular regions |

| 12 | Cayley-Hamilton theorem verification |

## ⭐⭐⭐ 3-Star Priority (Likely)

| # | Topic |

|---|-------|

| 13 | Lagrange's PDE method |

| 14 | Charpit's method |

| 15 | Heat equation (separation of variables) |

| 16 | Wave equation (vibrating string) |

| 17 | Convolution theorem |

---

# ═══════════════════════════════════════

# QUICK REFERENCE FORMULAS

# ═══════════════════════════════════════

## Laplace Transform Table

| f(t) | L{f(t)} = F(s) |

|------|----------------|

| 1 | 1/s |

| t | 1/s² |

| tⁿ | n!/s^{n+1} |

| eᵃᵗ | 1/(s-a) |

| sin at | a/(s²+a²) |

| cos at | s/(s²+a²) |

| sinh at | a/(s²-a²) |

| cosh at | s/(s²-a²) |

| eᵃᵗ f(t) | F(s-a) — First Shifting |

| f(t-a)u(t-a) | e^{-as}F(s) — Second Shifting |

| t f(t) | -F'(s) |

| tⁿ f(t) | (-1)ⁿ Fⁿ(s) |

| f(t)/t | ∫_s^∞ F(u)du |

| f'(t) | sF(s)-f(0) |

| f''(t) | s²F(s)-sf(0)-f'(0) |

| f*g (convolution) | F(s)·G(s) |

## Key Matrix Formulas

| Formula | Expression |

|---------|------------|

| Characteristic equation | det(A - λI) = 0 |

| Cayley-Hamilton | A satisfies its own characteristic eq. |

| Rank | Max linearly independent rows/cols |

| Normal Form of rank r | [Iᵣ 0; 0 0] |

## Complex Analysis Key Formulas

| Formula | Expression |

|---------|------------|

| Cauchy's Theorem | ∮_C f(z)dz = 0 (f analytic inside C) |

| Cauchy's Integral Formula | ∮ f(z)/(z-z₀)ⁿ⁺¹ dz = 2πi/n! · f⁽ⁿ⁾(z₀) |

| Residue Theorem | ∮ f(z)dz = 2πi × (sum of residues) |

| Simple pole residue | lim(z→z₀)(z-z₀)f(z) |

| Order m pole residue | 1/(m-1)! · d^{m-1}/dz^{m-1}[(z-z₀)ᵐf(z)] at z₀ |

| Real integral (∫_{-∞}^∞) | 2πi × (sum of residues in upper half-plane) |

---

*Good luck in your M2 exam today, Sannith! 🎯 You've got this! 💪*
