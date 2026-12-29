# 🧬 Day 6: Genetic Algorithms – Chromosome Representation, Population Initialization & Fitness Evaluation

> **15-Day Beginner-to-Advanced Course: Evolutionary Algorithms & Numerical Optimization**  
> **Day 6 of 15 | Beginner-friendly study notes**

## 🎯 Learning Objectives
By the end of this lesson, you should be able to:
- Explain chromosome representation.
- Identify binary, integer, real-valued, and permutation encodings.
- Create an initial population in Python.
- Design and calculate a fitness function.
- Compare candidates and find the best individual.

## 1. 🔁 Quick Revision: Day 5
| Term | Meaning |
|---|---|
| Individual | One candidate solution |
| Population | Group of candidate solutions |
| Chromosome | Encoded representation of a candidate |
| Gene | One part of a chromosome |
| Fitness function | Measures candidate quality |
| Selection | Chooses parents |
| Crossover | Combines information from parents |
| Mutation | Introduces random changes |
| Generation | One cycle of the algorithm |

A genetic algorithm needs a way to represent solutions and a way to measure their quality.

## 2. 🧩 What Is Chromosome Representation?
A computer needs a structured way to store each candidate solution. This structure is called a **chromosome representation**. A chromosome contains one or more genes.

Example:

```text
Chromosome: 1 0 1 1 0
Genes:      1 0 1 1 0
```

The correct representation depends on the problem. A route-planning problem and a feature-selection problem may need different representations.

## 3. 🔢 Types of Chromosome Representation

### A. Binary representation
Each gene is 0 or 1.

```text
1 0 1 1 0
```
Example meaning: `1` = select an item; `0` = do not select it. Useful for yes/no decisions and feature selection.

### B. Integer representation
Genes contain whole numbers.

```text
2 5 1 4 3
```
Useful for scheduling, resource allocation, and discrete decisions.

### C. Real-valued representation
Genes contain decimal or real numbers.

```text
0.25 1.80 3.45 0.60
```
Useful for numerical parameter optimization and engineering design.

### D. Permutation representation
Genes describe an ordering, with each item appearing once.

```text
3 1 4 2 5
```
Useful for route planning, travelling salesperson problems, and sequencing.

| Representation | Example | Common use |
|---|---|---|
| Binary | `1 0 1 0` | Selection decisions |
| Integer | `2 1 3 2` | Scheduling |
| Real-valued | `0.2 1.5 3.7` | Parameter tuning |
| Permutation | `3 1 4 2` | Routing and sequencing |

**Important:** Operators must suit the representation. Bit-flip mutation works for binary chromosomes, but not for every permutation problem.

## 4. 🏗️ What Is Population Initialization?
**Population initialization** means creating the first group of candidate solutions. This group is called the initial population.

Example: four binary chromosomes, each with five genes.

```text
Individual 1: 1 0 1 0 1
Individual 2: 0 1 1 0 0
Individual 3: 1 1 0 1 0
Individual 4: 0 0 1 1 1
```

Common approaches:
1. **Random initialization:** Generate candidates randomly.
2. **Heuristic initialization:** Use problem knowledge or rules to create promising candidates.
3. **Hybrid initialization:** Combine random and heuristic candidates.

### Why does population size matter?
- A very small population may lack variety.
- A very large population may take more time to evaluate.
- A suitable size depends on the problem and available computing resources.

There is no single best population size for every problem.

## 5. 🐍 Python: Create a Random Binary Population

```python
import random

population_size = 4
chromosome_length = 5
population = []

for i in range(population_size):
    chromosome = []

    for j in range(chromosome_length):
        gene = random.randint(0, 1)
        chromosome.append(gene)

    population.append(chromosome)

print("Initial Population:")
for chromosome in population:
    print(chromosome)
```

### Understand the code
- `import random` loads Python's random module.
- `population_size = 4` means create four individuals.
- `chromosome_length = 5` means each individual has five genes.
- `random.randint(0, 1)` generates either 0 or 1.
- `chromosome.append(gene)` adds a gene.
- `population.append(chromosome)` adds the completed chromosome.

**Note:** Output changes each run because the genes are random.

Example output:

```text
Initial Population:
[1, 0, 1, 1, 0]
[0, 1, 0, 0, 1]
[1, 1, 0, 1, 0]
[0, 0, 1, 1, 1]
```

## 6. ⭐ What Is Fitness Evaluation?
**Fitness evaluation** measures how good each candidate solution is. A fitness function receives one candidate and returns a score.

### Example: Maximize the number of 1s
Suppose the goal is to create a binary chromosome with as many 1s as possible.

\[
Fitness(chromosome)=\sum_{i=1}^{n} gene_i
\]

Example chromosome:

```text
1 0 1 1 0
```

Calculation:

\[
Fitness=1+0+1+1+0=3
\]

The fitness score is **3**.

| Chromosome | Calculation | Fitness |
|---|---|---:|
| 1 0 1 1 0 | 1+0+1+1+0 | 3 |
| 0 1 0 0 1 | 0+1+0+0+1 | 2 |
| 1 1 1 1 0 | 1+1+1+1+0 | 4 |
| 0 0 0 0 1 | 0+0+0+0+1 | 1 |

For this maximization problem, `1 1 1 1 0` is the best of these candidates. The highest possible fitness for a five-gene chromosome is 5.

## 7. 🐍 Python: Evaluate Every Chromosome

```python
population = [
    [1, 0, 1, 1, 0],
    [0, 1, 0, 0, 1],
    [1, 1, 1, 1, 0],
    [0, 0, 0, 0, 1]
]

def fitness(chromosome):
    total = 0

    for gene in chromosome:
        total = total + gene

    return total

for i in range(len(population)):
    score = fitness(population[i])

    print(
        "Individual:", i + 1,
        "Chromosome:", population[i],
        "Fitness:", score
    )
```

Expected output:

```text
Individual: 1 Chromosome: [1, 0, 1, 1, 0] Fitness: 3
Individual: 2 Chromosome: [0, 1, 0, 0, 1] Fitness: 2
Individual: 3 Chromosome: [1, 1, 1, 1, 0] Fitness: 4
Individual: 4 Chromosome: [0, 0, 0, 0, 1] Fitness: 1
```

## 8. 🏆 Find the Best Individual

```python
population = [
    [1, 0, 1, 1, 0],
    [0, 1, 0, 0, 1],
    [1, 1, 1, 1, 0],
    [0, 0, 0, 0, 1]
]

def fitness(chromosome):
    total = 0
    for gene in chromosome:
        total = total + gene
    return total

best_chromosome = population[0]
best_fitness = fitness(best_chromosome)

for chromosome in population:
    current_fitness = fitness(chromosome)

    if current_fitness > best_fitness:
        best_fitness = current_fitness
        best_chromosome = chromosome

print("Best chromosome:", best_chromosome)
print("Best fitness:", best_fitness)
```

Expected output:

```text
Best chromosome: [1, 1, 1, 1, 0]
Best fitness: 4
```

We use `>` because this is a maximization problem. For minimization, the comparison direction normally changes.

## 9. 🎯 Objective Function vs Fitness Function
These terms are related but not always identical.

| Objective function | Fitness function |
|---|---|
| Describes the original problem goal | Score used by the algorithm |
| Can be minimized or maximized | Often designed so better candidates get better scores |
| Example: minimize cost | Convert lower cost into higher fitness |

For example, suppose:

\[
f(x)=x^2
\]

We want to minimize it. If \(f(x)\geq0\), one possible fitness transformation is:

\[
Fitness(x)=\frac{1}{1+f(x)}
\]

| x | Objective \(f(x)=x^2\) | Fitness |
|---:|---:|---:|
| 1 | 1 | 0.5 |
| 2 | 4 | 0.2 |
| 3 | 9 | 0.1 |

A smaller objective value produces a larger fitness score. This is one possible transformation, not a universal formula. Fitness design must suit the problem, including its constraints.

## 10. ⚠️ Common Mistakes
1. **Wrong representation:** The chromosome cannot represent valid solutions.
2. **Wrong fitness function:** It rewards candidates that do not meet the actual goal.
3. **Invalid chromosomes:** Some candidates break the problem's rules.
4. **Population too small:** The search may lack variety.
5. **Ignoring constraints:** Invalid solutions may receive high fitness.
6. **Wrong comparison direction:** Confusing minimization and maximization.

## 11. 📝 Revision Notes
- A chromosome is an encoded candidate solution.
- A gene is one part of a chromosome.
- Binary chromosomes use 0 and 1.
- Integer chromosomes use whole numbers.
- Real-valued chromosomes use numerical values.
- Permutation chromosomes represent an ordering.
- Population initialization creates the first group.
- Fitness evaluation measures candidate quality.
- Maximization generally prefers larger fitness scores.
- Minimization prefers smaller objective values.
- Representation and fitness must match the problem.

### 📌 Formula Sheet

Binary count fitness:

\[
Fitness(chromosome)=\sum_{i=1}^{n} gene_i
\]

Example minimization-to-fitness transformation for \(f(x)\geq0\):

\[
Fitness(x)=\frac{1}{1+f(x)}
\]

- Population size = number of individuals.
- Chromosome length = number of genes in one chromosome.

## 12. 💪 Practice Problems

### Concept questions
**Q1.** What is chromosome representation?

**Q2.** What is population initialization?

**Q3.** Name four types of chromosome representation.

**Q4.** What is the purpose of a fitness function?

**Q5.** Why should the fitness function match the actual problem goal?

### Calculation questions
**Q6.** Calculate the number of 1s:

```text
1 1 0 1 0 1
```

**Q7.** Which chromosome has the highest fitness if fitness is the number of 1s?

```text
A: 1 0 1 0 0
B: 1 1 1 0 0
C: 0 0 1 0 1
```

**Q8.** A population contains 8 individuals. Each chromosome has 6 genes. How many genes are there across the whole population?

**Q9.** For \(f(x)=x^2\), use \(Fitness(x)=1/(1+f(x))\). Calculate fitness for \(x=2\).

**Q10.** Give one advantage and one disadvantage of a very large population.

## 13. ✅ Short Quiz (MCQs)

**1. A chromosome represents:**
- A. A candidate solution
- B. A Python loop
- C. A graph
- D. A database

**2. A gene is:**
- A. The entire population
- B. One part of a chromosome
- C. The stopping condition
- D. A fitness table

**3. Which representation uses 0 and 1?**
- A. Real-valued
- B. Permutation
- C. Binary
- D. Integer only

**4. Creating the first population is called:**
- A. Mutation
- B. Population initialization
- C. Crossover
- D. Convergence

**5. Fitness evaluation is used to:**
- A. Measure candidate quality
- B. Increase file size
- C. Print only the chromosome
- D. Sort variables alphabetically

**6. If fitness is the number of 1s, what is the fitness of `[1, 0, 1, 1]`?**
- A. 1
- B. 2
- C. 3
- D. 4

**7. Permutation representation is especially suitable for:**
- A. Ordering and route problems
- B. Counting binary 1s only
- C. Storing paragraphs
- D. Screen resolution

**8. In a maximization problem, a higher fitness score is generally:**
- A. Worse
- B. Better
- C. Always invalid
- D. Ignored

### MCQ Answer Key

| Question | Correct answer |
|---:|---|
| 1 | A |
| 2 | B |
| 3 | C |
| 4 | B |
| 5 | A |
| 6 | C |
| 7 | A |
| 8 | B |

## 14. 🏠 Homework
1. Create a random binary population with 5 individuals, each containing 6 genes.
2. Write a Python `fitness()` function that counts the 1s.
3. Print each chromosome and its fitness.
4. Find and print the best chromosome.
5. Add a chromosome with six 1s. What happens to the best fitness?
6. Write one example each of binary, integer, real-valued, and permutation representations.
7. Explain the difference between an objective function and a fitness function.

## 📚 Key Terms
| Term | Simple meaning |
|---|---|
| Chromosome representation | How a candidate is stored |
| Binary representation | Genes are 0 or 1 |
| Integer representation | Genes are whole numbers |
| Real-valued representation | Genes are numerical values |
| Permutation representation | Genes describe an ordering |
| Population initialization | Creating the first candidate group |
| Fitness evaluation | Measuring candidate quality |
| Objective function | Original problem measure |
| Fitness function | Score used to compare candidates |
| Population size | Number of individuals |
| Chromosome length | Number of genes in one chromosome |

## 📈 15-Day Course Progress
| Day | Topic | Status |
|---:|---|---|
| 1 | Introduction to Optimization | ✅ Completed |
| 2 | Mathematical Foundations of Optimization | ✅ Completed |
| 3 | Numerical Optimization Basics | ✅ Completed |
| 4 | Gradient Descent and Optimization Algorithms | ✅ Completed |
| 5 | Evolutionary Algorithms: Introduction and Biological Inspiration | ✅ Completed |
| 6 | Chromosome Representation, Population Initialization, and Fitness Evaluation | 📘 Current lesson |
| 7–15 | Upcoming lessons | ⏳ To study |

**Progress: 6/15 days = 40%**

## 🚀 Next Lesson: Day 7
**Genetic Algorithm Operators: Selection, Crossover, and Mutation in Python**

You will learn:
- Tournament and roulette-wheel selection.
- One-point and two-point crossover.
- Bit-flip mutation.
- How to apply operators in Python.
- How to create offspring from a population.

⭐ **Study tip:** Practice creating chromosomes by hand, calculating fitness, and writing the Python program yourself. These are the building blocks of a complete genetic algorithm.
