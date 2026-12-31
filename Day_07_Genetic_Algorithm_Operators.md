# 🧬 Day 7: Genetic Algorithm Operators — Selection, Crossover & Mutation

> **Course:** 15-Day Evolutionary Algorithms and Numerical Optimization  
> **Day:** 7 of 15  
> **Progress:** 7/15 days completed (46.7%)  
> **Previous lesson:** Chromosome Representation, Population Initialization and Fitness Evaluation

---

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:

1. Explain the three main genetic algorithm (GA) operators.
2. Understand tournament selection and roulette-wheel selection.
3. Perform one-point crossover step by step.
4. Understand bit-flip mutation.
5. Write beginner-friendly Python code for these operators.
6. Explain why selection, crossover and mutation are used together.

---

## 1. Quick Recap: What Is a Genetic Algorithm?

A Genetic Algorithm is an optimization method inspired by natural evolution. It works with a **population** of possible solutions.

Each solution is called a **chromosome**. A chromosome contains smaller parts called **genes**.

A basic Genetic Algorithm follows this cycle:

1. Create an initial population.
2. Evaluate the fitness of each chromosome.
3. Select parent chromosomes.
4. Apply crossover to create children (offspring).
5. Apply mutation to introduce small changes.
6. Evaluate the new population and repeat.

Today, we focus on steps 3, 4 and 5.

---

## 2. The Three Main Genetic Algorithm Operators

| Operator | Main purpose | Simple meaning |
|---|---|---|
| Selection | Choose parents | Prefer better solutions |
| Crossover | Create offspring | Combine parts of two parents |
| Mutation | Add variation | Randomly change a gene |

### 2.1 Selection

Selection chooses chromosomes from the current population to become parents.

A chromosome with a higher fitness value should generally have a better chance of being selected. Selection does not always mean choosing only the single best chromosome.

**Why do we need selection?**

- It gives good solutions more opportunities to reproduce.
- It helps the algorithm move toward better solutions.
- It still allows some variety in the population, depending on the selection method.

### Method A: Roulette-Wheel Selection 🎡

In roulette-wheel selection, the probability of choosing a chromosome is proportional to its fitness.

**Formula:**

\[
P_i = \frac{Fitness_i}{\sum_{j=1}^{n} Fitness_j}
\]

Here:
- \(P_i\) = probability of selecting chromosome \(i\)
- \(Fitness_i\) = fitness of chromosome \(i\)
- The denominator = total fitness of the population

**Worked example**

Suppose four chromosomes have these fitness values:

| Chromosome | Fitness |
|---|---:|
| A | 2 |
| B | 4 |
| C | 6 |
| D | 8 |
| **Total** | **20** |

Calculate each probability:

- A: \(2/20 = 0.10 = 10\%\)
- B: \(4/20 = 0.20 = 20\%\)
- C: \(6/20 = 0.30 = 30\%\)
- D: \(8/20 = 0.40 = 40\%\)

Chromosome D has the highest chance, but A, B and C can also be selected.

**Important:** Roulette-wheel selection requires fitness values that can be used as non-negative selection weights. For a minimization problem, first convert objective values into suitable fitness values.

### Method B: Tournament Selection 🏆

Tournament selection works by randomly choosing a small group of chromosomes and selecting the best one from that group.

**Example:**

Suppose the randomly chosen contestants are:

| Chromosome | Fitness |
|---|---:|
| A | 5 |
| B | 9 |
| C | 7 |

If higher fitness is better, chromosome B wins the tournament because its fitness is 9.

**Steps:**

1. Randomly choose a few chromosomes.
2. Compare their fitness values.
3. Select the chromosome with the highest fitness.
4. Repeat until enough parents are selected.

**Tournament size:** The number of chromosomes competing in one tournament. A larger tournament usually increases selection pressure because the best chromosome has a stronger advantage.

---

## 3. Crossover 🔀

Crossover combines information from two parent chromosomes to create new chromosomes called **offspring**.

For binary chromosomes, one-point crossover is a common beginner-friendly method.

### One-Point Crossover

A single crossover point is selected. The parts after that point are exchanged between the parents.

**Worked example**

Parent 1:

`110 | 010`

Parent 2:

`001 | 111`

Crossover point is after the third gene.

Exchange the parts after the vertical line:

- Child 1 = `110` + `111` = **110111**
- Child 2 = `001` + `010` = **001010**

<pre>
Parent 1:  1 1 0 | 0 1 0
Parent 2:  0 0 1 | 1 1 1
                  ↓ exchange
Child 1:   1 1 0 | 1 1 1
Child 2:   0 0 1 | 0 1 0
</pre>

The children contain parts from both parents.

### Two-Point Crossover

Two crossover points are selected. The section between the two points is exchanged.

Example:

- Parent 1: `11 | 001 | 0`
- Parent 2: `00 | 110 | 1`
- Child 1: `11 | 110 | 0`
- Child 2: `00 | 001 | 1`

The middle sections are exchanged.

**Why do we use crossover?**

- It combines useful parts of parent solutions.
- It creates new candidate solutions.
- It can help the algorithm explore promising combinations.

---

## 4. Mutation 🎲

Mutation makes a small random change to one or more genes.

For a binary chromosome, the common method is **bit-flip mutation**:

- 0 changes to 1.
- 1 changes to 0.

**Worked example**

Original chromosome:

`1 0 1 1 0 0`

Suppose the fourth bit is selected for mutation.

Mutated chromosome:

`1 0 1 0 0 0`

Only the fourth bit changed from 1 to 0.

### Mutation Rate

Mutation rate is the probability that a gene will be changed.

For example, a mutation rate of 0.05 means each gene has a 5% chance of mutation when the operator is applied.

- Very low mutation: the population may lose diversity.
- Very high mutation: useful combinations may be disrupted too often.
- A suitable rate helps maintain diversity.

**Remember:** Mutation is usually applied independently to each gene, according to the chosen mutation probability.

---

## 5. Python Practice: Implementing the Operators

The following examples use binary chromosomes represented as Python lists.

### 5.1 Tournament Selection

```python
import random

population = [
    [1, 0, 1, 0],
    [1, 1, 1, 0],
    [0, 0, 1, 1],
    [1, 1, 0, 1]
]

fitness_values = [2, 3, 2, 3]

def tournament_selection(population, fitness_values, tournament_size=2):
    selected_indices = random.sample(
        range(len(population)), tournament_size
    )

    best_index = selected_indices[0]

    for index in selected_indices:
        if fitness_values[index] > fitness_values[best_index]:
            best_index = index

    return population[best_index]

parent = tournament_selection(population, fitness_values)
print("Selected parent:", parent)
```

**Explanation:**

1. `random.sample()` chooses two different population indices.
2. `best_index` initially stores the first selected index.
3. The loop compares the fitness values of the contestants.
4. The chromosome with the highest fitness is returned.

The selected parent can vary because the contestants are chosen randomly.

### 5.2 One-Point Crossover

```python
import random

def one_point_crossover(parent1, parent2):
    point = random.randint(1, len(parent1) - 1)

    child1 = parent1[:point] + parent2[point:]
    child2 = parent2[:point] + parent1[point:]

    return child1, child2

parent1 = [1, 1, 0, 0, 1, 0]
parent2 = [0, 0, 1, 1, 0, 1]

child1, child2 = one_point_crossover(parent1, parent2)

print("Parent 1:", parent1)
print("Parent 2:", parent2)
print("Child 1:", child1)
print("Child 2:", child2)
```

**Explanation:**

- `random.randint(1, len(parent1) - 1)` chooses a valid crossover point.
- `parent1[:point]` takes the first part of parent 1.
- `parent2[point:]` takes the remaining part of parent 2.
- The second child is created in the opposite way.

Both parents must have the same chromosome length for this example.

### 5.3 Bit-Flip Mutation

```python
import random

def bit_flip_mutation(chromosome, mutation_rate=0.05):
    mutated_chromosome = chromosome.copy()

    for i in range(len(mutated_chromosome)):
        if random.random() < mutation_rate:
            mutated_chromosome[i] = 1 - mutated_chromosome[i]

    return mutated_chromosome

chromosome = [1, 0, 1, 1, 0, 0]

result = bit_flip_mutation(chromosome, mutation_rate=0.5)

print("Original:", chromosome)
print("Mutated:", result)
```

**Explanation:**

- `.copy()` keeps the original chromosome unchanged.
- The loop checks every gene.
- `random.random()` generates a random number between 0 and 1.
- If the number is smaller than the mutation rate, the bit is flipped.
- `1 - 0 = 1` and `1 - 1 = 0`.

A mutation rate of `0.5` is used here only to make changes easier to observe during practice. It is not a recommended universal setting.

---

## 6. Putting the Three Operators Together

A simple example of selecting parents, crossing them and mutating the children:

```python
import random

parent1 = [1, 1, 0, 0, 1, 0]
parent2 = [0, 0, 1, 1, 0, 1]

def one_point_crossover(parent1, parent2):
    point = random.randint(1, len(parent1) - 1)

    child1 = parent1[:point] + parent2[point:]
    child2 = parent2[:point] + parent1[point:]

    return child1, child2

def bit_flip_mutation(chromosome, mutation_rate=0.1):
    result = chromosome.copy()

    for i in range(len(result)):
        if random.random() < mutation_rate:
            result[i] = 1 - result[i]

    return result

child1, child2 = one_point_crossover(parent1, parent2)

child1 = bit_flip_mutation(child1)
child2 = bit_flip_mutation(child2)

print("Parent 1:", parent1)
print("Parent 2:", parent2)
print("Offspring 1:", child1)
print("Offspring 2:", child2)
```

**What happens here?**

1. Two parents are provided.
2. Crossover combines their genes.
3. Mutation may flip some genes in each child.
4. The resulting offspring can be evaluated using the fitness function from Day 6.

The output can change on each run because crossover points and mutation decisions are random.

---

## 7. Crossover and Mutation Are Different

| Crossover | Mutation |
|---|---|
| Combines two parents | Changes genes randomly |
| Usually uses two parents | Acts on an individual chromosome |
| Creates new combinations | Adds or restores variation |
| Example: exchange chromosome sections | Example: flip 0 to 1 |

Both operators are important. Crossover combines existing information, while mutation introduces additional variation.

---

## 8. Common Beginner Mistakes ⚠️

1. **Confusing objective value with fitness:** Always know whether higher or lower values are better.
2. **Using roulette selection with unsuitable weights:** Selection weights should be non-negative and meaningful.
3. **Choosing an invalid crossover point:** For one-point crossover, choose a point between genes, not before the first or after the last gene.
4. **Forgetting to copy before mutation:** Without copying, the original chromosome may also be changed.
5. **Setting mutation too high:** Excessive mutation can make the search behave almost randomly.
6. **Expecting the same random output every time:** Random choices can produce different offspring on different runs.

---

## 9. Quick Revision 📝

- **Selection:** Chooses parents from the population.
- **Roulette-wheel selection:** Selection probability is proportional to fitness.
- **Tournament selection:** Random contestants compete; the best is selected.
- **Crossover:** Combines parts of two parents.
- **One-point crossover:** Exchanges sections after one crossover point.
- **Two-point crossover:** Exchanges the section between two points.
- **Mutation:** Randomly changes one or more genes.
- **Bit-flip mutation:** Changes 0 to 1 or 1 to 0.
- **Mutation rate:** Probability of changing a gene.

### Important Formulas

Roulette-wheel selection probability:

\[
P_i = \frac{Fitness_i}{\sum_{j=1}^{n} Fitness_j}
\]

Bit-flip mutation condition in the example:

\[
\text{If random number} < \text{mutation rate, flip the bit}
\]

---

## 10. Practice Questions ✍️

Try these before checking the answers.

### A. Theory

1. What is the main purpose of selection in a Genetic Algorithm?
2. What is the difference between crossover and mutation?
3. Explain tournament selection in your own words.
4. What may happen if the mutation rate is extremely high?
5. Why should a GA maintain diversity in its population?

### B. Mathematics

**Question 1:** Four chromosomes have fitness values 3, 5, 7 and 5. Calculate the roulette-wheel selection probability of each chromosome.

**Question 2:** Perform one-point crossover:

- Parent 1: `101 | 100`
- Parent 2: `010 | 011`

Write both children.

**Question 3:** Apply bit-flip mutation to `110101` if the fifth bit changes.

### C. Python Practice

1. Write a Python function that flips one randomly selected bit in a binary chromosome.
2. Write a Python function for one-point crossover.
3. Create a population of four binary chromosomes and use tournament selection to choose one parent.

---

## 11. Short Quiz — MCQs 🧠

**Q1.** Which operator chooses parents?

A. Mutation  
B. Selection  
C. Crossover  
D. Initialization

**Q2.** In roulette-wheel selection, a chromosome's selection probability is based on:

A. Its length  
B. Its position in the list  
C. Its fitness value  
D. Its name

**Q3.** Tournament selection chooses:

A. The best chromosome from a randomly selected group  
B. Only the first chromosome  
C. A chromosome with no fitness  
D. Every chromosome at once

**Q4.** One-point crossover uses:

A. No crossover point  
B. One crossover point  
C. Three crossover points  
D. Only mutation

**Q5.** In binary bit-flip mutation, what happens to 0?

A. It remains 0  
B. It becomes 2  
C. It becomes 1  
D. It is deleted

**Q6.** What is the main purpose of mutation?

A. To remove the population  
B. To introduce variation  
C. To calculate the mean  
D. To sort chromosomes

**Q7.** If the mutation rate is 0.05, the probability of mutation for each gene is:

A. 5%  
B. 50%  
C. 0.5%  
D. 95%

**Q8.** Which operator combines genetic information from two parents?

A. Selection  
B. Fitness evaluation  
C. Crossover  
D. Initialization

### MCQ Answer Key

1. B — Selection  
2. C — Its fitness value  
3. A — The best chromosome from a randomly selected group  
4. B — One crossover point  
5. C — It becomes 1  
6. B — To introduce variation  
7. A — 5%  
8. C — Crossover

---

## 12. Homework 🏠

Complete these tasks:

- [ ] Explain roulette-wheel selection and tournament selection.
- [ ] Calculate selection probabilities for fitness values 4, 6 and 10.
- [ ] Perform one-point crossover on two binary chromosomes of length 8.
- [ ] Write and test a bit-flip mutation function.
- [ ] Run the crossover and mutation examples at least three times.
- [ ] Write down how the output changes between runs.

---

## 13. Key Terms

| Term | Meaning |
|---|---|
| Parent | Chromosome selected to reproduce |
| Offspring | New chromosome created from parent(s) |
| Selection | Choosing parent chromosomes |
| Crossover point | Position where chromosome sections are exchanged |
| Mutation | Random change in a gene |
| Mutation rate | Probability of mutation |
| Selection pressure | How strongly selection favours fitter chromosomes |

---

## 📌 Course Progress

- [x] Day 1 — Introduction to Optimization
- [x] Day 2 — Mathematical Foundations of Optimization
- [x] Day 3 — Numerical Optimization Basics
- [x] Day 4 — Gradient Descent and Optimization Algorithms
- [x] Day 5 — Introduction to Evolutionary Algorithms
- [x] Day 6 — Chromosome Representation and Fitness Evaluation
- [x] Day 7 — Selection, Crossover and Mutation
- [ ] Day 8 — Building a Complete Genetic Algorithm
- [ ] Day 9 — Genetic Algorithm Parameters and Performance
- [ ] Day 10 — Constraint Handling in Optimization
- [ ] Day 11 — Advanced Evolutionary Algorithm Concepts
- [ ] Day 12 — Multi-Objective Optimization
- [ ] Day 13 — Numerical Optimization Methods
- [ ] Day 14 — Practical Optimization Project
- [ ] Day 15 — Final Revision and Assessment

**Progress: 7/15 days = 46.7%**

### 🔜 Next Lesson: Day 8

**Building a Complete Genetic Algorithm**

We will combine initialization, fitness evaluation, selection, crossover and mutation into one complete beginner-friendly Python program. We will also learn how a new generation is formed and how to track the best solution.

---

⭐ **Keep practising!** Understanding each operator clearly will make it much easier to build a complete Genetic Algorithm.
