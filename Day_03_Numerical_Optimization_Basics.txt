# 🧬 Evolutionary Algorithms & Numerical Optimization
## 📘 Day 03 — Numerical Optimization Basics

**15-Day Beginner-to-Advanced Learning Journey**  
Previous lesson: Day 02 — Mathematical Foundations of Optimization  
Next lesson: Day 04 — Gradient Descent and Optimization Algorithms

---

## 🎯 Learning Objectives

By the end of Day 3, you should be able to:

- Explain what numerical optimization is.
- Understand the search space and candidate solutions.
- Identify objective functions and constraints.
- Distinguish local and global optima.
- Understand convex and non-convex functions at a basic level.
- Learn the idea of an optimization algorithm.
- Understand the exploration and exploitation balance.
- Use Python to search for the minimum of a simple function.

---

## 🔁 1. Quick Revision of Day 1 and Day 2

### Day 1 — Introduction to Optimization
- Optimization means finding the best possible solution.
- Maximization means finding the highest value.
- Minimization means finding the lowest value.
- Decision variables describe what we can control.
- An objective function describes what we want to optimize.
- Constraints describe limitations.

### Day 2 — Mathematical Foundations
- A function maps an input to an output.
- Slope measures the steepness of a line.
- A derivative measures the rate of change.
- A stationary point satisfies \(f'(x)=0\).
- The second derivative can help classify a stationary point.

Today we will connect these ideas to numerical optimization.

---

## 🧠 2. What Is Numerical Optimization?

**Numerical optimization** is the process of using numerical calculations and algorithms to find a good or optimal solution to a mathematical problem.

Instead of solving every problem using an exact algebraic formula, a numerical method repeatedly calculates and updates candidate solutions.

### Real-Life Examples

| Problem | Optimization goal |
|---|---|
| Delivery planning | Minimize travel distance or time |
| Manufacturing | Minimize production cost |
| Business planning | Maximize profit |
| Machine learning | Minimize prediction error |
| Engineering design | Improve performance under constraints |

💡 **Simple idea:** Start with a possible solution, evaluate it, improve it, and repeat until a stopping condition is reached.

---

## 🔎 3. Important Terms in Numerical Optimization

### 1. Search Space

The **search space** is the set of all possible values that the decision variables are allowed to take.

Example:

\[
0 \leq x \leq 10
\]

The search space contains all real values from 0 to 10.

If we only allow integer values, the possible values are:

```text
0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
```

### 2. Candidate Solution

A candidate solution is one possible answer being evaluated.

For example, if \(x\) must be between 0 and 10, then \(x=4\) is a candidate solution.

### 3. Objective Function

The objective function gives a score or value to a candidate solution.

Example:

\[
f(x)=x^2
\]

If \(x=4\):

\[
f(4)=4^2=16
\]

### 4. Constraints

Constraints are rules that candidate solutions must satisfy.

Example:

\[
x \geq 0,\quad x \leq 10
\]

A value such as \(x=12\) violates the constraint.

### 5. Fitness or Objective Value

The objective value tells us how good a candidate is according to the objective function.

In evolutionary algorithms, the term **fitness** is often used for a measure of solution quality. The exact fitness definition depends on whether the problem is a maximization or minimization problem.

---

## 🎯 4. Minimization and Maximization

Optimization problems commonly have two goals.

### Minimization

Find the smallest possible function value.

Example:

\[
f(x)=x^2
\]

For real \(x\), the minimum occurs at:

\[
x=0,\quad f(0)=0
\]

### Maximization

Find the largest possible function value.

Example:

\[
f(x)=-x^2
\]

For real \(x\), the maximum occurs at:

\[
x=0,\quad f(0)=0
\]

### Important Difference

| Minimization | Maximization |
|---|---|
| Find the lowest value | Find the highest value |
| Example: minimize cost | Example: maximize profit |
| Often written as \(\min f(x)\) | Often written as \(\max f(x)\) |

---

## 🏔️ 5. Local Optimum vs Global Optimum

This is one of the most important ideas in optimization.

### Local Minimum

A point is a local minimum if its function value is no greater than the values at nearby points.

### Global Minimum

A point is a global minimum if its function value is the smallest over the entire allowed search space.

### Local Maximum

A point is a local maximum if its function value is no less than the values at nearby points.

### Global Maximum

A point is a global maximum if its function value is the largest over the entire allowed search space.

| Type | Meaning |
|---|---|
| Local minimum | Lowest in a nearby region |
| Global minimum | Lowest in the entire search space |
| Local maximum | Highest in a nearby region |
| Global maximum | Highest in the entire search space |

💡 A function can have several local minima but only one global minimum, although multiple points can share the same global minimum value.

---

## 📉 6. Convex and Non-Convex Functions

### Convex Function

A function is convex if the line segment joining any two points on its graph lies on or above the graph.

For a twice-differentiable function of one variable, \(f''(x)\geq 0\) throughout an interval is a sufficient condition for convexity on that interval.

Example:

\[
f(x)=x^2
\]

This is a convex function. It has one global minimum at \(x=0\).

### Non-Convex Function

A non-convex function does not satisfy the convexity condition over its domain. It may have multiple local minima and maxima.

Example:

\[
f(x)=x^4-5x^2+x
\]

Non-convex problems can be more difficult because an algorithm may find a local optimum instead of the global optimum.

### Comparison

| Convex function | Non-convex function |
|---|---|
| Has a bowl-like shape in common examples | May have multiple hills and valleys |
| Every local minimum is also global | A local minimum may not be global |
| Often easier to optimize | Can be more challenging |

---

## 🧭 7. What Is an Optimization Algorithm?

An **optimization algorithm** is a step-by-step procedure used to search for a good solution.

A general optimization process:

1. Define the problem.
2. Identify decision variables.
3. Define the objective function.
4. Set constraints.
5. Choose an initial candidate solution or population.
6. Evaluate the objective value.
7. Update or generate better candidate solutions.
8. Check the stopping condition.
9. Report the best solution found.

### Simple Flow

```text
Start
  |
Define objective function and constraints
  |
Generate initial candidate solution(s)
  |
Evaluate candidate solution(s)
  |
Improve or update solution(s)
  |
Stopping condition reached?
  |                 |
 No                 Yes
  |                  |
Repeat           Report best solution
                     |
                    End
```

---

## ⚖️ 8. Exploration vs Exploitation

Optimization algorithms need to balance two important ideas.

### Exploration 🔍

Exploration means searching new or less-visited areas of the search space.

Why is it useful?

- It helps discover new candidate solutions.
- It reduces the risk of focusing too early on one region.
- It may help locate a better global solution.

### Exploitation 🎯

Exploitation means searching more carefully around promising solutions already discovered.

Why is it useful?

- It improves good candidate solutions.
- It focuses computation on promising regions.
- It can refine the current best answer.

### Comparison

| Exploration | Exploitation |
|---|---|
| Searches new regions | Refines promising regions |
| Encourages diversity | Focuses on good candidates |
| Helps avoid premature convergence | Helps improve solution quality |

💡 A good optimization method balances exploration and exploitation. Too little exploration may cause premature convergence; too little exploitation may make improvement slow.

---

## 🧮 9. Worked Example — Find the Minimum

**Question:** Find the minimum value of:

\[
f(x)=(x-3)^2
\]

Subject to:

\[
0\leq x\leq 6
\]

### Step 1 — Understand the objective

We want to minimize:

\[
f(x)=(x-3)^2
\]

### Step 2 — Check candidate values

| x | Calculation | f(x) |
|---:|---|---:|
| 0 | (0 − 3)² | 9 |
| 1 | (1 − 3)² | 4 |
| 2 | (2 − 3)² | 1 |
| 3 | (3 − 3)² | 0 |
| 4 | (4 − 3)² | 1 |
| 5 | (5 − 3)² | 4 |
| 6 | (6 − 3)² | 9 |

### Step 3 — Compare the values

The smallest value is 0.

### ✅ Final Answer

\[
\boxed{x=3,\quad f(x)=0}
\]

The global minimum in the given search space occurs at \(x=3\).

---

## 🐍 10. Python Practical — Search for the Minimum

We will search integer values from 0 to 6 for the minimum of:

\[
f(x)=(x-3)^2
\]

### Python Code

```python
best_x = 0
best_value = (best_x - 3) ** 2

for x in range(7):
    value = (x - 3) ** 2

    if value < best_value:
        best_value = value
        best_x = x

print("Best x:", best_x)
print("Minimum value:", best_value)
```

### Expected Output

```text
Best x: 3
Minimum value: 0
```

### Line-by-Line Explanation

1. `best_x = 0` — stores the best candidate found so far.
2. `best_value = ...` — calculates its objective value.
3. `for x in range(7)` — checks integer candidates from 0 through 6.
4. `value = ...` — evaluates the objective function.
5. `if value < best_value` — checks whether the new candidate is better for minimization.
6. The two assignment statements update the best candidate and its value.
7. `print()` displays the final result.

⚠️ This is an exhaustive search over a small set of integer values. It is a basic numerical search example, not an evolutionary algorithm.

---

## 🧪 11. Python Practical — Compare Candidate Solutions

Let's display every candidate and its objective value.

```python
for x in range(7):
    value = (x - 3) ** 2
    print("Candidate:", x, "| Objective value:", value)
```

Expected output:

```text
Candidate: 0 | Objective value: 9
Candidate: 1 | Objective value: 4
Candidate: 2 | Objective value: 1
Candidate: 3 | Objective value: 0
Candidate: 4 | Objective value: 1
Candidate: 5 | Objective value: 4
Candidate: 6 | Objective value: 9
```

Observation: The objective value is lowest at x = 3.

---

## 🧬 12. Connection to Evolutionary Algorithms

Evolutionary algorithms are a family of population-based optimization methods inspired by natural evolution.

Unlike the simple search example above, an evolutionary algorithm generally works with a **population** of candidate solutions.

A typical Genetic Algorithm (GA) follows these steps:

1. **Initialization:** Generate an initial population.
2. **Fitness evaluation:** Evaluate each candidate.
3. **Selection:** Select candidates to act as parents.
4. **Crossover:** Combine parent information to create offspring.
5. **Mutation:** Randomly modify some offspring.
6. **Replacement:** Form the next population.
7. **Termination:** Stop when a stopping condition is reached.

### Important Terms

| Term | Meaning |
|---|---|
| Population | Group of candidate solutions |
| Individual | One candidate solution |
| Fitness function | Measures candidate quality |
| Generation | One iteration of population evolution |
| Selection | Chooses candidates for reproduction |
| Crossover | Combines parent information |
| Mutation | Introduces random changes |

We will study these operations in more detail in upcoming lessons.

---

## 📚 13. Day 3 Revision Notes

1. Numerical optimization uses numerical calculations and algorithms to find good solutions.
2. The search space contains all allowed candidate values.
3. A candidate solution is one possible answer.
4. The objective function measures the value we want to optimize.
5. Constraints define which solutions are allowed.
6. Minimization means finding the lowest objective value.
7. Maximization means finding the highest objective value.
8. A local optimum is best within a nearby region.
9. A global optimum is best over the entire search space.
10. Convex problems have useful mathematical properties for optimization.
11. Non-convex problems may contain multiple local optima.
12. Exploration searches new regions.
13. Exploitation improves promising solutions.
14. Evolutionary algorithms usually work with a population of candidates.
15. An algorithm stops when its termination condition is met.

---

## 📝 14. Practice Questions

Try answering these questions without looking at the revision notes.

1. What is numerical optimization?
2. What is a search space?
3. What is a candidate solution?
4. Explain the difference between minimization and maximization.
5. What is the difference between a local minimum and a global minimum?
6. What is a convex function?
7. Why can non-convex optimization be challenging?
8. Explain exploration and exploitation.
9. What is an objective function?
10. Why do evolutionary algorithms use a population of candidate solutions?
11. Find the minimum of \(f(x)=(x-5)^2\) for \(0\leq x\leq 10\).
12. Write a Python program to find the minimum of \(f(x)=(x-4)^2\) for integer x values from 0 to 8.

---

## 🧩 15. Short Quiz — Day 3

**Q1. Numerical optimization is used to:**

- A. Delete variables
- B. Find good or optimal solutions using numerical methods
- C. Create databases
- D. Format documents

**Q2. The set of all allowed candidate values is called:**

- A. Fitness value
- B. Search space
- C. Generation
- D. Mutation

**Q3. A global minimum is:**

- A. The lowest value in a nearby region only
- B. The lowest value over the entire allowed search space
- C. Always equal to zero
- D. The highest function value

**Q4. Exploration means:**

- A. Searching new regions of the search space
- B. Repeating only the same candidate
- C. Stopping the algorithm
- D. Removing constraints

**Q5. Exploitation means:**

- A. Ignoring good candidates
- B. Refining promising regions or solutions
- C. Searching only randomly
- D. Removing the objective function

**Q6. A non-convex function may have:**

- A. Multiple local optima
- B. No variables
- C. Only constant values
- D. No objective value

**Q7. A Genetic Algorithm generally works with:**

- A. A single fixed answer only
- B. A population of candidate solutions
- C. Only derivatives
- D. A database table

<details>
<summary>✅ Click to reveal the answer key</summary>

| Question | Correct answer |
|---|---|
| Q1 | B — Numerical methods find good or optimal solutions |
| Q2 | B — Search space |
| Q3 | B — Lowest value over the entire allowed search space |
| Q4 | A — Searching new regions |
| Q5 | B — Refining promising solutions |
| Q6 | A — Multiple local optima |
| Q7 | B — Population of candidate solutions |

</details>

---

## 🏠 16. Day 3 Homework

Complete these questions independently.

1. Explain numerical optimization in your own words.
2. Give two real-life examples of minimization and two of maximization.
3. Explain local optimum and global optimum with an example.
4. What is the difference between convex and non-convex functions?
5. Explain exploration and exploitation using a real-life example.
6. Find the minimum of \(f(x)=(x-4)^2\) over \(0\leq x\leq 8\).
7. Write Python code to evaluate \(f(x)=(x-4)^2\) for integer x values from 0 to 8.
8. Modify the Python program to print the best x and minimum function value.
9. Explain why an exhaustive search can become expensive for a large search space.
10. Describe the basic steps of a Genetic Algorithm.

---

## 📌 17. Important Formula Sheet

| Topic | Formula or condition |
|---|---|
| Minimization | \(\min f(x)\) |
| Maximization | \(\max f(x)\) |
| Example objective | \(f(x)=(x-a)^2\) |
| Search constraint | \(L\leq x\leq U\) |
| Stationary point candidate | \(f'(x)=0\) |
| Local minimum test | \(f''(x)>0\), at a stationary point |
| Local maximum test | \(f''(x)<0\), at a stationary point |

---

## 📅 18. 15-Day Course Tracker

- [x] **Day 01** — Introduction to Optimization
- [x] **Day 02** — Mathematical Foundations of Optimization
- [x] **Day 03** — Numerical Optimization Basics
- [ ] **Day 04** — Gradient Descent and Optimization Algorithms
- [ ] **Day 05–15** — Upcoming lessons

### ✅ Day 3 Study Checklist

- [ ] Read all concepts.
- [ ] Understand local and global optima.
- [ ] Review convex and non-convex functions.
- [ ] Run both Python programs.
- [ ] Complete all practice questions.
- [ ] Attempt the quiz without checking the answer key.
- [ ] Complete the homework.

---

## 🎓 End of Day 3

**Next Lesson: Day 04 — Gradient Descent and Optimization Algorithms**

💡 **Study Tip:** Do not just memorize definitions. Practise evaluating objective functions for different candidate values. Understanding how an algorithm searches for a better solution is the foundation for learning Genetic Algorithms, Particle Swarm Optimization, and Differential Evolution.

---

## 🐙 Suggested GitHub Repository Description

> 📘 Day 3 of my 15-Day Evolutionary Algorithms and Numerical Optimization learning journey. Learning numerical optimization, search spaces, candidate solutions, local and global optima, convex and non-convex functions, exploration vs exploitation, and Python-based optimization examples.

**Suggested filename:** `Day_03_Numerical_Optimization_Basics.md`
