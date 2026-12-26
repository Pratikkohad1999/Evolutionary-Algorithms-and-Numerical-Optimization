# 🚀 Day 4: Gradient Descent and Optimization Algorithms

> **15-Day Beginner-to-Advanced Course: Evolutionary Algorithms & Numerical Optimization**  
> **Level:** Beginner-friendly | **Day:** 4 of 15

## 🎯 Learning Objectives
By the end of this lesson, you should be able to:
- Explain optimization algorithms and gradient descent.
- Calculate a derivative and perform a gradient descent update.
- Understand the learning rate.
- Implement gradient descent using basic Python.
- Compare gradient-based and evolutionary algorithms.

## 1. 🔁 Quick Revision
| Term | Meaning |
|---|---|
| Optimization | Finding the best solution |
| Objective function | Measures the quality of a solution |
| Minimization | Finding the smallest function value |
| Search space | All possible candidate solutions |
| Global minimum | Lowest value in the entire search space |
| Local minimum | Lower than nearby values, but not necessarily globally lowest |

Example: \(f(x)=(x-3)^2\) has a minimum at \(x=3\), where \(f(x)=0\).

## 2. 🧠 What Is an Optimization Algorithm?
An optimization algorithm is a step-by-step method for finding a good or best solution.

General process:
1. Choose an initial candidate solution.
2. Evaluate it using the objective function.
3. Decide how to change the candidate.
4. Create an updated candidate.
5. Repeat until a stopping condition is met.

**Key terms:** A candidate solution is a possible answer. An iteration is one repeated step. Convergence means the solution is becoming stable or meeting a stopping condition.

## 3. 📉 What Is Gradient Descent?
Gradient descent is an optimization algorithm commonly used to minimize a function. It uses the derivative (slope) to decide how to update the solution.

For one variable:

\[
x_{\text{new}}=x_{\text{old}}-\alpha f'(x_{\text{old}})
\]

Where:
- \(x_{\text{old}}\): current value
- \(x_{\text{new}}\): updated value
- \(\alpha\): learning rate (step size)
- \(f'(x)\): derivative of the objective function

**Why subtract the derivative?** The derivative gives the direction of increase. To reduce the function, gradient descent moves in the opposite direction, using a suitable step size.

## 4. ✏️ Worked Example: One Variable
Minimize:

\[
f(x)=(x-3)^2
\]

Given \(x_0=0\), learning rate \(\alpha=0.1\), and 5 updates.

**Step 1: Differentiate**

\[
f'(x)=2(x-3)
\]

**Step 2: Update rule**

\[
x_{\text{new}}=x_{\text{old}}-0.1[2(x_{\text{old}}-3)]
\]

**Step 3: First update**

At \(x_0=0\):

\[
f'(0)=2(0-3)=-6
\]

\[
x_1=0-0.1(-6)=0.6
\]

\[
f(0.6)=(0.6-3)^2=5.76
\]

**Step 4: Continue**

| Iteration | Current x | Derivative | New x | New function value |
|---:|---:|---:|---:|---:|
| 0 | 0.00000 | -6.00000 | 0.60000 | 5.76000 |
| 1 | 0.60000 | -4.80000 | 1.08000 | 3.68640 |
| 2 | 1.08000 | -3.84000 | 1.46400 | 2.35930 |
| 3 | 1.46400 | -3.07200 | 1.77120 | 1.50995 |
| 4 | 1.77120 | -2.45760 | 2.01792 | 0.96478 |

The value of x moves closer to 3, while the function value decreases. More updates bring the estimate closer to the exact minimum \(x=3\).

## 5. 🐍 Python: Gradient Descent
This program uses basic Python; no external libraries are required.

```python
def objective(x):
    return (x - 3) ** 2

def derivative(x):
    return 2 * (x - 3)

x = 0.0
learning_rate = 0.1
iterations = 20

for i in range(iterations):
    gradient = derivative(x)
    x = x - learning_rate * gradient

    print(
        "Iteration:", i + 1,
        "x:", round(x, 5),
        "f(x):", round(objective(x), 5)
    )

print("Approximate minimum x:", round(x, 5))
print("Minimum function value:", round(objective(x), 5))
```

**Understand the code:**
- `objective(x)` calculates the function value.
- `derivative(x)` calculates the slope.
- `gradient` stores the derivative at the current point.
- `x = x - learning_rate * gradient` performs one update.
- The loop repeats the update.

## 6. 🎚️ Learning Rate
The learning rate controls the size of each update.

| Learning rate | Typical behavior |
|---|---|
| Too small | Progress can be very slow |
| Suitable | Often gives steady progress |
| Too large | May jump over the minimum or diverge |

For this example, try `0.01`, `0.1`, `0.5`, and `1.1`. Observe how x and f(x) change. The best learning rate depends on the function; there is no universal value.

## 7. 🧮 Gradient Descent with Two Variables
Consider:

\[
f(x,y)=x^2+y^2
\]

Partial derivatives:

\[
\frac{\partial f}{\partial x}=2x
\qquad
\frac{\partial f}{\partial y}=2y
\]

The gradient is:

\[
\nabla f(x,y)=(2x,2y)
\]

Update rules:

\[
x_{\text{new}}=x-\alpha(2x)
\]

\[
y_{\text{new}}=y-\alpha(2y)
\]

**Worked example:** Given \(x=2\), \(y=4\), and \(\alpha=0.1\):

\[
\frac{\partial f}{\partial x}=4,\qquad
\frac{\partial f}{\partial y}=8
\]

\[
x_{\text{new}}=2-0.1(4)=1.6
\]

\[
y_{\text{new}}=4-0.1(8)=3.2
\]

Old function value:

\[
f(2,4)=2^2+4^2=20
\]

New function value:

\[
f(1.6,3.2)=1.6^2+3.2^2=12.8
\]

The value decreased from 20 to 12.8.

## 8. 🧬 Gradient Descent vs Evolutionary Algorithms

| Feature | Gradient Descent | Evolutionary Algorithms |
|---|---|---|
| Main idea | Follow the negative gradient | Improve a population of candidates |
| Derivatives | Usually required | Usually not required |
| Candidates | Often one current solution | A population of solutions |
| Search | Uses local slope information | Uses fitness evaluation and evolutionary operators |
| Useful when | Derivatives are available and informative | Derivatives are unavailable or the search is complex |
| Limitation | May get stuck at a local minimum | Can require many function evaluations |

**Basic evolutionary algorithm cycle:**
1. **Initialization:** Create an initial population.
2. **Fitness evaluation:** Measure each candidate's quality.
3. **Selection:** Choose candidates as parents.
4. **Crossover:** Combine information from parents.
5. **Mutation:** Make random changes.
6. **Replacement:** Form the next generation.
7. **Repeat:** Continue until a stopping condition is met.

**Main difference:** Gradient descent uses derivatives to update a solution. Evolutionary algorithms use a population, fitness evaluation, selection, crossover, and mutation.

## 9. ⚠️ Limitations of Gradient Descent
1. It may reach a local minimum instead of a global minimum.
2. A poor learning rate can cause slow or unstable progress.
3. It requires derivatives or a way to estimate them.
4. It can struggle with non-smooth or discontinuous functions.
5. The starting point can affect the result.

## 10. 📝 Revision Notes
- Gradient descent is used to minimize an objective function.
- A derivative gives the local slope.
- The gradient contains partial derivatives for multiple variables.
- Gradient descent moves opposite to the gradient.
- The learning rate controls the update size.
- Evolutionary algorithms use a population and operators such as selection, crossover, and mutation.

### Formula Sheet

One-variable update:

\[
x_{\text{new}}=x_{\text{old}}-\alpha f'(x_{\text{old}})
\]

Two-variable updates:

\[
x_{\text{new}}=x-\alpha\frac{\partial f}{\partial x}
\qquad
y_{\text{new}}=y-\alpha\frac{\partial f}{\partial y}
\]

Gradient:

\[
\nabla f(x,y)=
\left(
\frac{\partial f}{\partial x},
\frac{\partial f}{\partial y}
\right)
\]

## 11. 💪 Practice Problems

Try these before checking your work.

### Mathematics
**Q1.** Differentiate \(f(x)=x^2+5x+4\).

**Q2.** Find \(f'(x)\) for \(f(x)=(x-2)^2\).

**Q3.** Perform one gradient descent update for \(f(x)=x^2\), with \(x_0=4\) and \(\alpha=0.1\). Find \(x_1\).

**Q4.** Find both partial derivatives of \(f(x,y)=x^2+y^2\).

**Q5.** For \(f(x,y)=x^2+y^2\), start at \((3,2)\) with \(\alpha=0.1\). Calculate the next x and y.

### Concepts
**Q6.** What does the learning rate control?

**Q7.** Why does gradient descent subtract the derivative?

**Q8.** Name two evolutionary algorithm operators.

**Q9.** Does gradient descent always find the global minimum? Explain.

**Q10.** State one major difference between gradient descent and an evolutionary algorithm.

## 12. ✅ Short Quiz (MCQs)

**1. Gradient descent is mainly used to:**
- A. Sort a list
- B. Minimize an objective function
- C. Create a database
- D. Draw a graph

**2. The derivative tells us about:**
- A. The slope of a function
- B. The color of a graph
- C. The number of variables only
- D. The data type

**3. Alpha (\(\alpha\)) represents:**
- A. Population size
- B. Learning rate
- C. Fitness value
- D. Mutation rate

**4. Gradient descent generally moves in the direction of:**
- A. The positive gradient
- B. The negative gradient
- C. A random direction only
- D. The x-axis only

**5. Which method commonly uses selection, crossover, and mutation?**
- A. Gradient descent
- B. Evolutionary algorithm
- C. Linear search
- D. Binary search

**6. For \(f(x)=x^2\), the derivative is:**
- A. \(x\)
- B. \(2x\)
- C. \(x^3\)
- D. \(2\)

**7. If the learning rate is extremely small, gradient descent may:**
- A. Move very slowly
- B. Always diverge
- C. Stop calculating derivatives
- D. Become an evolutionary algorithm

**8. For a function of two variables, we use:**
- A. String methods
- B. Partial derivatives
- C. Sorting
- D. File handling

### MCQ Answer Key

| Question | Answer |
|---:|---|
| 1 | B |
| 2 | A |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | A |
| 8 | B |

## 13. 🏠 Homework
1. Implement gradient descent for \(f(x)=(x-5)^2\), starting at x = 0, with learning rate `0.1` and 25 iterations.
2. Print the iteration number, current x, and function value at every iteration.
3. Repeat with learning rates `0.01` and `0.5`. Compare the results.
4. Calculate the partial derivatives of \(f(x,y)=3x^2+4y^2\).
5. Explain why evolutionary algorithms can be useful when derivatives are unavailable.

## 📚 Key Terms

| Term | Simple meaning |
|---|---|
| Optimization algorithm | Method for finding a good solution |
| Gradient | Collection of partial derivatives |
| Derivative | Rate of change or slope |
| Learning rate | Size of an update step |
| Iteration | One repeated update |
| Convergence | Progress toward a stable solution |
| Population | Group of candidate solutions |
| Fitness | Measure of candidate quality |
| Mutation | Random change to a candidate |
| Crossover | Combining information from parent candidates |

## 📈 15-Day Course Progress

| Day | Topic | Status |
|---:|---|---|
| 1 | Introduction to Optimization | ✅ Completed |
| 2 | Mathematical Foundations of Optimization | ✅ Completed |
| 3 | Numerical Optimization Basics | ✅ Completed |
| 4 | Gradient Descent and Optimization Algorithms | 📘 Current lesson |
| 5–15 | Upcoming lessons | ⏳ To study |

**Progress: 4/15 days = 26.7%**

## 🚀 Next Lesson: Day 5
**Evolutionary Algorithms: Introduction and Biological Inspiration**

You will learn:
- What evolutionary algorithms are.
- How natural selection inspires optimization.
- Population, chromosome, gene, and fitness.
- The basic genetic algorithm workflow.
- A small Python example of a population.

⭐ **Study tip:** Solve the mathematics by hand, run the Python code, and explain the output in your own words. This builds a strong foundation for advanced evolutionary algorithms.
