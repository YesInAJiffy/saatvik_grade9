# Section 1

## Core Concepts: What is a Periodic Function?

A **periodic function** is a function whose outputs repeat at regular, predictable intervals over its entire domain. Think of a Ferris wheel spinning, the hands of a clock, or sound waves.

### Key Vocabulary

* **Cycle:** One complete repeating pattern of the graph.
* **Period ($P$):** The horizontal length (change in $x$) of one complete cycle.
* Mathematical Definition: $f(x + P) = f(x)$ for all $x$ in the domain.
* **Shortcut Formula:** $\text{Period} = x_{\text{end}} - x_{\text{start}}$ (e.g., distance from one peak to the very next peak, or one valley to the next valley).


* **Midline:** The horizontal line right in the middle between the maximum and minimum values.
* **Formula:** $y = \frac{\text{Max} + \text{Min}}{2}$


* **Amplitude:** The vertical distance from the midline to the maximum (or minimum) value.
* **Formula:** $A = \frac{\text{Max} - \text{Min}}{2}$



---

## Strategy Flow: Evaluating Large or Negative Inputs

When a worksheet asks you to find something like $g(29)$ or $f(-5\pi)$ and your graph only goes from $-5$ to $5$, use this process:

```
[ Given: Function value f(target) and Period P ]
                       │
                       ▼
[ Step 1: Add or subtract multiples of P to land inside the visible graph ]
    • If target is too BIG:   Subtract P repeatedly (target - k·P)
    • If target is too SMALL: Add P repeatedly      (target + k·P)
                       │
                       ▼
[ Step 2: Check if the new x-value is visible on your graph/table ]
    • For example, if P = 4 and target = 29:
      29 - (7 × 4) = 29 - 28 = 1  -->  Look up x = 1!
                       │
                       ▼
[ Step 3: Read the y-value from the graph or table ]

```

---

## Section-by-Section Guide & Hints for Your Worksheet

### 1. Graphs with Integer Periods (Questions 1–4)

* **Questions 1 & 2 (Graph of $g$):**
* **Finding the Period (Q1):** Pick a distinct feature, like a peak (maximum). There is a peak at $x = -4$, another at $x = 0$, and another at $x = 4$. The horizontal distance between them is $4 - 0 = 4$. So the period is **$P = 4$**.


* **Evaluating (Q2):** Add or subtract multiples of $4$ to bring each $x$-value into the visible window $[-5, 5]$:


* $g(9)$: Subtract $4$ twice ($9 - 8 = 1$), so $g(9) = g(1)$.
* $g(-12)$: Add $4$ three times ($-12 + 12 = 0$), so $g(-12) = g(0)$.
* $g(29)$: Subtract $4 \times 7 = 28$ ($29 - 28 = 1$), so $g(29) = g(1)$.




* **Questions 3 & 4 (Graph of $h$):**
* Note that the graph image for $h$ is missing from the PDF text, so check your printed copy!
* **How to solve:** Find the distance between two consecutive peaks or valleys to get $P$. Then add/subtract multiples of $P$ until the input lands inside the visible $x$-values of $h$.





---

### 2. Graphs with $\pi$ in the Period (Questions 5–8)

Working with $\pi$ works the exact same way—just treat $\pi$ like a variable when adding or subtracting fractions!

* **Questions 5 & 6 (Graph of $f$):**
* **Finding the Period (Q5):** The graph hits the midline going *up* at $x = 0$, goes up to a peak at $\frac{\pi}{2}$, crosses down at $\pi$, hits a valley at $\frac{3\pi}{2}$, and returns to the midline going *up* at $x = 2\pi$. So **$P = 2\pi$**.


* **Evaluating (Q6):** Add or subtract multiples of $2\pi$:
* $f(10\pi)$: $10\pi - 5(2\pi) = 0 \implies f(0)$.
* $f(-5\pi)$: $-5\pi + 3(2\pi) = \pi \implies f(\pi)$.
* $f(\frac{9\pi}{2})$: Notice $\frac{9\pi}{2} = 4.5\pi$. Subtract $4\pi$ ($2$ periods) to get $\frac{\pi}{2} \implies f(\frac{\pi}{2})$.




* **Questions 7 & 8 (Graph of $k$):**
* **Finding the Period (Q7):** The problem states **two complete cycles** are shown from $x = -\pi$ to $x = \pi$.


* Total width: $\pi - (-\pi) = 2\pi$.
* Width of **one** cycle: $\frac{2\pi}{2} = \pi$. So **$P = \pi$**.




* **Evaluating (Q8):** Add or subtract multiples of $\pi$:
* $k(3\pi)$: $3\pi - 3\pi = 0 \implies k(0)$.
* $k(\frac{5\pi}{4})$: $\frac{5\pi}{4} - \pi = \frac{\pi}{4} \implies k(\frac{\pi}{4})$.
* $k(-\frac{5\pi}{2})$: $-\frac{5\pi}{2} + 3\pi = \frac{\pi}{2} \implies k(\frac{\pi}{2})$.





---

### 3. Periodic Tables & Algebraic Expressions (Questions 9–10)

Here, you don't have a graph—just a table of known $(x, y)$ pairs and the period $P$.

* **Question 9 ($P = 7$):**
* **Rule:** Adding or subtracting any multiple of $7$ ($7k$) leaves the output unchanged: $f(x + 7k) = f(x)$.


* **For a) $f(8)$:** $8 - 7 = 1$, so $f(8) = f(1) = -1$.


* **For b) $f(-6)$:** $-6 + 7 = 1$, so $f(-6) = f(1) = -1$.


* **For c) $f(f(10))$:** Start inside! Find $f(10)$ from the table ($7$). Then find $f(7)$. Since $7 - 7 = 0$, $f(7) = f(0) = 2$.


* **For d) $f(7k + 4)$:** Since $k$ is an integer, $7k$ represents complete cycles. You can ignore $7k$ completely! $f(7k + 4) = f(4)$. Subtract $7$: $4 - 7 = -3$, so $f(-3) = 4$.




* **Question 10 ($g(x + 10) = g(x) \implies P = 10$):**
* Use the exact same strategy, adding/subtracting multiples of **$10$**:


* $g(27) = g(7)$
* $g(-7) = g(3)$
* $g(g(10))$: First find $g(10) = g(0) = 4$. Wait—is $4$ in the table? No! Check if $g(10)$ or the table has a typo on your sheet, or check if $g(10)$ goes to $g(4)$. (Often these are designed so the inner output matches a table value after shifting by $P$!).
* $g(10k - 3) = g(-3) = g(7)$.







---

### 4. Real-World Modeling: The Toy Car (Question 11)

Let's visualize the physical setup:

* The circular track has a center **20 inches** from the wall, and at $t = 0$, the car starts at the wall (distance $= 0$ inches).


* This means the **radius** of the circle is **$20$ inches**, and the **diameter** is **$40$ inches**.
* As the car drives around the track:
* **Minimum distance** (closest to wall): **$0$ inches** (at $t = 0$ s).


* **Midline distance** (at the top/bottom of the circle): **$20$ inches**.
* **Maximum distance** (farthest from wall): **$40$ inches**.


* **Period:** One full lap takes **$8$ seconds**.


* Divide one lap into **4 quarters** ($\frac{8}{4} = 2$ seconds each):
* $t = 0$ s: Distance $= 0$ (Min)
* $t = 2$ s: Distance $= 20$ (Midline, going up)
* $t = 4$ s: Distance $= 40$ (Max)
* $t = 6$ s: Distance $= 20$ (Midline, going down)
* $t = 8$ s: Distance $= 0$ (Min — completes 1 full cycle!)





#### Understanding Concavity & Rate of Change (Part B)

To answer questions about an interval $(t_1, t_2)$ on a periodic curve:

```
         Peak (Concave Down)
             . - ~ ~ ~ - .
         , '               ' ,
       ,  Increasing     Decreasing  ,
      ,   Concave Down   Concave Down ,
     /                                 \
----+-----------------------------------+----  <-- Midline (Inflection Points)
     \                                 /
      ,   Decreasing     Increasing   ,
       ,  Concave Up     Concave Up  ,
         ' .               . '
             ' - . _ . - '
        Valley (Concave Up)

```

* **Positive vs. Negative:** Is the curve above the $x$-axis ($d(t) > 0$) or below? Since distance from a wall cannot be negative, $d$ is always **positive** (except 0 when touching the wall).
* **Increasing vs. Decreasing:** Reading left-to-right, is the graph going **up** (increasing) or **down** (decreasing)?
* **Concavity & Rate of Change (Crucial AP Precalculus Rule!):**
* **Concave UP** (shaped like a cup $\cup$): The **rate of change (slope) is INCREASING**.
* **Concave DOWN** (shaped like a frown $\cap$): The **rate of change (slope) is DECREASING**.



---
# Section 2


## Part I: Sine, Cosine, and Tangent on a Circle

In Geometry, you learned **SOH-CAH-TOA** for right triangles. In AP Precalculus, we expand that to **any angle $\theta$** placed in standard position on a circle of radius $r$ centered at the origin $(0,0)$.

### Core Definitions

If the terminal ray of an angle $\theta$ intersects a circle of radius $r$ at point $(x, y)$:

* **Sine ($\sin\theta$):** The ratio of the **vertical displacement ($y$)** to the radius ($r$).

$$\sin\theta = \frac{y}{r}$$


* **Cosine ($\cos\theta$):** The ratio of the **horizontal displacement ($x$)** to the radius ($r$).

$$\cos\theta = \frac{x}{r}$$


* **Tangent ($\tan\theta$):** The ratio of the **vertical displacement ($y$)** to the **horizontal displacement ($x$)** (which is also the slope of the terminal ray!).

$$\tan\theta = \frac{y}{x} = \frac{\sin\theta}{\cos\theta}$$



*(Note: Radius $r$ is **always positive**, because it is a distance from the origin. The signs of $x$ and $y$ depend on the quadrant!)*

---

### Decision Flow: Finding Trig Values from a Circle Point

```
[ Given: A point P(x, y) on a circle of radius r ]
                       │
                       ▼
[ Step 1: Identify which point the angle's terminal ray ACTUALLY hits ]
    • Watch out for distractor points reflected across axes!
    • Example: If ray hits Q(-x, y), use Q's coordinates, not P's.
                       │
                       ▼
[ Step 2: Assign signs based on the Quadrant ]
    • Quadrant I   (+, +)  -->  sin(+), cos(+), tan(+)
    • Quadrant II  (-, +)  -->  sin(+), cos(-), tan(-)
    • Quadrant III (-, -)  -->  sin(-), cos(-), tan(+)
    • Quadrant IV  (+, -)  -->  sin(-), cos(+), tan(-)
                       │
                       ▼
[ Step 3: Plug into the ratio ]
    • sin θ = y / r
    • cos θ = x / r
    • tan θ = y / x

```

---

### Quick Tip for Lines Through the Origin (Questions 15–16)

If a terminal ray lies on a line like $y = mx$:

* The slope $m$ is directly equal to $\tan\theta = \frac{y}{x}$.
* To find a missing coordinate, just plug the known coordinate into $y = mx$ and solve!
* **Symmetry across the origin (like Q16):** Moving from a point $P(x, y)$ in Quadrant II straight through the origin to a point $S$ in Quadrant IV flips the signs of **both** coordinates: $S = (-x, -y)$.

---

### Watch Out: Worksheet Check for Part I

* **Questions 1, 3, 5, 7, 8:** These AP-style wording questions test whether you know *why* a ratio works. Remember:
* **Sine** = **vertical** displacement from the **$x$-axis** $\div$ radius.
* **Cosine** = **horizontal** displacement from the **$y$-axis** $\div$ radius.
* **Tangent** = **vertical** displacement $\div$ **horizontal** displacement.


* **Questions 9–14:** The handwritten answers on your sheet ($-\frac{3}{5}, -\frac{4}{5}, -\frac{4}{3}, \frac{3}{5}, -\frac{4}{5}, \frac{4}{3}$) are all **correct**! Just note the small typo in the printed prompt/work where the angle is labeled by the point letter ($Q, R, S$).



---

---

## Part II: Radian Angle Measures

A **radian** is simply a different unit for measuring angles, based on the radius of a circle.

* One full circle = $360^\circ = \mathbf{2\pi}$ **radians**.
* Half a circle = $180^\circ = \mathbf{\pi}$ **radians**.
* Quarter of a circle = $90^\circ = \mathbf{\frac{\pi}{2}}$ **radians**.

### Standard Position Rules

* Start on the **positive $x$-axis** (angle $= 0$).
* **Positive angles** rotate **counter-clockwise** (up and around).
* **Negative angles** rotate **clockwise** (down and around).

---

### The Quadrant Boundary Map

Use these landmark values to quickly figure out which quadrant any fraction of $\pi$ lands in:

```
                  π/2 (0.5π)
                       ▲
        Quadrant II    │    Quadrant I
         (0.5π to π)   │    (0 to 0.5π)
                       │
   π (1.0π) ◄──────────┼──────────► 0 or 2π (2.0π)
                       │
        Quadrant III   │    Quadrant IV
         (π to 1.5π)   │    (1.5π to 2π)
                       ▼
                 3π/2 (1.5π)

```

---

### Fraction Cheat Sheet: Counting Around the Circle

Every common angle has a **denominator** ($3$, $4$, or $6$) that tells you how big its "reference slice" is. Just compare the **numerator** to the **denominator** (and double the denominator for $2\pi$):

| Denominator | Full Half-Circle ($\pi$) | Full Circle ($2\pi$) | Quadrant I | Quadrant II ($< \pi$) | Quadrant III ($> \pi$) | Quadrant IV ($< 2\pi$) |
| --- | --- | --- | --- | --- | --- | --- |
| **3** ($60^\circ$ slices) | $\frac{3\pi}{3}$ | $\frac{6\pi}{3}$ | $\frac{\pi}{3}$ | $\frac{2\pi}{3}$ | $\frac{4\pi}{3}$ | $\frac{5\pi}{3}$ |
| **4** ($45^\circ$ slices) | $\frac{4\pi}{4}$ | $\frac{8\pi}{4}$ | $\frac{\pi}{4}$ | $\frac{3\pi}{4}$ | $\frac{5\pi}{4}$ | $\frac{7\pi}{4}$ |
| **6** ($30^\circ$ slices) | $\frac{6\pi}{6}$ | $\frac{12\pi}{6}$ | $\frac{\pi}{6}$ | $\frac{5\pi}{6}$ | $\frac{7\pi}{6}$ | $\frac{11\pi}{6}$ |

**Mental Trick:**

* If the numerator is **1 less** than the denominator $\implies$ **Quadrant II** (e.g., $\frac{2\pi}{3}, \frac{3\pi}{4}, \frac{5\pi}{6}$).
* If the numerator is **1 more** than the denominator $\implies$ **Quadrant III** (e.g., $\frac{4\pi}{3}, \frac{5\pi}{4}, \frac{7\pi}{6}$).
* If the numerator is **1 less** than *twice* the denominator $\implies$ **Quadrant IV** (e.g., $\frac{5\pi}{3}, \frac{7\pi}{4}, \frac{11\pi}{6}$).

---

### Quick Catch on Your Worksheet's Highlighted/Written Answers!

Double-check two small typos I spotted on your PDF so you don't lose points:

1. **Worksheet B, Question 3 ($m\angle S$):** The handwritten note says $\frac{11\pi}{4}$. For a $\frac{\pi}{4}$ angle in Quadrant IV, it should be **$\frac{7\pi}{4}$** (since $2\pi = \frac{8\pi}{4}$, one slice less is $\frac{7\pi}{4}$).


2. **Worksheet B, Question 33:** The angle points straight down to the negative $y$-axis. The highlighted option is **(C) $\frac{3\pi}{4}$**, which is in Quadrant II. The correct answer for straight down is **(D) $\frac{3\pi}{2}$**.



*(For angles larger than $2\pi$ like in Question 11, just subtract $2\pi$ until it lands between $0$ and $2\pi$! For example, $\frac{13\pi}{6} - \frac{12\pi}{6} = \frac{\pi}{6}$, which is Quadrant I.)*

