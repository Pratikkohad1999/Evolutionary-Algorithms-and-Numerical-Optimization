# 🧬 Day 5: Evolutionary Algorithms – Introduction and Biological Inspiration

> **15-Day Beginner-to-Advanced Course: Evolutionary Algorithms & Numerical Optimization**  
> **Level:** Beginner-friendly | **Day:** 5 of 15

## 🎯 Learning Objectives
By the end of this lesson, you should be able to:
- Explain evolutionary algorithms and their biological inspiration.
- Understand population, individual, chromosome, gene, and fitness.
- Describe selection, crossover, and mutation.
- Trace a simple genetic algorithm example.
- Write Python code to create and evaluate a population.

## 1. 🔁 Quick Revision: Day 4
| Topic | Meaning |
|---|---|
| Optimization | Finding the best solution |
| Objective function | Measures the quality of a solution |
| Derivative | Measures slope or rate of change |
| Gradient descent | Updates a solution opposite to the gradient |
| Learning rate | Controls the update size |
| Evolutionary algorithm | Searches using a population of candidates |

**Remember:** Gradient descent usually uses derivatives. Evolutionary algorithms generally do not require derivatives; they evaluate candidates using a fitness function.

## 2. 🌱 What Is an Evolutionary Algorithm?
An **Evolutionary Algorithm (EA)** is an optimization method inspired by natural evolution.

In nature, organisms have different characteristics. Some characteristics can improve survival and reproduction. Useful characteristics may be passed to future generations.

An evolutionary algorithm applies a related idea to problem-solving:
1. Start with a group of possible solutions.
2. Evaluate how good each solution is.
3. Select some candidates as parents.
4. Combine and/or change them to create new candidates.
5. Repeat to improve the population.

The goal is to find a solution with good fitness. An EA is inspired by evolution; it does not need to model every detail of real biology.

## 3. 🧬 Biology Concepts and Optimization Terms
| Biology concept | EA concept | Meaning |
|---|---|---|
| Organism | Individual | One possible answer |
| Group of organisms | Population | A group of possible answers |
| DNA | Chromosome | Encoded representation of an answer |
| Gene | Gene | One part of a chromosome |
| Natural selection | Selection | Prefer better candidates as parents |
| Reproduction | Crossover | Combine parts of parent candidates |
| Variation | Mutation | Randomly change a candidate |
| Adaptation | Fitness | Score measuring solution quality |
| Generation | Generation | One cycle of the algorithm |

**Important definitions:**
- **Individual:** One candidate solution.
- **Population:** A collection of candidate solutions.
- **Chromosome:** The encoded representation of an individual.
- **Gene:** One component of a chromosome.
- **Fitness function:** Measures how good a candidate is.
- **Generation:** One round of creating and evaluating candidates.

## 4. 🔢 Chromosome Representation
Suppose a problem has five yes/no decisions. Represent a candidate using five binary genes:
- `1` means selected.
- `0` means not selected.

Example chromosome:

```text
1 0 1 1 0
```

This chromosome has five genes: 1, 0, 1, 1, and 0.

A population may look like:

```text
Individual 1: 1 0 1 1 0
Individual 2: 0 1 1 0 1
Individual 3: 1 1 0 0 0
Individual 4: 0 0 1 1 1
```

This is called **binary representation**. Other problems can use integers, real numbers, or permutations.

## 5. ⭐ What Is a Fitness Function?
A **fitness function** gives a score to a candidate solution.

For a maximization problem, a higher fitness score is generally better.

Example: maximize the number of 1s in a five-gene chromosome.

\[
Fitness(chromosome)=\text{number of 1s}
\]

| Chromosome | Fitness |
|---|---:|
| 1 0 1 1 0 | 3 |
| 0 1 1 0 1 | 3 |
| 1 1 0 0 0 | 2 |
| 0 0 1 1 1 | 3 |
| 1 1 1 1 1 | 5 |

The maximum possible fitness is 5.

For a minimization problem, lower objective values should be preferred. If \(f(x)\geq0\), one possible transformation is:

\[
Fitness(x)=\frac{1}{1+f(x)}
\]

A smaller objective value then produces a larger fitness score. The fitness function must correctly represent the real goal of the problem.

## 6. 🔄 Main Stages of a Genetic Algorithm
A **Genetic Algorithm (GA)** is a common type of evolutionary algorithm.

1. **Initialization:** Create an initial population, often randomly.
2. **Fitness evaluation:** Calculate each candidate's fitness.
3. **Selection:** Choose individuals to become parents.
4. **Crossover:** Combine parts of parents to create offspring.
5. **Mutation:** Randomly change one or more genes.
6. **Replacement:** Form the next generation.
7. **Stopping condition:** Stop when a target is reached or a limit is met.

```text
Initial Population
        ↓
 Fitness Evaluation
        ↓
     Selection
        ↓
     Crossover
        ↓
      Mutation
        ↓
  Next Generation
        ↓
 Stopping condition?
   No ↙       ↘ Yes
 Repeat       Best solution
```

## 7. 👨‍👩‍👧 Selection: Choosing Parents
Selection decides which individuals can reproduce.

A common method is **tournament selection**:
1. Randomly choose a small group.
2. Compare their fitness values.
3. Select the best candidate in that group.
4. Repeat to select another parent.

Example:

| Individual | Fitness |
|---|---:|
| A | 2 |
| B | 5 |
| C | 3 |
| D | 4 |

If B and C are in the same tournament, B wins because its fitness is 5.

Selection favors better candidates, but diversity is also important. If the population becomes too similar too early, the search may become limited.

## 8. 🤝 Crossover: Combining Parents
Crossover combines information from two parent chromosomes.

```text
Parent 1: 1 1 0 | 0 1
Parent 2: 0 0 1 | 1 0

Child 1:  1 1 0 | 1 0
Child 2:  0 0 1 | 0 1
```

The parts after the crossover point are exchanged. This is called **one-point crossover**.

## 9. 🎲 Mutation: Introducing Random Changes
Mutation randomly changes one or more genes.

```text
Before mutation: 1 0 1 1 0
After mutation:  1 0 0 1 0
```

The third gene changed from 1 to 0. For binary chromosomes, this is called **bit-flip mutation**.

Mutation introduces new possibilities and helps maintain diversity. A mutation probability controls how often genes are changed. Too much mutation can make the search overly random; too little can reduce diversity.

## 10. ✏️ Worked Example: One Generation
Goal: maximize the number of 1s in a chromosome of length 4.

\[
Fitness(chromosome)=\text{number of 1s}
\]

Initial population:

| Individual | Chromosome | Fitness |
|---|---|---:|
| A | 1 0 1 0 | 2 |
| B | 1 1 0 1 | 3 |
| C | 0 0 1 0 | 1 |
| D | 1 1 1 0 | 3 |

**Step 1 – Evaluate:** Fitness scores are 2, 3, 1, and 3.

**Step 2 – Select:** For this simple example, choose B and D.

```text
Parent B: 1 1 | 0 1
Parent D: 1 1 | 1 0
```

**Step 3 – Crossover:** Swap the parts after the crossover point.

```text
Child 1: 1 1 | 1 0
Child 2: 1 1 | 0 1
```

**Step 4 – Mutation:** Suppose the last gene of Child 2 flips.

```text
Before: 1 1 0 1
After:  1 1 0 0
```

**Step 5 – Evaluate offspring:**

| Child | Chromosome | Fitness |
|---|---|---:|
| Child 1 | 1 1 1 0 | 3 |
| Child 2 | 1 1 0 0 | 2 |

These offspring can help form the next generation. This is a simplified illustration; real GAs can use different operators and replacement rules.

## 11. 🐍 Python: Create and Evaluate a Population
This beginner-friendly example uses basic Python only.

```python
# Each inner list is one chromosome
population = [
    [1, 0, 1, 1, 0],
    [0, 1, 1, 0, 1],
    [1, 1, 0, 0, 0],
    [0, 0, 1, 1, 1]
]

# Fitness = number of 1s
def fitness(chromosome):
    total = 0
    for gene in chromosome:
        total = total + gene
    return total

# Evaluate every individual
for i in range(len(population)):
    chromosome = population[i]
    score = fitness(chromosome)

    print(
        "Individual:", i + 1,
        "Chromosome:", chromosome,
        "Fitness:", score
    )
```

### Understand the code
- `population` stores candidate solutions.
- Each inner list is one chromosome.
- Each number is a gene.
- `fitness()` adds the genes and returns the score.
- The loop evaluates each individual.

### Expected output

```text
Individual: 1 Chromosome: [1, 0, 1, 1, 0] Fitness: 3
Individual: 2 Chromosome: [0, 1, 1, 0, 1] Fitness: 3
Individual: 3 Chromosome: [1, 1, 0, 0, 0] Fitness: 2
Individual: 4 Chromosome: [0, 0, 1, 1, 1] Fitness: 3
```

**Try it:** Add `[1, 1, 1, 1, 1]` to the population. What is its fitness?

## 12. 🧭 Where Are Evolutionary Algorithms Useful?
- Scheduling jobs or employee shifts.
- Finding efficient routes.
- Selecting useful machine-learning features.
- Tuning model parameters.
- Engineering design.
- Complex search problems where derivatives are unavailable or unhelpful.

They are not guaranteed to find the global optimum. Results depend on the representation, fitness function, operators, and parameter settings.

## 13. ⚖️ Evolutionary Algorithms vs Gradient Descent
| Feature | Gradient Descent | Evolutionary Algorithms |
|---|---|---|
| Inspiration | Mathematical derivatives | Biological evolution |
| Candidates | Often one current solution | Population of solutions |
| Derivatives | Usually uses them | Usually does not require them |
| Main update | Move opposite to gradient | Selection, crossover, mutation |
| Search | Uses local slope information | Explores using candidate variation |
| Challenge | Local minima and learning-rate choice | Computational cost and parameter tuning |

Neither approach is best for every problem. Choose based on the problem's structure.

## 14. 📝 Revision Notes
- Evolutionary algorithms are inspired by natural evolution.
- A population contains multiple candidate solutions.
- An individual is one candidate.
- A chromosome represents a candidate.
- A gene is one part of a chromosome.
- A fitness function measures solution quality.
- Selection chooses parents.
- Crossover combines parent information.
- Mutation introduces random changes.
- A generation is one cycle.
- A genetic algorithm is one type of evolutionary algorithm.

### 📌 Formula Sheet

For the binary example:

\[
Fitness(chromosome)=\sum_{i=1}^{n} gene_i
\]

where each gene is 0 or 1.

For a non-negative minimization objective:

\[
Fitness(x)=\frac{1}{1+f(x)}
\]

## 15. 💪 Practice Problems

### Concept Questions
**Q1.** What is an evolutionary algorithm?

**Q2.** What is the difference between a gene and a chromosome?

**Q3.** What is a population?

**Q4.** What is the purpose of a fitness function?

**Q5.** Explain selection, crossover, and mutation.

### Calculation Questions
**Q6.** Calculate the number of 1s in this chromosome:

```text
1 0 1 1 0 1
```

**Q7.** A chromosome is `0 1 0 1 1`. If the second gene flips, what is the new chromosome?

**Q8.** Perform one-point crossover:

```text
Parent 1: 1 0 | 1 1
Parent 2: 0 1 | 0 0
```

**Q9.** For minimization, which objective value is better: 2 or 8?

**Q10.** Give one reason mutation is useful.

## 16. ✅ Short Quiz (MCQs)

**1. Evolutionary algorithms are inspired by:**
- A. Natural evolution
- B. Database management
- C. File compression
- D. Sorting algorithms

**2. A group of candidate solutions is called:**
- A. Gene
- B. Population
- C. Derivative
- D. Constraint

**3. One part of a chromosome is called:**
- A. Generation
- B. Fitness
- C. Gene
- D. Population

**4. A fitness function measures:**
- A. Candidate solution quality
- B. Program length
- C. Screen size
- D. Number of Python files

**5. Combining parts of two parents is called:**
- A. Mutation
- B. Crossover
- C. Initialization
- D. Convergence

**6. Randomly changing a gene is called:**
- A. Selection
- B. Sorting
- C. Mutation
- D. Evaluation

**7. A common binary chromosome uses:**
- A. 0 and 1
- B. Only letters
- C. Only decimal points
- D. Images only

**8. A genetic algorithm is:**
- A. A type of evolutionary algorithm
- B. A database
- C. A Python data type
- D. A plotting library

### MCQ Answer Key
| Question | Correct answer |
|---:|---|
| 1 | A |
| 2 | B |
| 3 | C |
| 4 | A |
| 5 | B |
| 6 | C |
| 7 | A |
| 8 | A |

## 17. 🏠 Homework
1. Create a population with at least five binary chromosomes, each containing six genes.
2. Write a Python `fitness()` function that counts the number of 1s.
3. Print each chromosome and its fitness.
4. Identify the chromosome with the highest fitness.
5. Write two parent chromosomes and perform one-point crossover by hand.
6. Flip one gene to demonstrate bit-flip mutation.
7. In 3–5 sentences, explain how natural selection inspired genetic algorithms.

## 📚 Key Terms
| Term | Simple meaning |
|---|---|
| Evolutionary Algorithm | Optimization method inspired by evolution |
| Genetic Algorithm | A type of evolutionary algorithm |
| Individual | One candidate solution |
| Population | Group of candidate solutions |
| Chromosome | Encoded candidate solution |
| Gene | One part of a chromosome |
| Fitness | Score measuring solution quality |
| Selection | Choosing parents |
| Crossover | Combining parent information |
| Mutation | Randomly changing genes |
| Generation | One cycle of the algorithm |
| Offspring | New candidate created from parents |

## 📈 15-Day Course Progress
| Day | Topic | Status |
|---:|---|---|
| 1 | Introduction to Optimization | ✅ Completed |
| 2 | Mathematical Foundations of Optimization | ✅ Completed |
| 3 | Numerical Optimization Basics | ✅ Completed |
| 4 | Gradient Descent and Optimization Algorithms | ✅ Completed |
| 5 | Evolutionary Algorithms: Introduction and Biological Inspiration | 📘 Current lesson |
| 6–15 | Upcoming lessons | ⏳ To study |

**Progress: 5/15 days = 33.3%**

## 🚀 Next Lesson: Day 6
**Genetic Algorithms: Chromosome Representation, Population Initialization, and Fitness Evaluation**

You will learn:
- Different chromosome representations.
- How to create an initial population.
- How to design a fitness function.
- How to evaluate and compare candidates.
- A practical Python example.

⭐ **Study tip:** Practice identifying the population, chromosome, gene, and fitness function in a small example. Then write the Python code yourself. These building blocks will make the next lessons easier.
