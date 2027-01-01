# 🧬 Day 8: Building a Complete Genetic Algorithm in Python

> **Course:** 15-Day Evolutionary Algorithms and Numerical Optimization  
> **Day:** 8 of 15 | **Progress:** 53.3%  
> **Previous lesson:** Selection, Crossover and Mutation

## 🎯 Learning Objectives

By the end of this lesson, you will be able to:
1. Explain the complete Genetic Algorithm (GA) workflow.
2. Understand generations, elitism and population replacement.
3. Set stopping conditions.
4. Build a simple Genetic Algorithm in Python.
5. Track the best solution over multiple generations.

## 1. Quick Recap

A Genetic Algorithm is an optimization method inspired by biological evolution.

- **Population:** A group of candidate solutions.
- **Chromosome:** One candidate solution.
- **Gene:** One part of a chromosome.
- **Fitness:** A score that measures solution quality.
- **Parent:** A chromosome selected to reproduce.
- **Offspring:** A new chromosome created from parent(s).
- **Generation:** One population during the search.

The three operators from Day 7 are:

| Operator | Purpose |
|---|---|
| Selection | Select parents |
| Crossover | Combine parent chromosomes |
| Mutation | Introduce random changes |

## 2. Complete Genetic Algorithm Workflow

1. Define the problem and fitness function.
2. Create an initial population.
3. Evaluate the fitness of every chromosome.
4. Preserve the best chromosome(s), if using elitism.
5. Select parents.
6. Apply crossover to create offspring.
7. Apply mutation.
8. Build the next generation.
9. Repeat until a stopping condition is met.
10. Return the best solution found.

<pre>
Start
  |
Create initial population
  |
Evaluate fitness
  |
Preserve elite chromosome(s)
  |
Select parents
  |
Crossover and mutation
  |
Create next generation
  |
Stopping condition met?
  | No
  └──── Repeat
  |
 Yes
  |
Return best solution
  |
 End
</pre>

## 3. Example Optimization Problem

**Goal:** Find a binary chromosome containing as many 1s as possible.

Our fitness function is:

\[
Fitness(x) = \text{Number of 1s in the chromosome}
\]

Examples:

| Chromosome | Fitness |
|---|---:|
| `101101` | 4 |
| `111111` | 6 |
| `000000` | 0 |

For a chromosome of length 6, the maximum possible fitness is 6. The optimal chromosome is `111111`.

This is a maximization problem because we want the fitness to be as high as possible.

## 4. Population Initialization

We begin by creating random binary chromosomes.

```python
import random

population_size = 4
chromosome_length = 6
population = []

for i in range(population_size):
    chromosome = []

    for j in range(chromosome_length):
        gene = random.randint(0, 1)
        chromosome.append(gene)

    population.append(chromosome)

print("Initial population:")
for chromosome in population:
    print(chromosome)
```

**Explanation:**
- `population_size` decides how many chromosomes to create.
- `chromosome_length` decides how many genes each chromosome contains.
- `random.randint(0, 1)` generates either 0 or 1.
- Each completed chromosome is added to the population.

The output changes between runs because the population is random.

## 5. Fitness Evaluation

Our goal is to maximize the number of 1s.

```python
def fitness(chromosome):
    return sum(chromosome)

chromosome = [1, 0, 1, 1, 0, 1]
print("Fitness:", fitness(chromosome))
```

**Output:**
```text
Fitness: 4
```

The chromosome contains four 1s.

To evaluate the complete population:

```python
fitness_values = []

for chromosome in population:
    score = fitness(chromosome)
    fitness_values.append(score)

print(fitness_values)
```

Each fitness value corresponds to the chromosome at the same index in the population.

## 6. Selection: Tournament Selection

Tournament selection randomly chooses a small group and selects the chromosome with the highest fitness.

```python
def tournament_selection(population, fitness_values, tournament_size=2):
    selected_indices = random.sample(
        range(len(population)), tournament_size
    )

    best_index = selected_indices[0]

    for index in selected_indices:
        if fitness_values[index] > fitness_values[best_index]:
            best_index = index

    return population[best_index].copy()
```

**Step by step:**
1. `random.sample()` chooses two different population indices.
2. `best_index` initially stores the first selected index.
3. The loop compares the fitness values of the contestants.
4. The chromosome with the highest fitness is returned.
5. `.copy()` gives us a separate chromosome list.

## 7. Crossover: One-Point Crossover

Crossover combines two parents to create children.

```python
def one_point_crossover(parent1, parent2):
    point = random.randint(1, len(parent1) - 1)

    child1 = parent1[:point] + parent2[point:]
    child2 = parent2[:point] + parent1[point:]

    return child1, child2
```

**Worked example:**

Parent 1: `110 | 010`  
Parent 2: `001 | 111`

Exchange the sections after the crossover point:

- Child 1: `110` + `111` = `110111`
- Child 2: `001` + `010` = `001010`

The parents should have equal chromosome lengths for this example.

## 8. Mutation: Bit-Flip Mutation

Mutation randomly changes genes in a binary chromosome.

- 0 becomes 1.
- 1 becomes 0.

```python
def bit_flip_mutation(chromosome, mutation_rate=0.1):
    mutated = chromosome.copy()

    for i in range(len(mutated)):
        if random.random() < mutation_rate:
            mutated[i] = 1 - mutated[i]

    return mutated
```

A mutation rate of `0.1` means each gene has a 10% chance of being flipped when this function is applied.

The expression `1 - mutated[i]` flips a binary gene:
- `1 - 0 = 1`
- `1 - 1 = 0`

## 9. Elitism ⭐

Elitism means copying one or more of the best chromosomes directly into the next generation.

**Why use it?**
- It protects the best solution found in the current population.
- It reduces the chance of losing a strong chromosome through crossover or mutation.
- It allows the remaining population to continue exploring.

Example: If the fitness values are `2, 4, 3, 5`, the chromosome with fitness 5 is the best. With one elite, copy that chromosome unchanged into the next generation.

**Caution:** Too much elitism can reduce diversity and cause premature convergence.

## 10. Population Replacement

Population replacement decides which chromosomes form the next generation.

A simple generational replacement strategy:

1. Copy the elite chromosome(s), if elitism is enabled.
2. Generate offspring using selection, crossover and mutation.
3. Add offspring until the new population reaches the required size.
4. Replace the old population with the new population.

If the population size is 10, the next generation should also contain 10 chromosomes.

## 11. Stopping Conditions

A GA needs a rule for deciding when to stop.

Common stopping conditions include:

1. **Maximum generations:** Stop after a fixed number of generations.
2. **Target fitness:** Stop when a desired fitness score is reached.
3. **No improvement:** Stop if the best fitness does not improve for a specified number of generations.
4. **Time limit:** Stop after a set amount of computation time.

In our example, we use a maximum generation limit and a target fitness.

## 12. Complete Genetic Algorithm in Python 🐍

This program combines initialization, fitness evaluation, tournament selection, crossover, mutation, elitism and population replacement.

```python
import random

# 1. Problem settings
POPULATION_SIZE = 10
CHROMOSOME_LENGTH = 8
GENERATIONS = 50
MUTATION_RATE = 0.05
TOURNAMENT_SIZE = 3
TARGET_FITNESS = CHROMOSOME_LENGTH

# 2. Fitness function: maximize the number of 1s
def fitness(chromosome):
    return sum(chromosome)

# 3. Create a random chromosome
def create_chromosome():
    chromosome = []

    for i in range(CHROMOSOME_LENGTH):
        chromosome.append(random.randint(0, 1))

    return chromosome

# 4. Create the initial population
def create_population():
    population = []

    for i in range(POPULATION_SIZE):
        population.append(create_chromosome())

    return population

# 5. Tournament selection
def tournament_selection(population, fitness_values):
    selected_indices = random.sample(
        range(len(population)), TOURNAMENT_SIZE
    )

    best_index = selected_indices[0]

    for index in selected_indices:
        if fitness_values[index] > fitness_values[best_index]:
            best_index = index

    return population[best_index].copy()

# 6. One-point crossover
def crossover(parent1, parent2):
    point = random.randint(1, CHROMOSOME_LENGTH - 1)

    child1 = parent1[:point] + parent2[point:]
    child2 = parent2[:point] + parent1[point:]

    return child1, child2

# 7. Bit-flip mutation
def mutate(chromosome):
    child = chromosome.copy()

    for i in range(len(child)):
        if random.random() < MUTATION_RATE:
            child[i] = 1 - child[i]

    return child

# 8. Run the Genetic Algorithm
population = create_population()

best_solution = None
best_score = -1

for generation in range(GENERATIONS):

    # Evaluate the current population
    fitness_values = []

    for chromosome in population:
        fitness_values.append(fitness(chromosome))

    # Find the best chromosome in this generation
    generation_best_index = fitness_values.index(max(fitness_values))
    generation_best = population[generation_best_index].copy()
    generation_best_score = fitness_values[generation_best_index]

    # Update the best solution found so far
    if generation_best_score > best_score:
        best_score = generation_best_score
        best_solution = generation_best.copy()

    print(
        "Generation:", generation + 1,
        "| Best fitness:", best_score,
        "| Best chromosome:", best_solution
    )

    # Stop if the target fitness has been reached
    if best_score == TARGET_FITNESS:
        print("Target fitness reached!")
        break

    # Elitism: preserve the best chromosome
    new_population = [generation_best.copy()]

    # Fill the rest of the next generation
    while len(new_population) < POPULATION_SIZE:

        parent1 = tournament_selection(population, fitness_values)
        parent2 = tournament_selection(population, fitness_values)

        child1, child2 = crossover(parent1, parent2)

        child1 = mutate(child1)
        child2 = mutate(child2)

        new_population.append(child1)

        if len(new_population) < POPULATION_SIZE:
            new_population.append(child2)

    # Replace the old population
    population = new_population

print("\\nFinal best solution:", best_solution)
print("Final best fitness:", best_score)
```

### Understanding the Main Program

| Code part | Purpose |
|---|---|
| `create_chromosome()` | Creates one random chromosome |
| `create_population()` | Creates the initial population |
| `fitness()` | Counts the number of 1s |
| `tournament_selection()` | Selects a parent |
| `crossover()` | Creates children from parents |
| `mutate()` | Randomly flips genes |
| `new_population` | Stores the next generation |
| `generation_best` | Best chromosome in the current generation |
| `best_solution` | Best chromosome found so far |

### Expected Result

The exact output varies because the algorithm uses random operations. A successful run may eventually find:

```text
Final best solution: [1, 1, 1, 1, 1, 1, 1, 1]
Final best fitness: 8
```

The maximum fitness is 8 because the chromosome has 8 genes and each gene can be at most 1. The target may be reached before all 50 generations.

## 13. Current Best vs Best So Far

These two ideas are related but different:

- **Current generation best:** The best chromosome in the population at this generation.
- **Best so far:** The best chromosome discovered in any generation up to this point.

The variables `best_solution` and `best_score` preserve the best result found during the run. Elitism also carries the current generation's best chromosome into the next generation.

## 14. Common Beginner Mistakes ⚠️

1. Forgetting to evaluate the new population in the next iteration.
2. Accidentally changing a parent while mutating a child.
3. Creating too many or too few chromosomes in the next generation.
4. Forgetting to preserve the elite chromosome.
5. Using a tournament size larger than the population size.
6. Forgetting a stopping condition.
7. Assuming every random run produces the same result.
8. Confusing the current generation's best solution with the best-so-far solution.

## 15. Quick Revision 📝

- Initialization creates the first population.
- Fitness evaluation measures solution quality.
- Selection chooses parents.
- Crossover combines parent information.
- Mutation introduces random variation.
- Elitism protects the best chromosome(s).
- Replacement creates the next generation.
- A stopping condition decides when the algorithm ends.
- Best-so-far records the best candidate found during the run.

**Complete GA cycle:**

\[
\text{Initialize} \rightarrow \text{Evaluate} \rightarrow
\text{Select} \rightarrow \text{Crossover} \rightarrow
\text{Mutate} \rightarrow \text{Replace} \rightarrow
\text{Repeat}
\]

## 16. Practice Questions ✍️

### A. Theory

1. What are the main steps in a Genetic Algorithm?
2. Why is fitness evaluation required?
3. What is elitism?
4. What is population replacement?
5. Give three examples of stopping conditions.
6. What is the difference between the current generation's best solution and the best-so-far solution?

### B. Mathematics

1. A binary chromosome is `10110110`. Calculate its fitness if fitness is the number of 1s.
2. A population has fitness values 2, 5, 3 and 6. Which chromosome has the highest fitness?
3. A GA has a population size of 12. If 2 elite chromosomes are copied, how many additional offspring are needed to fill the next generation?
4. A chromosome has 10 genes. What is its maximum possible sum-of-ones fitness?

### C. Python Practice

1. Write a function to create a random binary chromosome of length 8.
2. Write a fitness function that counts the number of 1s.
3. Write a tournament selection function.
4. Add one-point crossover and bit-flip mutation.
5. Build a next generation with one elite chromosome.
6. Run the algorithm for 20 generations and print the best fitness in each generation.

## 17. Short Quiz — MCQs 🧠

**Q1.** What is the first main step in a basic Genetic Algorithm?

A. Mutation  
B. Population initialization  
C. Crossover  
D. Replacement

**Q2.** What does fitness evaluation measure?

A. Chromosome colour  
B. Solution quality  
C. Number of Python files  
D. Program name

**Q3.** What is the purpose of elitism?

A. Remove the best chromosome  
B. Preserve the best chromosome(s)  
C. Increase chromosome length  
D. Stop mutation permanently

**Q4.** What does population replacement do?

A. Forms the next generation  
B. Deletes the fitness function  
C. Changes Python versions  
D. Calculates a derivative

**Q5.** Which is a valid stopping condition?

A. Maximum number of generations  
B. Variable name  
C. Chromosome colour  
D. Number of comments

**Q6.** What is the purpose of `chromosome.copy()`?

A. Sort the chromosome  
B. Create a separate copy  
C. Delete the chromosome  
D. Calculate fitness

**Q7.** If a chromosome has 8 binary genes, what is its maximum sum-of-ones fitness?

A. 4  
B. 7  
C. 8  
D. 16

**Q8.** What does the best-so-far solution represent?

A. The first chromosome only  
B. The best candidate found across the run so far  
C. The last chromosome in the list  
D. A randomly generated number

### MCQ Answer Key

1. B — Population initialization
2. B — Solution quality
3. B — Preserve the best chromosome(s)
4. A — Forms the next generation
5. A — Maximum number of generations
6. B — Create a separate copy
7. C — 8
8. B — The best candidate found across the run so far

## 18. Homework 🏠

- [ ] Type and run the complete Genetic Algorithm program.
- [ ] Change the chromosome length from 8 to 10.
- [ ] Change the population size from 10 to 20.
- [ ] Try mutation rates of 0.01 and 0.10.
- [ ] Observe how the best fitness changes.
- [ ] Remove elitism and compare results across several runs.
- [ ] Write 4–5 lines explaining why elitism can be useful.
- [ ] Explain the complete GA cycle in your own words.

**Experiment tip:** For a fair comparison, run each configuration several times. Random algorithms can behave differently from run to run.

## 19. Key Terms

| Term | Meaning |
|---|---|
| Genetic Algorithm | Population-based optimization method inspired by evolution |
| Generation | One population during the search |
| Fitness evaluation | Measuring chromosome quality |
| Elitism | Preserving the best chromosome(s) |
| Replacement | Forming the next population |
| Stopping condition | Rule that ends the algorithm |
| Best-so-far | Best solution discovered up to the current point |
| Convergence | Population or fitness values become increasingly similar or stop improving |

---

## 📌 Course Progress

- [x] Day 1 — Introduction to Optimization
- [x] Day 2 — Mathematical Foundations of Optimization
- [x] Day 3 — Numerical Optimization Basics
- [x] Day 4 — Gradient Descent and Optimization Algorithms
- [x] Day 5 — Introduction to Evolutionary Algorithms
- [x] Day 6 — Chromosome Representation and Fitness Evaluation
- [x] Day 7 — Selection, Crossover and Mutation
- [x] Day 8 — Building a Complete Genetic Algorithm
- [ ] Day 9 — Genetic Algorithm Parameters and Performance
- [ ] Day 10 — Constraint Handling in Optimization
- [ ] Day 11 — Advanced Evolutionary Algorithm Concepts
- [ ] Day 12 — Multi-Objective Optimization
- [ ] Day 13 — Numerical Optimization Methods
- [ ] Day 14 — Practical Optimization Project
- [ ] Day 15 — Final Revision and Assessment

**Progress: 8/15 days = 53.3%**

### 🔜 Next Lesson: Day 9

**Genetic Algorithm Parameters and Performance**

We will study population size, mutation rate, crossover rate, selection pressure, convergence and how parameter choices affect GA performance.

⭐ Keep practising! Day 8 combines the individual GA operators into one complete optimization process.
