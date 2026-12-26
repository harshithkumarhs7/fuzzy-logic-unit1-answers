# Unit-I Question Bank Answers: Introduction of Fuzzy Logic

> **Prepared from [`resources/`](./resources/) (extracted from `resource.zip`) (10 lecture-note PDFs, handwritten pp. `[1]`–`[45]`, largely following T. J. Ross, *Fuzzy Logic with Engineering Applications*).**
>
> **Notation convention used in the source PDFs:** A fuzzy set is denoted with a tilde understrike ($\underset{\sim}{A}$), its membership function is $\mu_{\underset{\sim}{A}}(x) \in [0, 1]$, its complement is $\overline{\underset{\sim}{A}}$, and a classical (crisp) set uses $A$ with characteristic function $\chi_A(x) \in \{0, 1\}$. Items that are **not explicitly worked out** in `resource.zip` (e.g., Q11, Q13, Q19, Q21, Q24, and the general algebraic proof in Q22/Q27) are clearly marked and constructed using the exact definitions and notation from the resource PDFs.

---

## Resource File Key (Short Codes Used Below)

| Code | PDF File in `resources/` | Handwritten Pages |
|---|---|---|
| `[00]` | `00.   INTRODUCTION OF FUZZY LOGIC.pdf` | `[1]`–`[8]` (8 pp.) |
| `[01]` | `01.    UNIT-  I   INTRODUCTION.pdf` | `[1]`–`[14]` (14 pp.) |
| `[02]` | `02.  FUZZY SETS & MEMBERSHIP.pdf` | `[15]`–`[20]` (6 pp.) |
| `[03]` | `03.   EXAMPLES OF FUZZY SETS.pdf` | `[19]`–`[30]` + 4 unnumbered pp. (16 pp.) |
| `[04]` | `04.   MEMBERSHIP FUNCTION.pdf` | `[19]`–`[30]` (12 pp.; subset of `[03]`) |
| `[05]` | `05.   SETS AS POINT IN HYPERCUBES.pdf` | `[28]`–`[44]` (17 pp.) |
| `[1]` | `1.    CLASSICAL SETS & FUZZY SETS.pdf` | `[1]`–`[11]` (11 pp.) |
| `[2]` | `2.     MAPPINGS OF CLASSICAL SETS TO FUNCTIONS.pdf` | `[12]`–`[15]` (4 pp.) |
| `[3]` | `3.   FUZZY SETS.pdf` | `[16]`–`[27]` (12 pp.) |
| `[4]` | `4.   PROBLEMS OF FUZZY SETS.pdf` | `[27]`–`[45]` (19 pp.) |

---

## Q1. What is ambiguity?

*Source: `[01]` p. 5, p. 14; `[00]` p. 2.*

In the resource notes, **ambiguity** is listed as a distinct form of uncertainty characterized as **"too many choices, contradictory"** (`[01]` p. 5).

- Unlike *fuzziness* (lack of sharpness or imprecise boundaries) or *ignorance* (lack of knowledge), ambiguity arises when a statement, symbol, measurement, or situation admits **multiple competing or conflicting interpretations**—making it unclear which single meaning or choice applies.
- In `[01]` p. 14, fuzzy sets are noted to represent *vagueness and fuzziness*, while other mathematical frameworks handle uncertainties arising from *ambiguity, nonspecificity, beliefs, and ignorance*.
- **Example:** In linguistic terms, the word *"bank"* (riverbank vs. financial bank) or conflicting sensor readings describing the same state are ambiguous; in `[00]` p. 2, fuzzy logic systems are noted to still produce acceptable, definite outputs even when given incomplete, ambiguous, distorted, or inaccurate inputs.

---

## Q2. Write two differences between "possibility" and "probability".

*Source: `[01]` p. 4, p. 6; `[05]` p. 5.*

Bruno de Finetti (1974), quoted in `[01]` p. 6, states:
> *"The logic of certainty furnishes us with the range of possibility (and the possible has no gradations), probability is an additional notion that one applies within the range of possibility, thus giving rise to graduations ('more or less' probable) that are meaningless in the logic of uncertainty."*

| Basis | Possibility | Probability |
|---|---|---|
| **1. Meaning / What it measures** | Measures the **degree of ease, feasibility, or compatibility** with a vaguely defined concept/constraint (rooted in fuzzy set theory — Zadeh, 1970s, `[01]` p. 4; `[05]` p. 5). | Measures the **likelihood or frequency of occurrence** of a crisp event arising from random chance (`[01]` p. 6, pp. 12–13). |
| **2. Gradation & relationship** | Defines the **range of possible outcomes** (in de Finetti's sense, furnishing what is possible within uncertainty; in Zadeh's possibility theory, values lie in $[0, 1]$ and need **not** sum to $1$). | Applies **within the range of possibility**, assigning "more or less" probable gradations (frequencies) over a fixed sample space whose event probabilities **sum to $1$**. |

*(Brief illustration: Knowing a car can physically travel up to 200 km/h expresses possibility; knowing the chance it exceeds 120 km/h on a given highway is 0.15 expresses probability.)*

---

## Q3. List two characteristics of stationary random processes.

*Source: `[01]` pp. 12–13.*

The resource notes give **three** characteristics of stationary random processes. Two are:

1. **Unchanging sample space:** The sample space (outcome space) on which the process is defined cannot change from one experiment to another.
2. **Constant probability / frequency of occurrence:** The frequency of occurrence (probability) of an event within that sample space is constant and cannot change from trial to trial or experiment to experiment.

*(Third characteristic in `[01]` pp. 12–13, for completeness: **Repeatability / trial independence** — outcomes must be repeatable from experiment to experiment, i.e., the outcome of one trial does not influence the outcome of a previous or future trial.)*

---

## Q4. Write two differences between fuzzy sets and crisp sets.

*Source: `[00]` pp. 1–2; `[02]` pp. 2–3; `[1]` pp. 1–2.*

| Basis | Crisp (Classical) Sets | Fuzzy Sets |
|---|---|---|
| **1. Boundary & membership values** | Have **sharp, unambiguous boundaries**; elements satisfy precise properties with binary membership $\chi_A(x) \in \{0, 1\}$ (either $0$ = non-member or $1$ = full member). | Have **vague, ambiguous boundaries**; elements satisfy imprecise properties with graded/partial membership $\mu_{\underset{\sim}{A}}(x) \in [0, 1]$ (any real value between $0$ and $1$). |
| **2. Uniqueness vs. flexibility** | A crisp set has a **unique** membership (characteristic) function $\chi_A$. | A fuzzy set can have an **infinite number** of membership functions; uniqueness is sacrificed to gain **flexibility** for a specific application (`[02]` p. 3). |

---

## Q5. Define fuzziness in your own words.

*Source: `[00]` p. 1; `[01]` p. 5, p. 14; `[02]` p. 1; `[03]` p. 8.*

**Fuzziness** is the inherent **lack of sharpness, exactness, or clear boundaries** when describing a concept, property, or event—where an element cannot simply be forced into a strict *yes (1)* or *no (0)* category, and instead belongs **partially** (to a degree anywhere between $0$ and $1$).

- It arises from the *"absence of sharply defined criteria of class membership rather than the presence of random variables"* (`[02]` p. 1), and is everyday in natural language (e.g., *"cold"*, *"tall"*, *"nearly 6 feet"*).
- It is distinct from chance/randomness: *"Fuzziness describes the lack of distinction of an event, whereas chance describes the uncertainty in the occurrence of the event"* (`[03]` p. 8).

---

## Q6. Give two situations each in which fuzzy logic is applicable and not applicable respectively.

*Source: Applicable — `[01]` p. 8, `[00]` pp. 6–8. Not applicable — inferred from `[00]` p. 6 disadvantages and `[01]` pp. 2, 10–11 limitations (the PDFs do not print a separate titled list for "not applicable").*

### Situations where fuzzy logic IS applicable
1. **Highly complex systems whose behavior is not well understood** (no exact analytical or numerical model exists) — e.g., spacecraft/satellite altitude control, chemical pH/drying/distillation control, natural language processing, and business decision-support or medical diagnosis systems (`[01]` p. 8; `[00]` pp. 6–7).
2. **Situations requiring an approximate but fast solution, or involving noisy/imprecise/linguistic inputs** — e.g., automotive speed control and automatic gearboxes, air conditioners, washing machines, refrigerators, microwave ovens, and cameras (`[01]` p. 8; `[00]` pp. 5, 8).

### Situations where fuzzy logic is NOT applicable
1. **Problems demanding exact, crisp, mathematically exact precision** where any compromise in accuracy is unacceptable — e.g., banking/financial accounting, cryptographic algorithms, exact compiler/digital arithmetic, or hard binary access-control rules (`[00]` p. 6: *"most of the time accuracy is compromised"*).
2. **Systems that already have a well-established exact analytical (deep physical) model or strictly require formal stability/characteristic proofs or autonomous learning from raw data** — e.g., exact Newtonian orbital calculations from known equations, or large-scale pattern recognition/learning tasks where standalone fuzzy systems lack machine-learning capability (`[01]` pp. 10–11; `[00]` p. 6).

---

## Q7. Discuss the utility of Fuzzy systems.

*Source: `[01]` pp. 7–9; `[00]` p. 5.*

1. **Mapping isomorphism & universal approximation:** Fuzzy systems share a structural isomorphism with abstract and linear algebra because both map elements between domains (a fuzzy system maps input groups/antecedents to output groups/consequents). Although fuzzy systems are universal approximators of algebraic functions, their **primary utility** is approximating system behavior **where analytic functions or numerical relations do not exist** (`[01]` pp. 7–8).
2. **Two key application contexts (`[01]` p. 8):**
   - Highly complex systems whose behaviors are not well understood.
   - Situations where an approximate, but fast, solution is warranted.
3. **Dual modeling (Ben-Haim, 2001, `[01]` pp. 8–9):** A fuzzy system aggregates a **model of a system** and a **model of uncertainty**—attempting to characterize a system for which no analytical model exists using vague, fuzzy, imprecise, or incomplete information.
4. **Inherent robustness (`[01]` p. 9):** Output decisions do not change drastically under spurious input variations because uncertainties in both inputs and outputs are built **directly into the system formulation**, unlike conventional modeling (which first assumes an idealized mathematical model and only afterward adds parameter uncertainty).
5. **Practical advantages (`[00]` p. 5):**
   - Mathematical concepts behind fuzzy reasoning (set theory) are very simple.
   - Easy to construct and understand.
   - Accepts imprecise, distorted, or noisy input information.
   - Solves complex real-world problems (including medicine) by resembling human reasoning and decision making.
   - Flexible and easily modified by simply adding or deleting rules.

---

## Q8. Write the limitations of Fuzzy systems.

*Source: `[01]` pp. 10–11; `[00]` p. 6.*

1. **Shallow (deductive) rather than deep (inductive) models (`[01]` pp. 10–11):** Like Galileo's telescope-observation models, phenomenological/fuzzy models only account for **observed input–output behavior** and do not capture the underlying physical laws by which nature produces that behavior.
2. **Four core limitations (`[01]` p. 11):**
   1. Fuzzy systems **lack the capability of machine learning** as well as neural-network-type pattern recognition.
   2. **Verification and validation** of a fuzzy knowledge-based system require **extensive testing with hardware**.
   3. **Determining exact fuzzy rules and membership functions** is a hard task.
   4. **Stability** is an important concern for fuzzy control.
3. **Three practical disadvantages (`[00]` p. 6):**
   1. There is **no systematic approach** to solve a given problem through fuzzy logic.
   2. Because fuzzy logic processes both precise and imprecise data, **accuracy is often compromised**.
   3. **Proof of its characteristics** is difficult or impossible in most cases due to the lack of an explicit mathematical description.

---

## Q9. Discuss statistical and random process.

*Source: `[01]` pp. 12–13.*

1. **Distinct from fuzzy set theory:** Fuzzy set theory is sometimes mischaracterized as "probability theory in disguise," which is formally rejected because probability theory and fuzzy logic rest on different axioms (`[01]` p. 12).
2. **Basis of statistics:** Basic statistical analysis is founded on probability theory and **stationary random processes**. However, most experimental results contain a mix of **both random processes** (typically noise) **and non-random processes** (`[01]` p. 12). (Etymologically, *statistics* derives from the obsolete term *statist* — an expert in statesmanship who used numerical facts to describe state operations.)
3. **Stationary random processes (`[01]` pp. 12–13):** Arise purely out of chance, where chances represent measurable frequencies of occurrence, and obey three characteristics:
   1. The sample space (outcome space) cannot change from one experiment to another.
   2. The frequency of occurrence (probability) of an event within that sample space is constant across trials/experiments.
   3. Outcomes are repeatable/independent across experiments (one trial does not influence previous or future trials).
4. **Random vs. non-random errors (`[01]` p. 13):**
   - **Random errors** generally average out over time or space. Random variability **cannot be reduced with additional information**, though it can be quantified.
   - **Non-random errors** (e.g., unknown bias / systematic error) do not average out and **can increase without bounds**.
5. **Complementary nature:** Neither statistics alone, fuzzy sets alone, nor evidence theory alone is sufficient by itself to explain all the real-world uncertainties people face every day (`[01]` p. 13).

---

## Q10. Define Fuzzy sets and Membership function and give an example of each.

*Source: `[00]` pp. 1–2; `[02]` pp. 1–6; `[03]` pp. 1–7, 10; `[05]` p. 7; `[3]` p. 1.*

### Fuzzy Set
- **Definition:** A **fuzzy set** $\underset{\sim}{A}$ defined on a universe of discourse $X$ is a set containing elements that have **varying degrees of membership** on the real continuous interval $[0, 1]$ (`[3]` p. 1; `[00]` p. 1; `[02]` p. 3). Formally (`[05]` p. 7):
  $$\underset{\sim}{A} = \left\{(x, \mu_{\underset{\sim}{A}}(x)) : x \in X\right\}$$
  where $\mu_{\underset{\sim}{A}}(x) = 1$ denotes full membership, $0$ denotes no membership, and values in $(0, 1)$ denote partial membership.
- **Example (`[03]` pp. 2–3):** On the discrete universe $X = \{1, 2, 3, 4, 5, 6, 7\}$,
  $$\underset{\sim}{A} = \{(1, 0.5),\; (2, 1),\; (3, 0.25),\; (4, 0),\; (5, 0.75),\; (6, 0.5),\; (7, 0)\}$$
  *(Or linguistic example from `[00]` pp. 1–2: **"Is it cold?"** → Very Much: $0.9$, Little: $0.25$, Very less: $0.1$.)*

### Membership Function
- **Definition:** A **membership function** for a fuzzy set $\underset{\sim}{A}$ on the universe of discourse $X$ is a mapping (`[02]` p. 5; `[03]` p. 1):
  $$\mu_{\underset{\sim}{A}} : X \to [0, 1]$$
  which assigns each element $x \in X$ a real number between $0$ and $1$ (called the *membership value* or *degree/grade of membership*) quantifying how strongly $x$ belongs to $\underset{\sim}{A}$. Graphically, the $x$-axis represents $X$ and the $y$-axis represents $\mu_{\underset{\sim}{A}}(x) \in [0, 1]$.
- **Example (`[03]` p. 10 — *"Approximate circle"*):** For an ellipse with base $a$ and height $b$, the Gaussian membership function describing closeness to a circle ($a/b = 1$) is:
  $$\mu_{C'}\!\left(\frac{a}{b}\right) = \exp\!\left[-3\left(\frac{a}{b} - 1\right)^2\right]$$
  *(Another example in `[03]` p. 7: the symmetric triangular membership function $\mu_H$ for **"heights near 6 feet"** with base endpoints $(5, 0)$, $(7, 0)$ and peak $(6, 1)$.)*

---

## Q11. Discuss the reason for any overlapping among the three membership functions.

*Source note: The provided PDFs do not contain a dedicated Q&A paragraph specifically titled "overlapping among three membership functions." The closest statements are `[03]` p. 5 (stating that in the real/fuzzy world, *"the set of 'tall' people can overlap with the set of 'not-tall' people"*, impossible in binary logic) and `[03]` p. 9 Fig. (b) (showing three overlapping regions for **disks**, **cylinders**, and **rods**). The explanation below follows directly from those principles.*

When a linguistic variable is partitioned into **three fuzzy membership functions** (such as *Short / Medium / Tall*, *Rod / Cylinder / Disk*, or *Extra Fast / Fast / Slow*), the functions are intentionally designed to **overlap** for the following reasons:

1. **Gradual transition between linguistic terms:** Real-world concepts lack sharp cutoffs. An object with aspect ratio $d/h = 0.6$ is neither purely a *rod* nor purely a *cylinder*—it resembles both to partial degrees (e.g., $\mu_{\text{Rod}} = 0.5$ and $\mu_{\text{Cylinder}} = 0.5$). Overlapping captures this natural vagueness.
2. **Elimination of dead zones and abrupt jumps:** Without overlap (i.e., disjoint crisp intervals or gaps), borderline inputs would either trigger **no fuzzy rule at all** (leaving gaps/dead zones) or jump suddenly from one category to another under tiny measurement noise (causing chattering/instability in control).
3. **Smooth rule blending & robustness:** Overlap allows multiple fuzzy rules to fire simultaneously with partial strengths, producing smooth, interpolated, and robust outputs rather than brittle step changes.

---

## Q12. Write four differences between crisp sets and fuzzy sets. Quote an example for each.

*Source: `[00]` pp. 1–2; `[02]` pp. 2–6; `[05]` pp. 4, 6; `[1]` pp. 1–2; `[3]` pp. 5–7; `[4]` p. 16.*

| # | Basis | Crisp (Classical) Set | Fuzzy Set | Example |
|---|---|---|---|---|
| **1** | **Membership value & boundary** | Sharp, unambiguous boundary; binary membership $\chi_A(x) \in \{0, 1\}$. | Vague, ambiguous boundary; continuous partial membership $\mu_{\underset{\sim}{A}}(x) \in [0, 1]$. | **Height / "Tall":** Crisp "tall" ($x \ge 6\text{ ft}$) excludes $5'11.999''$ ($\chi = 0$). Fuzzy "nearly 6 ft" gives $5'11''$ high partial membership (e.g., $\mu_H \approx 0.92$) (`[02]` p. 6; `[03]` p. 4). |
| **2** | **Uniqueness of membership function** | Has a **unique** characteristic function $\chi_A$. | Can have **infinitely many** membership functions $\mu_{\underset{\sim}{A}}$ (flexibility traded for uniqueness). | **Height near 6 ft:** Crisp $[5, 7]\text{ ft}$ has only one step function $\chi_A$; fuzzy "near 6 ft" can be modeled as a triangle, trapezoid, or Gaussian depending on the analyst (`[02]` p. 3; `[03]` pp. 6–7). |
| **3** | **Laws of excluded middle & contradiction** | Both **hold**: $A \cup \bar{A} = X$ and $A \cap \bar{A} = \emptyset$. | Both **fail**: $\underset{\sim}{A} \cup \overline{\underset{\sim}{A}} \neq X$ and $\underset{\sim}{A} \cap \overline{\underset{\sim}{A}} \neq \emptyset$. | **Sensor $S_1$ (`[4]` p. 16):** At gain $20$, $\mu_{\underset{\sim}{S}_1}(20) = 0.5$ and $\mu_{\overline{\underset{\sim}{S}}_1}(20) = 0.5$, so $\max = 0.5 \neq 1$ and $\min = 0.5 \neq 0$. For crisp $A=[5,7]$ at $x=6$, $\chi_A=1, \chi_{\bar{A}}=0 \implies \max=1, \min=0$. |
| **4** | **Hypercube geometry & number of sets** | Only the **$2^n$ vertices** of the unit hypercube $I^n = [0, 1]^n$ (finite for finite $n$). | Includes **all infinitely many interior points** of $I^n = [0, 1]^n$ in addition to vertices. | **Universe $X = \{x_1, x_2\}$ (`[05]` pp. 2–4):** Crisp subsets are only the $4$ corners $(0,0), (1,0), (0,1), (1,1)$; fuzzy sets include interior points such as $(\frac{1}{4}, \frac{3}{4})$ and the max-fuzziness centroid $(\frac{1}{2}, \frac{1}{2})$. |

---

## Q13. Construct membership function for a fuzzy set termed "Highly educated".

*Source note: Not explicitly solved in `resource.zip`; constructed using the L-function (`[05]` p. 14) and Zadeh's discrete notation (`[3]` p. 2). Since fuzzy membership functions are non-unique (`[02]` p. 3), other monotonic choices are equally valid.*

Let $\underset{\sim}{H}$ denote the fuzzy set **"Highly educated"**. It can be formulated in either continuous or discrete form:

### (a) Continuous Form (L-function over years of formal education $x \in [0, 25]$)
$$\mu_{\underset{\sim}{H}}(x) = \begin{cases} 0, & x \le 10 \\[4pt] \dfrac{x - 10}{10}, & 10 < x < 20 \\[6pt] 1, & x \ge 20 \end{cases}$$

- **Interpretation:** Up to 10 years (secondary/high school base) → $\mu = 0$; 15 years → $\mu = 0.5$ (crossover point); 16 years (Bachelor's) → $\mu = 0.6$; 18 years (Master's) → $\mu = 0.8$; $\ge 20$ years (PhD / post-doc) → $\mu = 1.0$.

### (b) Discrete Form (over qualification levels)
Using Zadeh's notation (`[3]` p. 2):
$$\underset{\sim}{H} = \left\{ \frac{0}{\text{Primary}} + \frac{0.1}{\text{High School}} + \frac{0.3}{\text{Diploma}} + \frac{0.6}{\text{Bachelor's}} + \frac{0.85}{\text{Master's}} + \frac{1.0}{\text{PhD}} \right\}$$

![Q13: Membership function for Highly educated](./figures/fig_q13_highly_educated.svg)

---

## Q14. Develop the reasonable membership functions that will define following shapes: i) Rod  ii) Cylinder  iii) Disk.

*Source: Aspect ratio criteria and 2D $(d, h)$ overlap diagram from `[03]` pp. 8–9 (`[04]` pp. 6–7). Explicit piecewise $\mu(d/h)$ curves are constructed to match those criteria (the PDF shows only the qualitative 2D region plot reproduced in Panel (b)).*

Let $d$ be the diameter, $h$ be the height/length, and define the aspect ratio $r = \dfrac{d}{h} \ge 0$. From `[03]` pp. 8–9:
- **Rod:** $r \ll 1$ (as $r \to 0$, shape approaches a line).
- **Cylinder:** $r \approx 1$ (prototype right circular cylinder at $r = 1$).
- **Disk:** $r \gg 1$ (as $r \to \infty$, shape approaches a flat circular area).

A clean, normalized, overlapping family of piecewise-linear membership functions (forming a Ruspini partition where $\mu_{\text{Rod}} + \mu_{\text{Cyl}} + \mu_{\text{Disk}} = 1$ for all $r \ge 0$) is:

### i) Rod (R-function)
$$\mu_{\text{Rod}}(r) = \begin{cases} 1, & 0 \le r \le 0.2 \\[4pt] \dfrac{1 - r}{0.8}, & 0.2 < r < 1 \\[6pt] 0, & r \ge 1 \end{cases}$$

### ii) Cylinder (Triangular MF centered at prototype $r = 1$)
$$\mu_{\text{Cylinder}}(r) = \begin{cases} 0, & r \le 0.2 \\[4pt] \dfrac{r - 0.2}{0.8}, & 0.2 < r \le 1 \\[6pt] \dfrac{3 - r}{2}, & 1 < r < 3 \\[6pt] 0, & r \ge 3 \end{cases}$$

### iii) Disk (L-function)
$$\mu_{\text{Disk}}(r) = \begin{cases} 0, & r \le 1 \\[4pt] \dfrac{r - 1}{2}, & 1 < r < 3 \\[6pt] 1, & r \ge 3 \end{cases}$$

| Aspect ratio $r = d/h$ | $\mu_{\text{Rod}}(r)$ | $\mu_{\text{Cylinder}}(r)$ | $\mu_{\text{Disk}}(r)$ | Notes |
|---:|---:|---:|---:|---|
| $0 \text{ to } 0.2$ | $1.0$ | $0.0$ | $0.0$ | Long thin rod |
| $0.6$ | $0.5$ | $0.5$ | $0.0$ | Rod / cylinder crossover |
| $1.0$ | $0.0$ | $1.0$ | $0.0$ | Cylinder prototype ($d = h$) |
| $2.0$ | $0.0$ | $0.5$ | $0.5$ | Cylinder / disk crossover |
| $\ge 3.0$ | $0.0$ | $0.0$ | $1.0$ | Flat wide disk |

![Q14: Membership functions for Rod, Cylinder, and Disk](./figures/fig_q14_shapes.svg)

---

## Q15. How fuzzy set could be geometrically represented?

*Source: `[03]` pp. 12–16; `[05]` pp. 1–5.*

A fuzzy set $\underset{\sim}{A}$ defined on an $n$-element universe $X = \{x_1, x_2, \dots, x_n\}$ can be geometrically represented as a **point inside the $n$-dimensional unit hypercube** $I^n = [0, 1]^n$ (*"sets as points in hypercubes"*):

1. **$n = 1$ (Unit interval $[0, 1]$):** Endpoints $\emptyset = (0)$ and $X = \{x_1\} = (1)$ represent the $2^1 = 2$ crisp subsets; all interior points represent fuzzy sets.
2. **$n = 2$ (Unit square $[0, 1]^2$):** The $2^2 = 4$ vertices $(0,0), (1,0), (0,1), (1,1)$ represent the crisp subsets; an interior point like $(\frac{1}{4}, \frac{3}{4})$ represents a fuzzy set where $\mu(x_1) = 0.25$ and $\mu(x_2) = 0.75$.
3. **$n = 3$ (Unit cube $[0, 1]^3$):** The $2^3 = 8$ vertices represent all crisp subsets in the power set $P(X)$ (matching the value set $V\{P(X)\}$); interior points represent fuzzy sets.
4. **General $n$ (Unit hypercube $I^n = [0, 1]^n$):** Although the power set $P(X)$ has only $2^n$ crisp vertices, the number of fuzzy sets is **infinite**, corresponding to the infinitely many interior points of $I^n$.
5. **Centroid (set of maximum fuzziness):** The midpoint $\left(\frac{1}{2}, \frac{1}{2}, \dots, \frac{1}{2}\right)$ is the unique point where every element has membership $\frac{1}{2}$—it belongs to the fuzzy set **equally as much as to its complement**, and is geometrically **farthest from any vertex while equidistant from all vertices**.

![Q15: Sets as points in hypercubes](./figures/fig_q15_hypercubes.svg)

---

## Q16. State and explain the properties of classical sets.

*Source: `[1]` pp. 8–11.*

Let $A, B, C$ be classical (crisp) sets defined on the universe of discourse $X$, with null set $\emptyset$ and complement $\bar{A}$. Classical sets satisfy the following properties:

1. **Commutativity** — Order of operands does not affect union or intersection:
   $$A \cup B = B \cup A, \qquad A \cap B = B \cap A$$
2. **Associativity** — Grouping of three or more sets does not change the result:
   $$A \cup (B \cup C) = (A \cup B) \cup C, \qquad A \cap (B \cap C) = (A \cap B) \cap C$$
3. **Distributivity** — Union distributes over intersection and vice versa:
   $$A \cup (B \cap C) = (A \cup B) \cap (A \cup C), \qquad A \cap (B \cup C) = (A \cap B) \cup (A \cap C)$$
4. **Idempotency** — Combining a set with itself leaves it unchanged:
   $$A \cup A = A, \qquad A \cap A = A$$
5. **Identity** — Interaction with the null set $\emptyset$ and whole set $X$:
   $$A \cup \emptyset = A, \qquad A \cap X = A, \qquad A \cup X = X, \qquad A \cap \emptyset = \emptyset$$
   *(Note: `[1]` p. 8 lists the first three and omits $A \cap \emptyset = \emptyset$, which is included in `[3]` p. 8.)*
6. **Transitivity** — Containment chains cleanly:
   $$\text{If } A \subseteq B \text{ and } B \subseteq C, \text{ then } A \subseteq C$$
7. **Involution** — Taking the complement twice recovers the original set:
   $$\overline{\overline{A}} = A$$
8. **Axiom of the Excluded Middle** — Every element of $X$ belongs to either $A$ or its complement (no overlap, no gap):
   $$A \cup \bar{A} = X$$
9. **Axiom of Contradiction** — No element can simultaneously belong to $A$ and its complement:
   $$A \cap \bar{A} = \emptyset$$
10. **De Morgan's Principles** — Complement of a union/intersection equals the intersection/union of the complements (useful for proving tautologies and contradictions; e.g., in the two-member arch example of `[1]` p. 11, collapse $\overline{E_1 \cap E_2} = \bar{E}_1 \cup \bar{E}_2$):
    $$\overline{A \cap B} = \bar{A} \cup \bar{B}, \qquad \overline{A \cup B} = \bar{A} \cap \bar{B}$$
    General $n$-set form (`[1]` p. 9):
    $$\overline{E_1 \cup E_2 \cup \cdots \cup E_n} = \bar{E}_1 \cap \bar{E}_2 \cap \cdots \cap \bar{E}_n, \qquad \overline{E_1 \cap E_2 \cap \cdots \cap E_n} = \bar{E}_1 \cup \bar{E}_2 \cup \cdots \cup \bar{E}_n$$

---

## Q17. Present Zadeh's notation for discrete and continuous fuzzy sets.

*Source: `[3]` p. 2; `[05]` p. 7.*

### 1. Discrete and Finite Universe $X$
$$\underset{\sim}{A} = \left\{ \frac{\mu_{\underset{\sim}{A}}(x_1)}{x_1} + \frac{\mu_{\underset{\sim}{A}}(x_2)}{x_2} + \frac{\mu_{\underset{\sim}{A}}(x_3)}{x_3} + \cdots \right\} = \left\{ \sum_i \frac{\mu_{\underset{\sim}{A}}(x_i)}{x_i} \right\}$$

*Example:* $\underset{\sim}{A} = \left\{\dfrac{0.5}{1} + \dfrac{1}{2} + \dfrac{0.25}{3}\right\}$.

### 2. Continuous and Infinite Universe $X$
$$\underset{\sim}{A} = \left\{ \int \frac{\mu_{\underset{\sim}{A}}(x)}{x} \right\}$$

*Example:* $\underset{\sim}{C'} = \left\{\displaystyle\int \frac{\exp\!\left[-3(r - 1)^2\right]}{r}\right\}$ (where $r = a/b$).

### Meaning of Symbols (`[3]` p. 2)
- The **horizontal bar (`/`)** is **not** a quotient/division — it is a **delimiter** separating the membership value (numerator) from its corresponding element of the universe (denominator).
- The **`+` sign and $\sum$ symbol** do **not** denote algebraic addition/summation — they represent **collection / aggregation** of the discrete elements.
- The **integral sign $\int$** does **not** denote algebraic integration — it represents a **continuous function-theoretic aggregation operator**.

---

## Q18. Develop fuzzy membership function named "Rod shape".

*Source: Aspect ratio criteria from `[03]` pp. 8–9 (`[04]` pp. 6–7).*

Let $d$ be the diameter and $h$ be the height (length) of a cylindrical object, and let $r = \dfrac{d}{h} \ge 0$ be its aspect ratio. From `[03]` p. 8:
- For $d/h \ll 1$, the object approaches a **long rod**.
- As $d/h \to 0$, the object approaches a **line** (ideal prototype, $\mu_{\text{Rod}} = 1$).
- As $d/h$ approaches $1$, the object resembles a right circular cylinder, so membership in `"Rod shape"` drops to $0$.

### Primary Formulation — Piecewise-Linear R-function
$$\mu_{\text{Rod}}(r) = \begin{cases} 1, & 0 \le r \le 0.2 \\[4pt] \dfrac{1 - r}{0.8}, & 0.2 < r < 1 \\[6pt] 0, & r \ge 1 \end{cases}$$

- **Key coordinates:** $(0, 1)$, $(0.2, 1)$ (end of full membership), $(0.6, 0.5)$ (crossover point), $(1.0, 0)$ (zero membership at cylinder ratio $d = h$).

### Smooth Alternative (Gaussian Style, cf. `[03]` p. 10)
$$\mu_{\text{Rod}}(r) = e^{-3r^2}, \qquad r = \frac{d}{h} \ge 0$$
*(Gives $\mu(0) = 1$, $\mu(0.5) \approx 0.472$, $\mu(1.0) \approx 0.050$, and asymptotically approaches $0$ as $r \to \infty$.)*

![Q18: Fuzzy membership function for Rod shape](./figures/fig_q18_rod_shape.svg)

---

## Q19. Develop a membership function for height depicting short, medium height and tall and represent them by means of a graph.

*Source note: `resource.zip` plots only a single height triangle for "near 6 feet" (`[03]` p. 7) and crisp/fuzzy "tall" around $5'10''$–$6'2''$ (`[05]` p. 6). The three overlapping linguistic membership functions below are constructed in **feet** to match `[02]`–`[05]` (with approximate cm equivalents noted).*

Over adult human height $x$ (in feet), let:
- **Short** (R-function): full membership for $x \le 5.0\text{ ft}$ ($\approx 152\text{ cm}$), tapering linearly to $0$ at $5.5\text{ ft}$.
- **Medium Height** (Triangular MF): peaking at $5.5\text{ ft}$ ($\approx 168\text{ cm}$), supported on $[5.0, 6.0]\text{ ft}$.
- **Tall** (L-function): starting at $5.5\text{ ft}$, reaching full membership at $x \ge 6.0\text{ ft}$ ($\approx 183\text{ cm}$).

$$\mu_{\text{Short}}(x) = \begin{cases} 1, & x \le 5.0 \\[3pt] \dfrac{5.5 - x}{0.5}, & 5.0 < x < 5.5 \\[5pt] 0, & x \ge 5.5 \end{cases}$$

$$\mu_{\text{Medium}}(x) = \begin{cases} 0, & x \le 5.0 \\[3pt] \dfrac{x - 5.0}{0.5}, & 5.0 < x \le 5.5 \\[5pt] \dfrac{6.0 - x}{0.5}, & 5.5 < x < 6.0 \\[5pt] 0, & x \ge 6.0 \end{cases}$$

$$\mu_{\text{Tall}}(x) = \begin{cases} 0, & x \le 5.5 \\[3pt] \dfrac{x - 5.5}{0.5}, & 5.5 < x < 6.0 \\[5pt] 1, & x \ge 6.0 \end{cases}$$

- **Key overlap / crossover points:** At $x = 5.25\text{ ft}$ ($5'3''$), $\mu_{\text{Short}} = \mu_{\text{Medium}} = 0.5$; at $x = 5.75\text{ ft}$ ($5'9''$), $\mu_{\text{Medium}} = \mu_{\text{Tall}} = 0.5$. Everywhere on the universe, $\mu_{\text{Short}} + \mu_{\text{Medium}} + \mu_{\text{Tall}} = 1$.

![Q19: Height membership functions (short, medium height, tall)](./figures/fig_q19_height.svg)

---

## Q20. What are fuzzy sets? Explain briefly the various fuzzy set operations.

*Source: `[3]` pp. 1–5, 11; `[4]` pp. 4, 6, 9.*

### Definition of Fuzzy Sets
A **fuzzy set** $\underset{\sim}{A}$ on a universe of discourse $X$ is a set whose elements have varying degrees of membership on the unit interval $[0, 1]$, specified by a membership function $\mu_{\underset{\sim}{A}} : X \to [0, 1]$ (`[3]` p. 1).

### Fuzzy Set Operations
Let $\underset{\sim}{A}$ and $\underset{\sim}{B}$ be fuzzy sets on universe $X$. For every $x \in X$:

1. **Union ($\underset{\sim}{A} \cup \underset{\sim}{B}$)** *(standard fuzzy operation — join / $\vee$ / max)*:
   $$\mu_{\underset{\sim}{A} \cup \underset{\sim}{B}}(x) = \mu_{\underset{\sim}{A}}(x) \vee \mu_{\underset{\sim}{B}}(x) = \max\!\left\{\mu_{\underset{\sim}{A}}(x),\, \mu_{\underset{\sim}{B}}(x)\right\}$$
   Represents elements belonging to $\underset{\sim}{A}$, $\underset{\sim}{B}$, or both.

2. **Intersection ($\underset{\sim}{A} \cap \underset{\sim}{B}$)** *(standard fuzzy operation — meet / $\wedge$ / min)*:
   $$\mu_{\underset{\sim}{A} \cap \underset{\sim}{B}}(x) = \mu_{\underset{\sim}{A}}(x) \wedge \mu_{\underset{\sim}{B}}(x) = \min\!\left\{\mu_{\underset{\sim}{A}}(x),\, \mu_{\underset{\sim}{B}}(x)\right\}$$
   Represents elements belonging simultaneously to both $\underset{\sim}{A}$ and $\underset{\sim}{B}$.

3. **Complement ($\overline{\underset{\sim}{A}}$)** *(standard fuzzy operation)*:
   $$\mu_{\overline{\underset{\sim}{A}}}(x) = 1 - \mu_{\underset{\sim}{A}}(x)$$
   Measures the degree to which $x$ does **not** belong to $\underset{\sim}{A}$.

4. **Difference ($\underset{\sim}{A} \mid \underset{\sim}{B}$, also written $\underset{\sim}{A} / \underset{\sim}{B}$)** *(set-theoretic difference used consistently across all worked problems in `[3]` p. 11 and `[4]` pp. 4, 6, 9, 11, 17, 19)*:
   $$\underset{\sim}{A} \mid \underset{\sim}{B} = \underset{\sim}{A} \cap \overline{\underset{\sim}{B}} \implies \mu_{\underset{\sim}{A} \mid \underset{\sim}{B}}(x) = \min\!\left\{\mu_{\underset{\sim}{A}}(x),\, 1 - \mu_{\underset{\sim}{B}}(x)\right\}$$
   $$\underset{\sim}{B} \mid \underset{\sim}{A} = \underset{\sim}{B} \cap \overline{\underset{\sim}{A}} \implies \mu_{\underset{\sim}{B} \mid \underset{\sim}{A}}(x) = \min\!\left\{\mu_{\underset{\sim}{B}}(x),\, 1 - \mu_{\underset{\sim}{A}}(x)\right\}$$
   Represents elements in $\underset{\sim}{A}$ that are **not** in $\underset{\sim}{B}$ (and vice versa). Note that fuzzy difference is **not commutative** ($\underset{\sim}{A} \mid \underset{\sim}{B} \neq \underset{\sim}{B} \mid \underset{\sim}{A}$ in general).

5. **Containment / Subset ($\underset{\sim}{A} \subseteq \underset{\sim}{B}$)** (`[3]` p. 5; `[2]` p. 4):
   $$\underset{\sim}{A} \subseteq \underset{\sim}{B} \iff \mu_{\underset{\sim}{A}}(x) \le \mu_{\underset{\sim}{B}}(x) \quad \forall x \in X$$

6. **De Morgan's Principles** (`[3]` p. 5):
   $$\overline{\underset{\sim}{A} \cap \underset{\sim}{B}} = \overline{\underset{\sim}{A}} \cup \overline{\underset{\sim}{B}}, \qquad \overline{\underset{\sim}{A} \cup \underset{\sim}{B}} = \overline{\underset{\sim}{A}} \cap \overline{\underset{\sim}{B}}$$

*(Note — additional standard operations not covered in `resource.zip`, included briefly for completeness: algebraic product $\mu_{\underset{\sim}{A}}\mu_{\underset{\sim}{B}}$, algebraic sum $\mu_{\underset{\sim}{A}} + \mu_{\underset{\sim}{B}} - \mu_{\underset{\sim}{A}}\mu_{\underset{\sim}{B}}$, bounded sum $\min(1, \mu_{\underset{\sim}{A}} + \mu_{\underset{\sim}{B}})$, and bounded difference $\max(0, \mu_{\underset{\sim}{A}} + \mu_{\underset{\sim}{B}} - 1)$.)*

---

## Q21. Graphically construct membership function for "Old person".

*Source note: Not explicitly plotted in `resource.zip`; constructed using the monotonic L-function (`[05]` p. 14) and sigmoid alternative (`[05]` p. 17).*

Over universe $X = [0, 100]$ years:

### Primary Form — Piecewise-Linear L-Function
$$\mu_{\text{Old}}(x) = \begin{cases} 0, & x \le 50 \\[4pt] \dfrac{x - 50}{20}, & 50 < x < 70 \\[6pt] 1, & x \ge 70 \end{cases}$$
- **Key points:** $(50, 0)$ (begins transition), $(60, 0.5)$ (crossover point), $(65, 0.75)$, $(70, 1)$ (full membership).

### Smooth Alternative — Sigmoid MF (`[05]` p. 17)
$$\mu_{\text{Old}}(x) = \frac{1}{1 + e^{-0.2(x - 60)}}$$
*(Values: $x=50 \Rightarrow 0.119$, $x=60 \Rightarrow 0.500$, $x=70 \Rightarrow 0.881$, $x=80 \Rightarrow 0.982$.)*

![Q21: Membership function for Old person](./figures/fig_q21_old_person.svg)

---

## Q22. Prove that the law of excluded middle and law of contradiction does not hold good for fuzzy sets.

*Source: `[3]` pp. 5–7 (graphical proof & statements); `[4]` pp. 15–16 (Problem 5 numerical verification). The general $\alpha$-proof below formalizes those same steps.*

For classical (crisp) sets, $\chi_A(x) \in \{0, 1\}$, so the two laws always hold:
- **Law of Excluded Middle:** $A \cup \bar{A} = X$ (i.e., $\mu_{A \cup \bar{A}}(x) = 1\;\forall x \in X$)
- **Law of Contradiction:** $A \cap \bar{A} = \emptyset$ (i.e., $\mu_{A \cap \bar{A}}(x) = 0\;\forall x \in X$)

### 1. General Analytical Proof
Let $\underset{\sim}{A}$ be a fuzzy set on universe $X$ using standard fuzzy operations ($\max$, $\min$, and $1 - \mu$). Since a fuzzy set admits partial membership, take any element $x \in X$ such that
$$\mu_{\underset{\sim}{A}}(x) = \alpha, \qquad \text{where } 0 < \alpha < 1.$$
Then its membership in the complement $\overline{\underset{\sim}{A}}$ is:
$$\mu_{\overline{\underset{\sim}{A}}}(x) = 1 - \alpha, \qquad \text{which also satisfies } 0 < 1 - \alpha < 1.$$

- **Law of Excluded Middle fails:**
  $$\mu_{\underset{\sim}{A} \cup \overline{\underset{\sim}{A}}}(x) = \max\!\left\{\mu_{\underset{\sim}{A}}(x),\, \mu_{\overline{\underset{\sim}{A}}}(x)\right\} = \max(\alpha,\, 1 - \alpha)$$
  Because **both** $\alpha < 1$ and $1 - \alpha < 1$, we have $\max(\alpha, 1 - \alpha) < 1 = \mu_X(x)$ (reaching its lowest value $0.5$ when $\alpha = 0.5$). Therefore:
  $$\underset{\sim}{A} \cup \overline{\underset{\sim}{A}} \neq X \qquad \text{(Proved)}$$

- **Law of Contradiction fails:**
  $$\mu_{\underset{\sim}{A} \cap \overline{\underset{\sim}{A}}}(x) = \min\!\left\{\mu_{\underset{\sim}{A}}(x),\, \mu_{\overline{\underset{\sim}{A}}}(x)\right\} = \min(\alpha,\, 1 - \alpha)$$
  Because **both** $\alpha > 0$ and $1 - \alpha > 0$, we have $\min(\alpha, 1 - \alpha) > 0 = \mu_{\emptyset}(x)$ (reaching its highest value $0.5$ when $\alpha = 0.5$). Therefore:
  $$\underset{\sim}{A} \cap \overline{\underset{\sim}{A}} \neq \emptyset \qquad \text{(Proved)}$$

*(Equality holds only in the degenerate crisp case where $\alpha \in \{0, 1\}$ for every $x \in X$.)*

### 2. Numerical Verification from Resource (`[4]` pp. 15–16, Problem 5)
For sensor fuzzy set $\underset{\sim}{S}_1 = \left\{\dfrac{0}{0} + \dfrac{0.5}{20} + \dfrac{0.65}{40} + \dfrac{0.85}{60} + \dfrac{1.0}{80} + \dfrac{1.0}{100}\right\}$, its complement is $\overline{\underset{\sim}{S}}_1 = \left\{\dfrac{1}{0} + \dfrac{0.5}{20} + \dfrac{0.35}{40} + \dfrac{0.15}{60} + \dfrac{0}{80} + \dfrac{0}{100}\right\}$.
- $\underset{\sim}{S}_1 \cup \overline{\underset{\sim}{S}}_1 = \left\{\dfrac{1}{0} + \dfrac{0.5}{20} + \dfrac{0.65}{40} + \dfrac{0.85}{60} + \dfrac{1.0}{80} + \dfrac{1.0}{100}\right\} \neq X$ (since $0.5, 0.65, 0.85 < 1$).
- $\underset{\sim}{S}_1 \cap \overline{\underset{\sim}{S}}_1 = \left\{\dfrac{0}{0} + \dfrac{0.5}{20} + \dfrac{0.35}{40} + \dfrac{0.15}{60} + \dfrac{0}{80} + \dfrac{0}{100}\right\} \neq \emptyset$ (since $0.5, 0.35, 0.15 > 0$).

### 3. Graphical Proof (reproducing `[3]` pp. 6–7)
Because fuzzy sets can overlap with their complements (crossing at $\mu = 0.5$), the union envelope dips below $1$ to $0.5$ and the intersection envelope rises above $0$ to $0.5$.

![Q22: Excluded middle and contradiction for crisp vs fuzzy sets](./figures/fig_q22_excluded_middle.svg)

---

## Q23. Develop for the following membership functions: i) Triangular  ii) Trapezoid  iii) Gaussian.

*Source: `[05]` pp. 11–15; `[03]` p. 10. (Note: Question bank prints a duplicate `ii)` for Gaussian.)*

### i) Triangular Membership Function (`[05]` p. 12)
Defined by three parameters $(a, b, c)$ with $a < b < c$, where $a$ is the lower boundary, $c$ is the upper boundary ($\mu(a) = \mu(c) = 0$), and $b$ is the peak/centre ($\mu(b) = 1$):
$$\mu_{\underset{\sim}{A}}(x;\, a, b, c) = \begin{cases} 0, & x \le a \\[4pt] \dfrac{x - a}{b - a}, & a \le x \le b \\[6pt] \dfrac{c - x}{c - b}, & b \le x \le c \\[6pt] 0, & x \ge c \end{cases}$$
*(Compact equivalent: $\mu_{\underset{\sim}{A}}(x) = \max\!\left(\min\!\left(\dfrac{x - a}{b - a},\, \dfrac{c - x}{c - b}\right),\, 0\right)$.)*

### ii) Trapezoidal Membership Function (`[05]` p. 13)
Defined by four parameters $(a, b, c, d)$ with $a < b < c < d$, where $[a, d]$ spans the support (outer limits) and $[b, c]$ forms the flat core ($\mu = 1$). *(Note: `[05]` p. 13 informally labels $b, c$ as "lower/upper support"; standard literature calls $[b, c]$ the **core** and $(a, d)$ the **support**.)*
$$\mu_{\underset{\sim}{A}}(x;\, a, b, c, d) = \begin{cases} 0, & x \le a \\[4pt] \dfrac{x - a}{b - a}, & a \le x \le b \\[4pt] 1, & b \le x \le c \\[4pt] \dfrac{d - x}{d - c}, & c \le x \le d \\[6pt] 0, & x \ge d \end{cases}$$
*(Special cases from `[05]` p. 14: setting $a = b = -\infty$ gives the **R-function**; setting $c = d = +\infty$ gives the **L-function**.)*

### iii) Gaussian Membership Function (`[05]` p. 15)
Generalized form given in `[05]` p. 15, parameterized by centre (mean) $c$, width (standard deviation) $s > 0$, and fuzzification factor $m$:
$$\mu_{\underset{\sim}{A}}(x;\, c, s, m) = \exp\!\left[-\frac{1}{2}\left|\frac{x - c}{s}\right|^{m}\right]$$
Setting $m = 2$ gives the standard **Gaussian membership function**:
$$\mu_{\underset{\sim}{A}}(x;\, c, s) = \exp\!\left[-\frac{1}{2}\left(\frac{x - c}{s}\right)^{2}\right]$$
- Peak at $x = c$ ($\mu = 1$); smooth, symmetric, and strictly positive on the entire real line; **larger $s$ produces a wider bell curve** *(correcting the handwritten sketch inconsistency in `[05]` p. 15)*.

![Q23: Triangular, Trapezoidal, and Gaussian membership functions](./figures/fig_q23_standard_mfs.svg)

---

## Q24. Develop a reasonable membership function for the following fuzzy sets based on setting times, in minutes, of epoxies: i) "extra fast", ii) "fast", iii) "slow."

*Source note: Not explicitly solved in `resource.zip`; constructed using the R-function, Trapezoidal MF, and L-function from `[05]` pp. 13–14. Typical commercial epoxies range from 5-min ("extra fast") to 15–30-min ("fast") to 60+ min ("slow").*

Let $t \ge 0$ be the setting time of an epoxy in **minutes**:

### i) "extra fast" (R-function)
$$\mu_{\text{EF}}(t) = \begin{cases} 1, & 0 \le t \le 5 \\[4pt] \dfrac{15 - t}{10}, & 5 < t < 15 \\[6pt] 0, & t \ge 15 \end{cases}$$

### ii) "fast" (Trapezoidal MF)
$$\mu_{\text{F}}(t) = \begin{cases} 0, & t \le 5 \\[4pt] \dfrac{t - 5}{10}, & 5 < t < 15 \\[4pt] 1, & 15 \le t \le 30 \\[4pt] \dfrac{60 - t}{30}, & 30 < t < 60 \\[6pt] 0, & t \ge 60 \end{cases}$$

### iii) "slow" (L-function)
$$\mu_{\text{S}}(t) = \begin{cases} 0, & t \le 30 \\[4pt] \dfrac{t - 30}{30}, & 30 < t < 60 \\[6pt] 1, & t \ge 60 \end{cases}$$

- **Key checks:** 5-min epoxy → $(1, 0, 0)$; 10-min → $(0.5, 0.5, 0)$; 15–30-min → $(0, 1, 0)$; 45-min → $(0, 0.5, 0.5)$; $\ge 60$-min → $(0, 0, 1)$. The three sets overlap smoothly and satisfy $\mu_{\text{EF}}(t) + \mu_{\text{F}}(t) + \mu_{\text{S}}(t) = 1$ for all $t \ge 0$.

![Q24: Epoxy setting time membership functions](./figures/fig_q24_epoxies.svg)

---

## Q25. Enumerate the non-fuzzy subsets of the power set for a universe with $n = 3$ elements, that is, $X = \{x_1, x_2, x_3\}$, and indicate their coordinates as the vertices on cube.

*Source: `[03]` pp. 15–16; `[05]` pp. 4–5; `[2]` pp. 2–3.*

For $X = \{x_1, x_2, x_3\}$ ($n_x = 3$), the power set $P(X)$ contains $n_{P(X)} = 2^3 = \mathbf{8}$ crisp (non-fuzzy) subsets. Under the characteristic function $\chi_A(x_i) \in \{0, 1\}$, each subset maps to a vertex triple $(\chi_A(x_1), \chi_A(x_2), \chi_A(x_3))$ on the 3D unit cube $I^3 = [0, 1]^3$:

| # | Crisp Subset $A \in P(X)$ | Vertex Coordinate $(x_1, x_2, x_3)$ | Meaning |
|---:|---|---|---|
| 1 | $\emptyset$ | $(0, 0, 0)$ | Null set (contains no elements) |
| 2 | $\{x_1\}$ | $(1, 0, 0)$ | Only $x_1$ |
| 3 | $\{x_2\}$ | $(0, 1, 0)$ | Only $x_2$ |
| 4 | $\{x_3\}$ | $(0, 0, 1)$ | Only $x_3$ |
| 5 | $\{x_1, x_2\}$ | $(1, 1, 0)$ | $x_1$ and $x_2$ |
| 6 | $\{x_1, x_3\}$ | $(1, 0, 1)$ | $x_1$ and $x_3$ |
| 7 | $\{x_2, x_3\}$ | $(0, 1, 1)$ | $x_2$ and $x_3$ |
| 8 | $X = \{x_1, x_2, x_3\}$ | $(1, 1, 1)$ | Whole set (contains all elements) |

In the value-set notation of `[03]` p. 16 and `[05]` p. 5:
$$V\{P(X)\} = \big\{\{0,0,0\},\; \{1,0,0\},\; \{0,1,0\},\; \{0,0,1\},\; \{1,1,0\},\; \{0,1,1\},\; \{1,0,1\},\; \{1,1,1\}\big\}$$
*(The interior centroid $(\frac{1}{2}, \frac{1}{2}, \frac{1}{2})$ represents the fuzzy set of maximum fuzziness.)*

![Q25: Unit cube vertices for n=3 power set P(X)](./figures/fig_q25_unit_cube.svg)

---

## Q26. Explain briefly the various Fuzzy set operations.

*Source: `[3]` pp. 3–5, 11; `[4]` pp. 4, 6, 9. (Same topic as Q20 — concise standalone summary below.)*

For fuzzy sets $\underset{\sim}{A}$ and $\underset{\sim}{B}$ on universe $X$ and any $x \in X$:

| Operation | Notation | Formula | Meaning |
|---|---|---|---|
| **Union** *(join, standard)* | $\underset{\sim}{A} \cup \underset{\sim}{B}$ | $\mu_{\underset{\sim}{A} \cup \underset{\sim}{B}}(x) = \mu_{\underset{\sim}{A}}(x) \vee \mu_{\underset{\sim}{B}}(x) = \max\{\mu_{\underset{\sim}{A}}(x), \mu_{\underset{\sim}{B}}(x)\}$ | Membership in $\underset{\sim}{A}$, $\underset{\sim}{B}$, or both |
| **Intersection** *(meet, standard)* | $\underset{\sim}{A} \cap \underset{\sim}{B}$ | $\mu_{\underset{\sim}{A} \cap \underset{\sim}{B}}(x) = \mu_{\underset{\sim}{A}}(x) \wedge \mu_{\underset{\sim}{B}}(x) = \min\{\mu_{\underset{\sim}{A}}(x), \mu_{\underset{\sim}{B}}(x)\}$ | Simultaneous membership in $\underset{\sim}{A}$ and $\underset{\sim}{B}$ |
| **Complement** *(standard)* | $\overline{\underset{\sim}{A}}$ | $\mu_{\overline{\underset{\sim}{A}}}(x) = 1 - \mu_{\underset{\sim}{A}}(x)$ | Degree of non-membership in $\underset{\sim}{A}$ |
| **Difference** *(set-theoretic)* | $\underset{\sim}{A} \mid \underset{\sim}{B}$ (or $\underset{\sim}{A}/\underset{\sim}{B}$) | $\underset{\sim}{A} \cap \overline{\underset{\sim}{B}} = \min\{\mu_{\underset{\sim}{A}}(x), 1 - \mu_{\underset{\sim}{B}}(x)\}$ | Membership in $\underset{\sim}{A}$ and not in $\underset{\sim}{B}$ |
| **Containment** | $\underset{\sim}{A} \subseteq \underset{\sim}{B}$ | $\mu_{\underset{\sim}{A}}(x) \le \mu_{\underset{\sim}{B}}(x)\;\forall x \in X$ | $\underset{\sim}{A}$ is a fuzzy subset of $\underset{\sim}{B}$ |

*(See **Q20** for De Morgan's identities and a brief note on additional algebraic/bounded operations.)*

---

## Q27. Prove that the law of excluded [middle] and law of contradiction does not hold good for Fuzzy sets.

*Source: `[3]` pp. 5–7; `[4]` pp. 15–16. (Same question as Q22 — standalone proof below.)*

For a fuzzy set $\underset{\sim}{A}$ on $X$, pick an element $x \in X$ with intermediate membership $\mu_{\underset{\sim}{A}}(x) = \alpha \in (0, 1)$. Then $\mu_{\overline{\underset{\sim}{A}}}(x) = 1 - \alpha \in (0, 1)$.

1. **Law of Excluded Middle ($\underset{\sim}{A} \cup \overline{\underset{\sim}{A}} = X$):**
   $$\mu_{\underset{\sim}{A} \cup \overline{\underset{\sim}{A}}}(x) = \max(\alpha, 1 - \alpha) < 1 = \mu_X(x) \qquad \text{(since both }\alpha < 1\text{ and }1 - \alpha < 1\text{)}$$
   For example, if $\alpha = 0.5$, $\max(0.5, 0.5) = 0.5 \neq 1$. Hence **$\underset{\sim}{A} \cup \overline{\underset{\sim}{A}} \neq X$**.

2. **Law of Contradiction ($\underset{\sim}{A} \cap \overline{\underset{\sim}{A}} = \emptyset$):**
   $$\mu_{\underset{\sim}{A} \cap \overline{\underset{\sim}{A}}}(x) = \min(\alpha, 1 - \alpha) > 0 = \mu_{\emptyset}(x) \qquad \text{(since both }\alpha > 0\text{ and }1 - \alpha > 0\text{)}$$
   For example, if $\alpha = 0.5$, $\min(0.5, 0.5) = 0.5 \neq 0$. Hence **$\underset{\sim}{A} \cap \overline{\underset{\sim}{A}} \neq \emptyset$**.

*(See **Q22** for the complete sensor $S_1$ verification from `[4]` pp. 15–16 and the crisp-vs-fuzzy graphical proof.)*

---

## Q28. Explain the properties of Fuzzy sets.

*Source: `[3]` pp. 5–8.*

Because classical membership values $\{0, 1\}$ are a subset of $[0, 1]$, classical sets are a special case of fuzzy sets (`[3]` p. 8). Under standard operations ($\max$, $\min$, $1 - \mu$), fuzzy sets satisfy **all classical set properties except the excluded middle axioms**:

1. **Commutativity:**
   $$\underset{\sim}{A} \cup \underset{\sim}{B} = \underset{\sim}{B} \cup \underset{\sim}{A}, \qquad \underset{\sim}{A} \cap \underset{\sim}{B} = \underset{\sim}{B} \cap \underset{\sim}{A}$$
2. **Associativity:**
   $$\underset{\sim}{A} \cup (\underset{\sim}{B} \cup \underset{\sim}{C}) = (\underset{\sim}{A} \cup \underset{\sim}{B}) \cup \underset{\sim}{C}, \qquad \underset{\sim}{A} \cap (\underset{\sim}{B} \cap \underset{\sim}{C}) = (\underset{\sim}{A} \cap \underset{\sim}{B}) \cap \underset{\sim}{C}$$
3. **Distributivity:**
   $$\underset{\sim}{A} \cup (\underset{\sim}{B} \cap \underset{\sim}{C}) = (\underset{\sim}{A} \cup \underset{\sim}{B}) \cap (\underset{\sim}{A} \cup \underset{\sim}{C}), \qquad \underset{\sim}{A} \cap (\underset{\sim}{B} \cup \underset{\sim}{C}) = (\underset{\sim}{A} \cap \underset{\sim}{B}) \cup (\underset{\sim}{A} \cap \underset{\sim}{C})$$
4. **Idempotency:**
   $$\underset{\sim}{A} \cup \underset{\sim}{A} = \underset{\sim}{A}, \qquad \underset{\sim}{A} \cap \underset{\sim}{A} = \underset{\sim}{A}$$
5. **Identity:**
   $$\underset{\sim}{A} \cup \emptyset = \underset{\sim}{A}, \qquad \underset{\sim}{A} \cap X = \underset{\sim}{A}, \qquad \underset{\sim}{A} \cap \emptyset = \emptyset, \qquad \underset{\sim}{A} \cup X = X$$
6. **Transitivity:**
   $$\text{If } \underset{\sim}{A} \subseteq \underset{\sim}{B} \text{ and } \underset{\sim}{B} \subseteq \underset{\sim}{C}, \text{ then } \underset{\sim}{A} \subseteq \underset{\sim}{C}$$
7. **Involution:**
   $$\overline{\overline{\underset{\sim}{A}}} = \underset{\sim}{A}$$
   *(Note: `[3]` p. 8 omits the tilde under the right-hand $\underset{\sim}{A}$; corrected here.)*
8. **De Morgan's Principles (also hold for fuzzy sets, `[3]` p. 5):**
   $$\overline{\underset{\sim}{A} \cap \underset{\sim}{B}} = \overline{\underset{\sim}{A}} \cup \overline{\underset{\sim}{B}}, \qquad \overline{\underset{\sim}{A} \cup \underset{\sim}{B}} = \overline{\underset{\sim}{A}} \cap \overline{\underset{\sim}{B}}$$
9. **Properties that do NOT hold (Extended Excluded Middle Axioms, `[3]` pp. 5–7):**
   $$\underset{\sim}{A} \cup \overline{\underset{\sim}{A}} \neq X, \qquad \underset{\sim}{A} \cap \overline{\underset{\sim}{A}} \neq \emptyset$$
   Because a fuzzy set and its complement can overlap.

---

## Q29. Concrete Masonry Units (CMUs) — Union, Intersection, and Difference

*Method: Exact same worked procedure as `[3]` p. 11 and `[4]` pp. 8–9 (Problem 1, Methane biofilters).*

### Given
Universe $X = \{1, 2, 3, 4\}$:
$$\underset{\sim}{A} = \left\{ \frac{0.15}{1} + \frac{0.25}{2} + \frac{0.6}{3} + \frac{0.9}{4} \right\}, \qquad \underset{\sim}{B} = \left\{ \frac{0.2}{1} + \frac{0.3}{2} + \frac{0.5}{3} + \frac{0.8}{4} \right\}$$

### Step-by-Step Computation
First compute complements $\mu_{\overline{\underset{\sim}{A}}}(x) = 1 - \mu_{\underset{\sim}{A}}(x)$ and $\mu_{\overline{\underset{\sim}{B}}}(x) = 1 - \mu_{\underset{\sim}{B}}(x)$:

| $x$ | $\mu_{\underset{\sim}{A}}(x)$ | $\mu_{\underset{\sim}{B}}(x)$ | $\mu_{\overline{\underset{\sim}{A}}}(x)$ | $\mu_{\overline{\underset{\sim}{B}}}(x)$ | $\max(\mu_{\underset{\sim}{A}}, \mu_{\underset{\sim}{B}})$ | $\min(\mu_{\underset{\sim}{A}}, \mu_{\underset{\sim}{B}})$ | $\min(\mu_{\underset{\sim}{A}}, \mu_{\overline{\underset{\sim}{B}}})$ | $\min(\mu_{\underset{\sim}{B}}, \mu_{\overline{\underset{\sim}{A}}})$ |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 0.15 | 0.2 | 0.85 | 0.8 | **0.2** | **0.15** | **0.15** | **0.2** |
| 2 | 0.25 | 0.3 | 0.75 | 0.7 | **0.3** | **0.25** | **0.25** | **0.3** |
| 3 | 0.6 | 0.5 | 0.4 | 0.5 | **0.6** | **0.5** | **0.5** | **0.4** |
| 4 | 0.9 | 0.8 | 0.1 | 0.2 | **0.9** | **0.8** | **0.2** | **0.1** |

### Final Answers
1. **Union ($\underset{\sim}{A} \cup \underset{\sim}{B}$):**
   $$\underset{\sim}{A} \cup \underset{\sim}{B} = \max\!\left\{\mu_{\underset{\sim}{A}}(x),\, \mu_{\underset{\sim}{B}}(x)\right\} = \left\{ \frac{0.2}{1} + \frac{0.3}{2} + \frac{0.6}{3} + \frac{0.9}{4} \right\}$$

2. **Intersection ($\underset{\sim}{A} \cap \underset{\sim}{B}$):**
   $$\underset{\sim}{A} \cap \underset{\sim}{B} = \min\!\left\{\mu_{\underset{\sim}{A}}(x),\, \mu_{\underset{\sim}{B}}(x)\right\} = \left\{ \frac{0.15}{1} + \frac{0.25}{2} + \frac{0.5}{3} + \frac{0.8}{4} \right\}$$

3. **Differences ($\underset{\sim}{A} \mid \underset{\sim}{B}$ and $\underset{\sim}{B} \mid \underset{\sim}{A}$):**
   - **$\underset{\sim}{A} \mid \underset{\sim}{B} = \underset{\sim}{A} \cap \overline{\underset{\sim}{B}} = \min\!\left\{\mu_{\underset{\sim}{A}}(x),\, \mu_{\overline{\underset{\sim}{B}}}(x)\right\}$:**
     $$\underset{\sim}{A} \mid \underset{\sim}{B} = \left\{ \frac{0.15}{1} + \frac{0.25}{2} + \frac{0.5}{3} + \frac{0.2}{4} \right\}$$
   - **$\underset{\sim}{B} \mid \underset{\sim}{A} = \underset{\sim}{B} \cap \overline{\underset{\sim}{A}} = \min\!\left\{\mu_{\underset{\sim}{B}}(x),\, \mu_{\overline{\underset{\sim}{A}}}(x)\right\}$:**
     $$\underset{\sim}{B} \mid \underset{\sim}{A} = \left\{ \frac{0.2}{1} + \frac{0.3}{2} + \frac{0.4}{3} + \frac{0.1}{4} \right\}$$

*(Complements for reference: $\overline{\underset{\sim}{A}} = \left\{\dfrac{0.85}{1} + \dfrac{0.75}{2} + \dfrac{0.4}{3} + \dfrac{0.1}{4}\right\}$, $\overline{\underset{\sim}{B}} = \left\{\dfrac{0.8}{1} + \dfrac{0.7}{2} + \dfrac{0.5}{3} + \dfrac{0.2}{4}\right\}$.)*

---

## Q30. Total Suspended Solids (TSS) in Rivers — Union, Intersection, and Difference

*Method: Exact same worked procedure as `[3]` p. 11 and `[4]` pp. 8–9 (Problem 1).*

### Given
Universe $X = \{\text{winter, spring, summer, fall}\}$:
$$\underset{\sim}{A} = \left\{ \frac{0.15}{\text{winter}} + \frac{0.33}{\text{spring}} + \frac{0.52}{\text{summer}} + \frac{0.25}{\text{fall}} \right\}, \qquad \underset{\sim}{B} = \left\{ \frac{0.1}{\text{winter}} + \frac{0.55}{\text{spring}} + \frac{0.9}{\text{summer}} + \frac{0.2}{\text{fall}} \right\}$$

### Step-by-Step Computation
First compute complements $\mu_{\overline{\underset{\sim}{A}}}(x) = 1 - \mu_{\underset{\sim}{A}}(x)$ and $\mu_{\overline{\underset{\sim}{B}}}(x) = 1 - \mu_{\underset{\sim}{B}}(x)$:

| Season ($x$) | $\mu_{\underset{\sim}{A}}(x)$ | $\mu_{\underset{\sim}{B}}(x)$ | $\mu_{\overline{\underset{\sim}{A}}}(x)$ | $\mu_{\overline{\underset{\sim}{B}}}(x)$ | $\max(\mu_{\underset{\sim}{A}}, \mu_{\underset{\sim}{B}})$ | $\min(\mu_{\underset{\sim}{A}}, \mu_{\underset{\sim}{B}})$ | $\min(\mu_{\underset{\sim}{A}}, \mu_{\overline{\underset{\sim}{B}}})$ | $\min(\mu_{\underset{\sim}{B}}, \mu_{\overline{\underset{\sim}{A}}})$ |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| winter | 0.15 | 0.1 | 0.85 | 0.9 | **0.15** | **0.1** | **0.15** | **0.1** |
| spring | 0.33 | 0.55 | 0.67 | 0.45 | **0.55** | **0.33** | **0.33** | **0.55** |
| summer | 0.52 | 0.9 | 0.48 | 0.1 | **0.9** | **0.52** | **0.1** | **0.48** |
| fall | 0.25 | 0.2 | 0.75 | 0.8 | **0.25** | **0.2** | **0.25** | **0.2** |

### Final Answers
1. **Union ($\underset{\sim}{A} \cup \underset{\sim}{B}$):**
   $$\underset{\sim}{A} \cup \underset{\sim}{B} = \max\!\left\{\mu_{\underset{\sim}{A}}(x),\, \mu_{\underset{\sim}{B}}(x)\right\} = \left\{ \frac{0.15}{\text{winter}} + \frac{0.55}{\text{spring}} + \frac{0.9}{\text{summer}} + \frac{0.25}{\text{fall}} \right\}$$

2. **Intersection ($\underset{\sim}{A} \cap \underset{\sim}{B}$):**
   $$\underset{\sim}{A} \cap \underset{\sim}{B} = \min\!\left\{\mu_{\underset{\sim}{A}}(x),\, \mu_{\underset{\sim}{B}}(x)\right\} = \left\{ \frac{0.1}{\text{winter}} + \frac{0.33}{\text{spring}} + \frac{0.52}{\text{summer}} + \frac{0.2}{\text{fall}} \right\}$$

3. **Differences ($\underset{\sim}{A} \mid \underset{\sim}{B}$ and $\underset{\sim}{B} \mid \underset{\sim}{A}$):**
   - **$\underset{\sim}{A} \mid \underset{\sim}{B} = \underset{\sim}{A} \cap \overline{\underset{\sim}{B}} = \min\!\left\{\mu_{\underset{\sim}{A}}(x),\, \mu_{\overline{\underset{\sim}{B}}}(x)\right\}$:**
     $$\underset{\sim}{A} \mid \underset{\sim}{B} = \left\{ \frac{0.15}{\text{winter}} + \frac{0.33}{\text{spring}} + \frac{0.1}{\text{summer}} + \frac{0.25}{\text{fall}} \right\}$$
   - **$\underset{\sim}{B} \mid \underset{\sim}{A} = \underset{\sim}{B} \cap \overline{\underset{\sim}{A}} = \min\!\left\{\mu_{\underset{\sim}{B}}(x),\, \mu_{\overline{\underset{\sim}{A}}}(x)\right\}$:**
     $$\underset{\sim}{B} \mid \underset{\sim}{A} = \left\{ \frac{0.1}{\text{winter}} + \frac{0.55}{\text{spring}} + \frac{0.48}{\text{summer}} + \frac{0.2}{\text{fall}} \right\}$$

*(Complements for reference: $\overline{\underset{\sim}{A}} = \left\{\dfrac{0.85}{\text{winter}} + \dfrac{0.67}{\text{spring}} + \dfrac{0.48}{\text{summer}} + \dfrac{0.75}{\text{fall}}\right\}$, $\overline{\underset{\sim}{B}} = \left\{\dfrac{0.9}{\text{winter}} + \dfrac{0.45}{\text{spring}} + \dfrac{0.1}{\text{summer}} + \dfrac{0.8}{\text{fall}}\right\}$.)*

---

## Appendix: Source Coverage & Handwritten-Note Corrections

### Minor Typos Spotted in `resource.zip` (Watch Out When Studying!)
| File & Page | Issue in Handwritten PDF | Correct Form |
|---|---|---|
| `[00]` p. 3 | Lists `"CANNOT YES"` in 5-level YES/NO scale | Usually `"CANNOT SAY"` |
| `[03]` p. 3 | Y-axis tick mislabeled `0.5 = 3/4` | `0.75 = 3/4` |
| `[04]` pp. 1, 12 | Subset of `[03]` — omits `[03]` pp. 2–3, bottom half of `[30]`, and pp. 15–16 | Always refer to `[03]` instead of `[04]` |
| `[05]` p. 10 | Writes normality as `"for all x ∈ X"` (contradicts `[05]` p. 9 `core(A) ≠ ∅`) | `"for at least one x ∈ X"` |
| `[05]` p. 13 | Trapezoid calls `[b, c]` `"lower/upper support"` | Standard term: `[b, c]` is the **core**, `(a, d)` is the **support** |
| `[05]` p. 15 | Gaussian sketch draws `s=0.5` wider than `s=2` | Larger `s` gives a **wider** curve (shown accurately in Q23 figure above) |
| `[05]` p. 16 | Generalized bell writes `|(x - c)/b|^{2b}` | Standard formula is `|(x - c)/a|^{2b}` |
| `[1]` p. 8 | Identity list omits $A \cap \emptyset = \emptyset$ | Included in Q16 and `[3]` p. 8 |
| `[3]` p. 8 | Involution writes $\overline{\overline{\underset{\sim}{A}}} = A$ (missing tilde) | $\overline{\overline{\underset{\sim}{A}}} = \underset{\sim}{A}$ |
| `[4]` pp. 4, 5, 14, 15 | Ex. 1 writes `0.5/2` twice instead of `0.5/3`; Ex. 2 writes `0.4/4` instead of `0.6/4`; Prob. 5(a) labels union result with `∩` | Watch for those if revising worked examples from `[4]` |

### Coverage Summary
- **Directly answered from `resource.zip`:** Q1 (brief), Q2, Q3, Q4, Q5, Q6 (applicable), Q7, Q8, Q9, Q10, Q12, Q15, Q16, Q17, Q20/Q26, Q22/Q27 (graphical + Problem 5 numerical), Q23, Q25, Q28.
- **Constructed using `resource.zip` notation/methods (not explicitly written out in PDFs):** Q6 (not-applicable side), Q11, Q13, Q14 ($\mu(d/h)$ curves), Q18 ($\mu_{\text{Rod}}$ curve), Q19, Q21, Q22/Q27 (general $\alpha$ proof), Q24, Q29 & Q30 (solved using the exact difference method of `[3]` p. 11 and `[4]` p. 9 Problem 1).
