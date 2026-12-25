# 🧬 Evolutionary Algorithms & Numerical Optimization
## 📘 Day 02 — Mathematical Foundations of Optimization

**15-Day Beginner-to-Advanced Learning Journey**  
Previous: Day 01 — Introduction to Optimization  
Next: Day 03 — Numerical Optimization Basics

---

## 🎯 Learning Objectives

By the end of this lesson, you should be able to:
- Understand variables, constants, equations, and functions.
- Calculate the slope of a straight line.
- Explain derivatives as rates of change.
- Differentiate simple expressions using basic rules.
- Find stationary points and classify them.
- Evaluate functions and approximate derivatives using Python.

## 🔁 1. Quick Revision of Day 1

**Optimization** means finding the best possible solution while satisfying given conditions.

| Concept | Meaning | Example |
|---|---|---|
| Maximization | Find the highest value | Maximize profit |
| Minimization | Find the lowest value | Minimize cost |
| Decision variables | Values we can control | Products to manufacture |
| Objective function | What we want to optimize | Profit function |
| Constraints | Conditions or limitations | Production capacity |
| Feasible solution | Satisfies all constraints | Valid production plan |
| Optimal solution | Best feasible solution | Highest profit within limits |

## 🔢 2. Variables and Constants

A **variable** is a quantity that can change. A **constant** is a fixed value in an expression.

Example:

```text
y = 2x + 3
```

- `x` is the variable.
- `2` and `3` are constants.
- `y` depends on the value of `x`.

| x | Calculation | y |
|---:|---|---:|
| 1 | 2 × 1 + 3 | 5 |
| 2 | 2 × 2 + 3 | 7 |
| 3 | 2 × 3 + 3 | 9 |

## 🧮 3. Equations and Functions

An **equation** states that two expressions are equal.

Example:

\[
2x+3=11
\]
\[
2x=11-3=8
\]
\[
x=4
\]

A **function** is a rule that maps an input to an output.

\[
f(x)=2x+3
\]

For \(x=4\):

\[
f(4)=2(4)+3=11
\]

Input = 4; Output = 11.

> 💡 An equation is a statement of equality. A function is a rule that maps inputs to outputs.

## 📈 4. Understanding a Function

Consider:

\[
f(x)=x^2
\]

| x | f(x) |
|---:|---:|
| 0 | 0 |
| 1 | 1 |
| 2 | 4 |
| 3 | 9 |
| 4 | 16 |

A function can be represented by an expression, a table, a graph, or Python code.

## 📊 5. What Is a Graph?

A graph visually represents the relationship between variables.

- Horizontal axis: **x-axis**
- Vertical axis: **y-axis**
- A point is written as \((x,y)\).

For \(y=2x+1\), some points are (0, 1), (1, 3), and (2, 5). These points form a straight line.

Graphs help us understand whether a function is increasing or decreasing and where it may reach a maximum or minimum.

## 📐 6. What Is Slope?

**Slope** measures how steep a straight line is.

\[
m=\frac{y_2-y_1}{x_2-x_1}
\]

### Worked example

Given points (1, 3) and (3, 7):

\[
m=\frac{7-3}{3-1}=\frac{4}{2}=2
\]

✅ **Answer: Slope = 2.** For every increase of 1 in x, y increases by 2.

Types of slope:
- ↗️ Positive: rises from left to right.
- ↘️ Negative: falls from left to right.
- ➖ Zero: horizontal line.
- Undefined: vertical line.

## 📉 7. What Is a Derivative?

A **derivative** measures how quickly a function changes with respect to its input. It is the rate of change and gives the slope of the tangent to a curve at a point.

Notation:

\[
f'(x) \qquad \text{or} \qquad \frac{dy}{dx}
\]

Example:

\[
f(x)=x^2 \quad \Rightarrow \quad f'(x)=2x
\]

At \(x=3\):

\[
f'(3)=2(3)=6
\]

The slope of the curve at x = 3 is 6.

**Why useful?** Derivatives help identify candidate points for local maximum and minimum values.

## ✏️ 8. Basic Rules of Differentiation

### Rule 1 — Constant rule

\[
\frac{d}{dx}(7)=0
\]

The derivative of a constant is zero.

### Rule 2 — Power rule

\[
\frac{d}{dx}(x^n)=nx^{n-1}
\]

Examples:

| Function | Derivative |
|---|---|
| \(x^2\) | \(2x\) |
| \(x^3\) | \(3x^2\) |
| \(x^4\) | \(4x^3\) |

### Rule 3 — Constant multiple rule

\[
\frac{d}{dx}(5x^3)=5(3x^2)=15x^2
\]

### Rule 4 — Sum and difference rule

Differentiate each term separately.

\[
f(x)=x^2+3x+5
\]
\[
\boxed{f'(x)=2x+3}
\]

## 📝 9. Worked Derivative Example

Find the derivative:

\[
f(x)=3x^3+4x^2+5x+8
\]

Differentiate each term:

- \(3x^3 \rightarrow 9x^2\)
- \(4x^2 \rightarrow 8x\)
- \(5x \rightarrow 5\)
- \(8 \rightarrow 0\)

✅ **Final answer:**

\[
\boxed{f'(x)=9x^2+8x+5}
\]

## 🎯 10. Stationary Points

A **stationary point** is a point where the first derivative is zero.

\[
f'(x)=0
\]

At a smooth local maximum or minimum inside the domain, the slope is often zero. Setting the derivative equal to zero helps us find candidate points.

⚠️ A stationary point is not always a maximum or minimum. It can also be a flat point where the curve does not turn.

## 🧠 11. Worked Optimization Example

Find the minimum value of:

\[
f(x)=x^2-4x+3
\]

**Step 1 — Differentiate:**

\[
f'(x)=2x-4
\]

**Step 2 — Set the derivative equal to zero:**

\[
2x-4=0 \Rightarrow x=2
\]

**Step 3 — Calculate the second derivative:**

\[
f''(x)=2
\]

Since \(f''(2)=2>0\), the stationary point is a local minimum.

**Step 4 — Calculate the function value:**

\[
f(2)=2^2-4(2)+3=4-8+3=-1
\]

🏆 **Final answer:**
- Minimum occurs at \(x=2\).
- Minimum function value = \(-1\).
- Minimum point = \((2,-1)\).

## 🔍 12. Second Derivative Test

At a stationary point where \(f'(x)=0\):

| Condition | Interpretation |
|---|---|
| \(f''(x)>0\) | Local minimum |
| \(f''(x)<0\) | Local maximum |
| \(f''(x)=0\) | Test is inconclusive |

**Example A — Minimum**

\[
f(x)=x^2,\quad f'(x)=2x
\]

Set \(2x=0\), so \(x=0\). Since \(f''(x)=2>0\), this is a local minimum.

**Example B — Maximum**

\[
f(x)=-x^2,\quad f'(x)=-2x
\]

Set \(-2x=0\), so \(x=0\). Since \(f''(x)=-2<0\), this is a local maximum.

> ⚠️ For a function on a restricted interval, check the endpoints too. The second derivative test alone does not identify every global optimum.

## 🐍 13. Python — Evaluating a Function

Calculate \(f(x)=x^2-4x+3\) for integer values from 0 to 4.

```python
for x in range(5):
    y = x*x - 4*x + 3
    print("x =", x, "f(x) =", y)
```

Expected output:

```text
x = 0 f(x) = 3
x = 1 f(x) = 0
x = 2 f(x) = -1
x = 3 f(x) = 0
x = 4 f(x) = 3
```

**Observation:** The smallest value in this table is -1 at x = 2. This matches the result found using derivatives.

## 🧪 14. Python — Approximating a Derivative

A derivative can be approximated numerically using a small change \(h\).

### Forward difference formula

\[
f'(x)\approx\frac{f(x+h)-f(x)}{h}
\]

```python
x = 2
h = 0.001

fx = x*x - 4*x + 3
fxh = (x+h)*(x+h) - 4*(x+h) + 3

derivative = (fxh - fx) / h

print("Approximate derivative:", derivative)
```

Expected output: a value very close to 0.

The exact derivative is \(f'(x)=2x-4\). At \(x=2\), it equals 0. The numerical approximation may be a tiny value close to zero because of rounding and approximation error.

## 🚀 15. Why This Matters in Numerical Optimization

Derivatives provide information about the direction and rate of change:

- Positive derivative: function is increasing locally.
- Negative derivative: function is decreasing locally.
- Zero derivative: stationary-point candidate.

Many numerical optimization methods use derivatives to update a candidate solution. Methods to study later include:

- **Gradient Descent**
- **Newton's Method**

Evolutionary algorithms, which appear later in this course, usually do not require derivatives of the objective function.

## 📚 16. Day 2 Revision Notes

1. A variable is a quantity that can change.
2. A constant is a fixed value in an expression.
3. An equation states that two expressions are equal.
4. A function maps an input to an output.
5. A graph represents a relationship between variables.
6. Slope measures the steepness of a straight line.
7. Slope formula: \((y_2-y_1)/(x_2-x_1)\).
8. A derivative measures the rate of change of a function.
9. A derivative gives the tangent slope at a point.
10. Power rule: \(d(x^n)/dx=nx^{n-1}\).
11. Derivative of a constant = 0.
12. A stationary point satisfies \(f'(x)=0\).
13. The second derivative helps classify stationary points.
14. \(f''(x)>0\) at a stationary point indicates a local minimum.
15. \(f''(x)<0\) at a stationary point indicates a local maximum.

## 📝 17. Practice Questions

Try solving these without looking at the notes.

1. What is the difference between a variable and a constant?
2. If \(y=3x+2\), calculate y when \(x=4\).
3. Find the slope between (2, 4) and (4, 10).
4. Differentiate \(f(x)=x^2\).
5. Differentiate \(f(x)=5x^3\).
6. Differentiate \(f(x)=3x^2+4x+7\).
7. What does a derivative represent?
8. What condition is used to find stationary points?
9. Find the derivative of \(f(x)=x^2-6x+5\).
10. Find the stationary point of \(f(x)=x^2-6x+5\).
11. Use the second derivative test to classify the point in Q10.
12. Explain why derivatives are useful in optimization.

## 🧩 18. Short Quiz — Day 2

**Q1. Which of the following is a variable?**

- A. 10
- B. 25
- C. x
- D. 100

**Q2. What is the derivative of \(x^3\)?**

- A. \(x^2\)
- B. \(2x\)
- C. \(3x^2\)
- D. \(3x\)

**Q3. What is the derivative of a constant?**

- A. 1
- B. 0
- C. x
- D. 2

**Q4. The slope between (1, 2) and (3, 6) is:**

- A. 1
- B. 2
- C. 3
- D. 4

**Q5. A stationary point is found by setting:**

- A. \(f(x)=0\)
- B. \(f'(x)=0\)
- C. \(f''(x)=0\) always
- D. \(x=1\)

**Q6. If the second derivative is positive at a stationary point, it indicates:**

- A. Local maximum
- B. Local minimum
- C. No function
- D. Always an inflection point

**Q7. What is the derivative of \(4x^2+3x+5\)?**

- A. \(8x+3\)
- B. \(4x+3\)
- C. \(8x+5\)
- D. \(4x^2+3\)

<details>
<summary>✅ Click to reveal the answer key</summary>

| Question | Correct answer |
|---|---|
| Q1 | C — x |
| Q2 | C — \(3x^2\) |
| Q3 | B — 0 |
| Q4 | B — 2 |
| Q5 | B — \(f'(x)=0\) |
| Q6 | B — Local minimum |
| Q7 | A — \(8x+3\) |

</details>

## 🏠 19. Day 2 Homework

Complete these without looking at the answers.

1. Explain variables and constants with examples.
2. Calculate y for \(y=5x+2\) when \(x=3\).
3. Find the slope between (2, 3) and (5, 12).
4. Differentiate \(x^4+3x^2+2x+9\).
5. Find the stationary point of \(f(x)=x^2-8x+10\).
6. Use the second derivative test to classify the point.
7. Write a Python program to calculate \(f(x)=x^2-8x+10\) for integer x values from 0 to 8.
8. Explain how derivatives help in optimization.

## 📌 20. Day 2 Formula Sheet

| Topic | Formula |
|---|---|
| Slope | \(m=(y_2-y_1)/(x_2-x_1)\) |
| Power rule | \(d(x^n)/dx=nx^{n-1}\) |
| Constant rule | \(d(c)/dx=0\) |
| Sum rule | \(d[f(x)+g(x)]/dx=f'(x)+g'(x)\) |
| Stationary point | \(f'(x)=0\) |
| Forward difference | \(f'(x)\approx[f(x+h)-f(x)]/h\) |

### Second Derivative Test

- \(f''(x)>0\) → Local minimum
- \(f''(x)<0\) → Local maximum
- \(f''(x)=0\) → Test is inconclusive

## 📅 21. 15-Day Course Tracker

- [x] **Day 01** — Introduction to Optimization
- [x] **Day 02** — Mathematical Foundations of Optimization
- [ ] **Day 03** — Numerical Optimization Basics
- [ ] **Day 04–15** — Upcoming lessons

### ✅ Day 2 Study Checklist

- [ ] Read all concepts.
- [ ] Practise the derivative examples.
- [ ] Run both Python programs.
- [ ] Complete all practice questions.
- [ ] Attempt the quiz without checking the answer key.
- [ ] Complete the homework.

---

## 🎓 End of Day 2

**Next Lesson: Day 03 — Numerical Optimization Basics**

💡 **Study Tip:** Try solving each mathematical example by hand first. Then use Python to check your calculations. Understanding these foundations will make Gradient Descent, Newton's Method, and Evolutionary Algorithms easier to learn in upcoming lessons.

### 🐙 Suggested GitHub Repository Description

> Day 2 of my 15-Day Evolutionary Algorithms and Numerical Optimization learning journey. Exploring mathematical foundations, derivatives, functions, slopes, stationary points, optimization concepts, Python examples, practice questions, and MCQs.

**Suggested filename:** `Day_02_Mathematical_Foundations_of_Optimization.md`
