# Artificial Intelligence (PE3204CS) - Comprehensive Exam Study Guide

## 📊 Analysis of Previous Year Question Papers

After scanning the provided papers (including regular and sessional exams), the following patterns and **Most Important Questions** emerge. 

### High Priority Topics (Frequently Asked for 12 Marks):
1. **Production Systems**: Architecture, components, characteristics, and application to real-world problems.
2. **Search Algorithms**: A* Algorithm (with optimality/completeness), MinMax Algorithm (with example), Hill Climbing (and its variants).
3. **Problem Solving**: Water Jug Problem, Missionaries & Cannibals, Blocks World Problem (Planning).
4. **Knowledge Representation**: Properties of good KR, Mappings, Inheritable Knowledge.
5. **Predicate Logic**: Conversion to Clause form, Resolution, Forward vs Backward chaining.
6. **NLP**: Levels of NLP (Morphological, Syntactic, Semantic, Pragmatic).

---

## 📚 UNIT-I: Introduction, Problems, Problem Spaces and Search

### Short Answer Questions (2 Marks)

**1. What is AI / an AI Technique?**
**Answer:** Artificial Intelligence is the study of how to make computers do things at which, at the moment, people are better. An AI technique is a method that exploits knowledge that should be represented in such a way that the knowledge captures generalizations, it can be understood by people who must provide it, it can easily be modified to correct errors, and it can be used in many situations even if it is not totally accurate or complete.

**2. Define State Space Search.**
**Answer:** State space search is a process used in AI where a problem is modeled as a set of states (a state space) and transitions between them. It involves searching for a path from an initial state to a goal state using operators that transform one state into another. 

**3. What is the significance of defining a problem as a state space search?**
**Answer:** Defining a problem as a state space allows the use of generalized search algorithms (like BFS, DFS, A*) to find a sequence of actions that reach the goal. It provides a formal mathematical framework to model the problem, making it computable and allowing systematic exploration of all possible solution paths.

**4. Define Problem Reduction.**
**Answer:** Problem reduction is an approach where a complex, difficult problem is divided into multiple smaller, simpler sub-problems. These sub-problems are solved independently, and their solutions are combined to solve the original problem (often represented using an AND-OR graph).

**5. List the components of a production system.**
**Answer:** A typical production system consists of three main components:
1. A set of rules (Production rules), each consisting of a left side (condition/pattern) and a right side (action).
2. A database/working memory containing current knowledge or state.
3. A control strategy (Inference engine) that specifies the order in which rules will be compared to the database and resolves conflicts.

### Long Answer Questions (10/12 Marks)

**6. Explain the structure and working of a production system and analyze its importance in solving real-world AI problems with suitable examples. / Explain Production System Characteristics.**
**Answer:**
**Introduction:**
A production system is a cognitive architecture in AI used to build expert systems and model human problem-solving. It provides a powerful way to represent declarative knowledge in the form of rules.

**Structure of a Production System:**
1. **Global Database (Working Memory):** This is the central data structure that holds the current state of the problem. It contains the facts and assertions known to be true at any given moment.
2. **Set of Production Rules (Knowledge Base):** These are condition-action pairs formatted as `IF <condition> THEN <action>`. If the condition matches the current state of the global database, the rule is triggered, and the action is executed (which usually modifies the database).
3. **Control System (Inference Engine):** This is the execution mechanism. It evaluates the conditions of the rules against the working memory. If multiple rules match (Conflict Set), it applies a conflict resolution strategy to choose which rule to execute. 

**Working Mechanism (The Recognize-Act Cycle):**
1. **Match:** Compare the conditions of the production rules with the contents of the working memory to find all rules that are satisfied.
2. **Conflict Resolution:** If multiple rules are satisfied, select a single rule to fire based on predefined criteria (e.g., specificity, priority, most recent).
3. **Act:** Execute the action part of the selected rule. This updates the working memory.
4. **Halt:** Stop if a goal state is reached or no rules can be fired.

**Characteristics of a Production System:**
- **Simplicity:** Rules are written in a simple `IF-THEN` format, making them easy to understand.
- **Modularity:** Individual rules can be added, deleted, or modified independently without affecting the rest of the system.
- **Knowledge Intensive:** Highly effective for domains where knowledge is rule-based and heuristics are prominent.
- **Separation of Knowledge and Control:** The knowledge base (rules) is strictly separated from the inference engine.

**Importance & Real-World Examples:**
Production systems are highly important for developing Expert Systems like MYCIN (medical diagnosis) and XCON (computer hardware configuration). 
*Example - Medical Diagnosis:*
- **Rule 1:** IF (patient has fever) AND (patient has rash) THEN (suspect measles).
- **Rule 2:** IF (suspect measles) THEN (recommend blood test X).
Here, the modularity allows doctors to simply add new rules as new medical knowledge is discovered, without rewriting the entire software logic.

**7. Discuss the water jug problem using state space representation and production rules with a neat diagram.**
**Answer:**
**Problem Statement:** You are given two jugs, a 4-gallon jug (Jug A) and a 3-gallon jug (Jug B). Neither has any measuring markers. There is a pump that can be used to fill the jugs with water. How can you get exactly 2 gallons of water into the 4-gallon jug?

**State Space Representation:**
We define the state as a tuple `(x, y)` where:
- `x` = amount of water in the 4-gallon jug (0 ≤ x ≤ 4)
- `y` = amount of water in the 3-gallon jug (0 ≤ y ≤ 3)
- Initial State: `(0, 0)`
- Goal State: `(2, y)` for any y.

**Production Rules:**
1. `(x, y) if x < 4  -> (4, y)`  [Fill the 4-gallon jug]
2. `(x, y) if y < 3  -> (x, 3)`  [Fill the 3-gallon jug]
3. `(x, y) if x > 0  -> (0, y)`  [Empty the 4-gallon jug on the ground]
4. `(x, y) if y > 0  -> (x, 0)`  [Empty the 3-gallon jug on the ground]
5. `(x, y) if x + y >= 4 and y > 0 -> (4, y - (4 - x))` [Pour water from 3-gallon jug into 4-gallon jug until it is full]
6. `(x, y) if x + y >= 3 and x > 0 -> (x - (3 - y), 3)` [Pour water from 4-gallon jug into 3-gallon jug until it is full]
7. `(x, y) if x + y <= 4 and y > 0 -> (x + y, 0)` [Pour all water from 3-gallon jug into 4-gallon jug]
8. `(x, y) if x + y <= 3 and x > 0 -> (0, x + y)` [Pour all water from 4-gallon jug into 3-gallon jug]

**Solution Path:**
| Step | Current State (x, y) | Rule Applied | Action |
|------|----------------------|--------------|--------|
| 1 | (0, 0) | Initial State | Start |
| 2 | (0, 3) | Rule 2 | Fill the 3-gallon jug |
| 3 | (3, 0) | Rule 7 | Pour 3-gallon jug into 4-gallon jug |
| 4 | (3, 3) | Rule 2 | Fill the 3-gallon jug |
| 5 | (4, 2) | Rule 5 | Pour from 3-gal to 4-gal until full (pours 1 gal) |
| 6 | (0, 2) | Rule 3 | Empty the 4-gallon jug |
| 7 | (2, 0) | Rule 7 | Pour all from 3-gal to 4-gal |
| 8 | **(2, 0)** | **Goal State Reached** | We have 2 gallons in Jug A! |

**8. Analyze the key issues and challenges in designing effective AI search programs.**
**Answer:**
Designing effective AI search programs requires addressing several critical issues to ensure the search is efficient, optimal, and complete.

1. **Direction of Search (Forward vs. Backward):**
   - *Forward Search (Data-driven):* Starts from the initial state and applies rules to reach the goal state.
   - *Backward Search (Goal-driven):* Starts from the goal state and applies rules backwards to find the initial state. 
   - *Challenge:* Choosing the right direction depends on the branching factor. If the branching factor from the initial state is huge, backward search might be more efficient, and vice versa.

2. **Selecting the Right Search Algorithm:**
   - Uninformed search (BFS, DFS) vs. Informed search (A*, Best-First). 
   - *Challenge:* Uninformed search algorithms suffer from combinatorial explosion in large state spaces. Informed searches require highly accurate heuristic functions to be efficient.

3. **Representing Nodes and Search Spaces:**
   - How states are represented determines the memory footprint. 
   - *Challenge:* In complex problems (like chess), the state space is too large (10^120 nodes) to fit in memory. Effective representation and pruning techniques (like Alpha-Beta pruning) are necessary.

4. **Matching:**
   - When a search program examines a state, it must check if it matches the goal state or if a specific rule applies.
   - *Challenge:* In complex representations (like predicate logic), matching requires complex Unification algorithms which are computationally expensive.

5. **Knowledge Representation:**
   - How to represent domain knowledge effectively so the search algorithm can use it to prune irrelevant paths.
   - *Challenge:* Balancing between a highly expressive language (which is slow to process) and a restrictive language (which is fast but limited).

**9. Compare and analyze DFS vs BFS. / What is the advantage of DFS over BFS?**
**Answer:**
**Breadth-First Search (BFS):**
- **Mechanism:** Explores the search tree level by level. It visits all nodes at depth `d` before moving to nodes at depth `d+1`.
- **Data Structure:** Uses a Queue (FIFO).
- **Completeness:** Yes, it will always find a solution if one exists.
- **Optimality:** Yes, if all edge weights are equal, BFS finds the shortest path (least number of steps).
- **Time Complexity:** O(b^d) where b is branching factor and d is depth.
- **Space Complexity:** O(b^d) - Needs to store all nodes in the current level, making it highly memory-intensive.

**Depth-First Search (DFS):**
- **Mechanism:** Explores as far down a single branch as possible before backtracking.
- **Data Structure:** Uses a Stack (LIFO).
- **Completeness:** No, it can get stuck in infinite loops if the tree is infinitely deep or contains cycles (unless a visited set is strictly maintained).
- **Optimality:** No, it might find a deep, suboptimal solution first.
- **Time Complexity:** O(b^m) where m is the maximum depth of the tree.
- **Space Complexity:** O(b × m) - Only needs to store a single path from root to leaf node.

**Advantages of DFS over BFS:**
1. **Memory Efficiency:** DFS requires significantly less memory. While BFS memory requirement grows exponentially, DFS grows linearly. This is the primary reason DFS is used in massive game trees.
2. **Speed in certain scenarios:** If the goal node is located deep in the tree and there are many solutions, DFS might stumble upon a solution much faster than BFS.

**10. Explain Missionaries and Cannibals problem.**
**Answer:**
**Problem:** Three missionaries and three cannibals must cross a river using a boat which can carry at most two people, under the constraint that, for both banks, if there are missionaries present on the bank, they cannot be outnumbered by cannibals (if they were, the cannibals would eat the missionaries). The boat cannot cross the river by itself with no people on board.

**State Representation:** 
Let the state be `(M, C, B)` representing the number of Missionaries, Cannibals, and Boat on the *starting/left bank*.
- Initial State: `(3, 3, 1)` -> 3M, 3C, and boat on left side.
- Goal State: `(0, 0, 0)` -> Everyone and boat on the right side.

**Constraints:**
- M >= 0, C >= 0
- If M > 0, then M >= C (Left bank safe)
- If 3-M > 0, then 3-M >= 3-C (Right bank safe)

**Rules / Operators:**
- Send 1 Missionary, 1 Cannibal, etc.

**Solution Steps:**
1. `(3, 3, 1)` -> Send 2 Cannibals to right -> `(3, 1, 0)`
2. `(3, 1, 0)` -> Return 1 Cannibal to left -> `(3, 2, 1)`
3. `(3, 2, 1)` -> Send 2 Cannibals to right -> `(3, 0, 0)`
4. `(3, 0, 0)` -> Return 1 Cannibal to left -> `(3, 1, 1)`
5. `(3, 1, 1)` -> Send 2 Missionaries to right -> `(1, 1, 0)`
6. `(1, 1, 0)` -> Return 1 Missionary, 1 Cannibal to left -> `(2, 2, 1)`
7. `(2, 2, 1)` -> Send 2 Missionaries to right -> `(0, 2, 0)`
8. `(0, 2, 0)` -> Return 1 Cannibal to left -> `(0, 3, 1)`
9. `(0, 3, 1)` -> Send 2 Cannibals to right -> `(0, 1, 0)`
10. `(0, 1, 0)` -> Return 1 Cannibal to left -> `(0, 2, 1)`
11. `(0, 2, 1)` -> Send 2 Cannibals to right -> `(0, 0, 0)` [Goal]

---

## 📚 UNIT-II: Search Techniques & Knowledge Representation

### Short Answer Questions (2 Marks)

**1. State the difference between generate-and-test and best-first search.**
**Answer:** Generate-and-Test simply generates a potential solution randomly or systematically and tests if it matches the goal, lacking guidance (pure trial and error). Best-First Search uses a heuristic function to evaluate nodes and always expands the node that appears closest to the goal, making it an informed, directed search.

**2. Define Heuristic Function.**
**Answer:** A heuristic function h(n) is an evaluation function that estimates the cost (or distance) from a current node n to the goal node. It provides domain-specific knowledge to guide search algorithms to find solutions more efficiently than blind search.

**3. What is a local maximum in hill climbing?**
**Answer:** A local maximum is a state that is better than all of its neighboring states but is not the best possible state (global maximum) in the entire search space. The Hill Climbing algorithm gets stuck here because it only makes moves that improve the current state.

**4. Define 'Isa' relationship in knowledge representation.**
**Answer:** The 'Isa' (is-a) relationship is a hierarchical link used in semantic networks and frames to represent class inclusion or inheritance. E.g., "Dog *isa* Mammal" means a Dog inherits properties of a Mammal.

### Long Answer Questions (10/12 Marks)

**5. Explain the working of the A* search algorithm with a suitable example, and discuss how it ensures both optimality and completeness in heuristic search.**
**Answer:**
**Introduction:**
A* (A-Star) search is the most popular and optimal informed search algorithm. It uses a combination of path cost (like Uniform Cost Search) and heuristic evaluation (like Greedy Best-First Search) to find the shortest path to a goal state efficiently.

**Working Principle:**
A* calculates a function f(n) for each node n:
`f(n) = g(n) + h(n)`
Where:
- `g(n)` = the exact cost of the path from the starting node to node n.
- `h(n)` = the heuristic estimated cost from node n to the goal node.
- `f(n)` = the estimated total cost of the cheapest solution path passing through node n.

A* maintains an OPEN list (priority queue sorted by lowest f(n)) and a CLOSED list (nodes already evaluated). At each step, it expands the node with the lowest f(n) in the OPEN list.

**Ensuring Completeness and Optimality:**
- **Completeness:** A* is complete (it will always find a solution if one exists) provided the branching factor is finite and edge costs are strictly positive. It systematically explores all paths with total cost less than the optimal solution.
- **Optimality:** A* is optimal (finds the absolute shortest path) if the heuristic function h(n) is **admissible**. An admissible heuristic never overestimates the actual cost to reach the goal. Because it never overestimates, A* will not ignore a path that could potentially be shorter, ensuring the final path found is the true shortest path.

**6. Explain different variants of Hill climbing.**
**Answer:**
Hill Climbing is a local search algorithm that continuously moves in the direction of increasing elevation/value to find the peak of a mountain or best solution. 

**Variants of Hill Climbing:**
1. **Simple Hill Climbing:**
   - Evaluates neighbor nodes one at a time.
   - The first neighbor that has a higher value than the current state is immediately selected as the new current state.
   - *Pros:* Takes less computation per state.
   - *Cons:* Often finds suboptimal peaks since it doesn't look at all neighbors to pick the best one.

2. **Steepest-Ascent Hill Climbing:**
   - Evaluates *all* neighbor nodes of the current state.
   - Selects the neighbor that provides the maximum improvement (the steepest ascent).
   - *Pros:* More likely to move towards the global maximum compared to simple hill climbing.
   - *Cons:* Computationally more expensive per step, and can still get stuck in local maxima.

3. **Stochastic Hill Climbing:**
   - Selects a neighbor at random from the set of neighbors that improve the state (uphill moves).
   - The probability of selection can vary depending on the steepness of the uphill move.
   - *Pros:* Can sometimes escape local maxima better than steepest-ascent.

4. **Random-Restart Hill Climbing:**
   - Conducts a series of hill-climbing searches from randomly generated initial states until a goal is found.
   - *Pros:* Extremely effective at overcoming local maxima. If it gets stuck, it simply restarts from a new random location on the landscape. It is probabilistically complete.

**7. Discuss the importance of knowledge representation mappings in Artificial Intelligence. Evaluate how different types of mappings influence the accuracy and efficiency of reasoning processes in AI applications.**
**Answer:**
**Introduction:**
In AI, we deal with facts about the world. Knowledge representation (KR) involves representing these facts in a computational format so a program can reason with them. Mappings act as bridges between the real world and the internal AI representation.

**Types of Mappings:**
1. **Forward Mapping (World to Representation):** The process of mapping facts from the real world into an internal representational formalism (like Predicate Logic, Semantic Nets). 
2. **Backward Mapping (Representation to World):** The process of translating the conclusions drawn by the AI system's inference engine back into real-world facts or actions.

**Importance of Mappings:**
- **Fidelity:** The mapping must accurately reflect the real world. If the forward mapping is flawed, the AI's base knowledge is wrong.
- **Expressiveness vs. Tractability:** A highly detailed mapping (capturing every nuance) leads to high accuracy but low efficiency (computationally intractable). A simplistic mapping leads to high efficiency but low accuracy (misses crucial context).

**Influence on Accuracy and Efficiency:**
- **One-to-One Mappings:** Rare in complex AI. Highly accurate but often inefficient to encode every single real-world detail.
- **Abstraction/Simplification Mappings:** The real world is continuous and infinite; AI representations are discrete and finite. By mapping complex facts into simpler abstract symbols, efficiency skyrockets, but the AI might make inaccurate deductions if a critical detail was abstracted away.

---

## 📚 UNIT-III: Predicate Logic & Rules

### Short Answer Questions (2 Marks)

**1. Represent this "everyone likes mango" using predicate logic.**
**Answer:** `∀x : Person(x) → Likes(x, Mango)`

**2. What is unification?**
**Answer:** Unification is a process in logic programming and automated theorem proving that attempts to find a substitution of variables that makes two different logical terms identical. For example, unifying `Likes(John, x)` and `Likes(y, Mango)` results in substitution `{y/John, x/Mango}`.

### Long Answer Questions (10/12 Marks)

**3. Represent the following facts in predicate logic:**
(i) Rani likes Apple.
(ii) Rani is girl.
(iii) Every girl likes Apple.
(iv) Apple is fruit.
(v) Ramu eats apple he is still alive.
(vi) Sunil eats everything Ramu eats.
**Answer:**
(i) `Likes(Rani, Apple)`
(ii) `Girl(Rani)`
(iii) `∀x : Girl(x) → Likes(x, Apple)`
(iv) `Fruit(Apple)`
(v) `Eats(Ramu, Apple) ∧ Alive(Ramu)`
(vi) `∀x : Eats(Ramu, x) → Eats(Sunil, x)`

**4. Explain the step-by-step conversion of Predicate logic statements into Clause form using appropriate examples.**
**Answer:**
Clause form is a standardized format (Conjunctive Normal Form - CNF) used in automated theorem proving, particularly for Resolution. 

**Steps for Conversion:**
1. **Eliminate Implications:** Replace `P → Q` with `¬P ∨ Q`.
2. **Move Negation Inwards (Reduce Scope of Negation):** Apply De Morgan's laws so that negations only apply to individual predicates.
   *Example:* `¬(∀x : P(x))` becomes `∃x : ¬P(x)`
3. **Standardize Variables:** Rename variables so that each quantifier has a unique variable name.
4. **Skolemize (Eliminate Existential Quantifiers):** Replace existentially quantified variables with Skolem constants or Skolem functions.
   *Example:* `∃x : Dog(x)` becomes `Dog(D1)` (where D1 is a Skolem constant).
5. **Drop Universal Quantifiers:** Since all remaining variables are universally quantified, we can drop the ∀ symbols for brevity.
6. **Distribute OR over AND:** Convert to Conjunctive Normal Form by applying `(A ∧ B) ∨ C ≡ (A ∨ C) ∧ (B ∨ C)`.
7. **Flatten into Clauses:** Break the expression at each AND (∧) operator. Each resulting piece (a disjunction of literals) is a separate clause.
8. **Standardize Variables Apart in Clauses:** Rename variables again so no two clauses share the same variable names.

**5. Explain forward chaining and backward chaining.**
**Answer:**
Forward and Backward chaining are the two fundamental reasoning strategies used in inference engines (expert systems).

**Forward Chaining (Data-Driven Reasoning):**
- **Mechanism:** Starts with the available data/facts in the working memory and applies rules to extract more data until a goal is reached.
- **Process:** It looks for rules whose IF (condition) part matches the known facts. It fires those rules, adding their THEN (action) parts to the known facts. It repeats this until the goal is added to the facts or no more rules can fire.
- **Use Case:** Used when there is a lot of initial data and no specific goal hypothesis to start with. Examples: System configuration (XCON), monitoring systems, data processing.
- **Example:** Fact: "It is raining". Rule: "If it is raining, the grass is wet." Conclusion added: "Grass is wet."

**Backward Chaining (Goal-Driven Reasoning):**
- **Mechanism:** Starts with a goal (or hypothesis) and works backward to see if the available data supports that goal.
- **Process:** It finds rules whose THEN (action) part matches the goal. It then takes the IF (condition) part of those rules and makes them the new sub-goals. It repeats this until the sub-goals match the initial facts.
- **Use Case:** Used when there is a clear goal/hypothesis, and we need to verify it. Example: Medical diagnosis (MYCIN), where the goal is "Does the patient have disease X?", Prolog programming language.
- **Example:** Goal: "Is the grass wet?". The engine finds the rule "If it is raining, grass is wet." New sub-goal: "Is it raining?". It checks facts to find if it is raining.

---

## 📚 UNIT-IV: Reasoning & Game Playing

### Short Answer Questions (2 Marks)

**1. Explain the purpose of alpha-beta cut-offs in game playing.**
**Answer:** Alpha-Beta pruning is an optimization technique for the MinMax algorithm. Its purpose is to drastically decrease the number of nodes evaluated in the search tree by "cutting off" branches that cannot possibly influence the final decision, thereby allowing the AI to search deeper within the same time limits.

**2. What is a 2 ply game tree?**
**Answer:** A game tree where a "ply" refers to a single turn taken by a single player. A 2-ply game tree represents one move by Player 1 (Max) followed by one responding move by Player 2 (Min).

**3. What is non-monotonic reasoning?**
**Answer:** Non-monotonic reasoning is a type of reasoning in which the addition of new facts or information can retract or invalidate previously derived conclusions. It mimics human common-sense reasoning where we make assumptions that can later be proven wrong.

### Long Answer Questions (10/12 Marks)

**4. Explain the MinMax algorithm with a suitable example. How is it applied in two-player deterministic games?**
**Answer:**
**Introduction:**
MinMax is a decision-making algorithm used in artificial intelligence for two-player adversarial games (like Tic-Tac-Toe, Chess). It assumes that both players play optimally. The two players are typically named MAX and MIN.
- **MAX** tries to maximize the score/evaluation function.
- **MIN** tries to minimize the score/evaluation function.

**Working Principle:**
1. Generate the entire game tree down to the terminal nodes (or up to a depth limit).
2. Apply the utility/evaluation function to the terminal nodes to get their scores.
3. Propagate these scores up the tree:
   - At a **MAX node**, pick the maximum score among its children.
   - At a **MIN node**, pick the minimum score among its children.
4. When the values reach the root, the move that led to the maximum value is chosen by the MAX player.

**Example Application:**
Consider a simple 2-ply game tree:
```text
          MAX (Root)
         /          \
      MIN1          MIN2
     /    \        /    \
   T1(3) T2(5)   T3(2) T4(9)
```
- *Step 1:* Evaluate terminal nodes T1=3, T2=5, T3=2, T4=9.
- *Step 2:* At MIN1 node, MIN will choose the minimum of (3, 5). So, MIN1 = 3.
- *Step 3:* At MIN2 node, MIN will choose the minimum of (2, 9). So, MIN2 = 2.
- *Step 4:* At the root MAX node, MAX will choose the maximum of MIN1(3) and MIN2(2). MAX chooses 3.
- *Decision:* MAX makes the move leading to MIN1.

**5. What is reasoning? Explain non-monotonic reasoning in detail.**
**Answer:**
**What is Reasoning?**
Reasoning is the cognitive process of deriving logical conclusions and making predictions from available knowledge, facts, and beliefs. In AI, it's how an inference engine uses a knowledge base to deduce new information.

**Non-Monotonic Reasoning (NMR):**
In classical logic (Monotonic Reasoning), if a conclusion is derived from a set of facts, adding new facts will *never* invalidate that conclusion. Knowledge strictly grows.
In contrast, **Non-Monotonic Reasoning** handles incomplete and uncertain information. If new evidence is introduced, previously drawn conclusions can be retracted. The set of known truths can shrink.

**Why is it needed?**
Real-world environments are highly dynamic. AI systems must operate with default assumptions (Common Sense).
*Example:*
- Fact 1: Tweety is a bird.
- Rule: Birds generally can fly.
- Conclusion: Tweety can fly.
- *New Fact introduced later:* Tweety is a penguin.
- *Revised Conclusion:* Tweety cannot fly. (The old conclusion is retracted).

**Logics for Non-Monotonic Reasoning:**
1. **Default Logic:** Rules take the form `Prerequisite : Justification / Conclusion`. Example: `Bird(x) : Flies(x) / Flies(x)` (If x is a bird, and it's consistent to assume it flies, then conclude it flies).
2. **Circumscription:** A technique to formalize the closed-world assumption by minimizing the extensions of certain predicates.
3. **Truth Maintenance Systems (TMS):** AI systems use a TMS to keep track of dependencies. If a base assumption is found to be false, the TMS automatically identifies and retracts all conclusions derived from that assumption.

---

## 📚 UNIT-V: Planning & NLP

### Short Answer Questions (2 Marks)

**1. Define semantic analysis in Natural Language Processing (NLP).**
**Answer:** Semantic analysis is the process of extracting the exact dictionary meaning or the literal meaning from the text. It checks the text for meaningfulness, ensuring that the grammatical structures (from syntax analysis) actually make logical sense (e.g., rejecting sentences like "The apple ate the boy").

**2. What are major applications of NLP?**
**Answer:** Major applications include Machine Translation (Google Translate), Sentiment Analysis, Chatbots and Virtual Assistants (Siri, Alexa), Text Summarization, and Information Extraction.

**3. What is parsing?**
**Answer:** Parsing (or syntactic analysis) is the process of analyzing a string of symbols (words in a sentence) according to the rules of a formal grammar. It results in a parse tree that shows the structural relationship between the words.

### Long Answer Questions (10/12 Marks)

**4. Describe the architecture of a typical AI planning system. Illustrate your answer with the Blocks World problem as an example.**
**Answer:**
**Introduction to Planning:**
Planning in AI is the task of finding a sequence of actions that will transform an initial state into a goal state. 

**Architecture of a Typical AI Planning System:**
1. **Initial State Description:** The starting configuration of the environment.
2. **Goal State Description:** The desired final configuration.
3. **Set of Actions/Operators (Action Library):** The actions the AI can perform. Each action is defined using STRIPS-like representation:
   - *Preconditions:* What must be true before the action can be executed.
   - *Add List (Effects):* Facts that become true after the action.
   - *Delete List:* Facts that are no longer true after the action.
4. **Planner (Algorithm):** The core engine that searches through the space of possible actions (Forward planning, Backward planning, or Partial-order planning) to find a valid sequence.

**Illustration with Blocks World Problem:**
*Scenario:* There is a table and a set of blocks. A robot arm can pick up and move one block at a time.
*Predicates:* `On(A, B)`, `OnTable(A)`, `Clear(A)`, `ArmEmpty`, `Holding(A)`.

*Initial State:* `OnTable(A), OnTable(B), Clear(A), On(C, B), Clear(C), ArmEmpty`
*Goal State:* `On(A, B), On(B, C)`

*Action Definition Example - Unstack(A, B):*
- **Preconditions:** `On(A, B)`, `Clear(A)`, `ArmEmpty`
- **Delete List:** `On(A, B)`, `ArmEmpty`
- **Add List:** `Holding(A)`, `Clear(B)`

*Action Definition Example - PutDown(A):*
- **Preconditions:** `Holding(A)`
- **Delete List:** `Holding(A)`
- **Add List:** `OnTable(A)`, `Clear(A)`, `ArmEmpty`

The planner uses these operators to search for a sequence (e.g., `Unstack(C, B) -> PutDown(C) -> PickUp(B) -> Stack(B, C) -> PickUp(A) -> Stack(A, B)`) that achieves the goal state from the initial state without violating any preconditions.

**5. Explain the key levels involved in natural language understanding. How do syntax, semantics, discourse, and pragmatics collectively contribute to language interpretation?**
**Answer:**
Natural Language Understanding (NLU) is highly complex and is typically broken down into a pipeline of processing levels.

**1. Morphological (Lexical) Analysis:**
- **Function:** This is the most basic level. It involves breaking the text into individual words or tokens (tokenization) and analyzing the structure of words. It breaks words down into their root forms (morphemes).
- *Example:* The word "unhappiness" is broken into "un-" (prefix), "happy" (root), and "-ness" (suffix).

**2. Syntactic Analysis (Parsing):**
- **Function:** This level analyzes the sentence structure against the grammatical rules of the language. It verifies if the sentence is grammatically correct and generates a syntax/parse tree representing the relationships between words (Subject, Verb, Object).
- *Example:* "The boy ate the apple" is parsed into a Noun Phrase ("The boy") and a Verb Phrase ("ate the apple").

**3. Semantic Analysis:**
- **Function:** This level focuses on extracting the dictionary, literal meaning of the sentence. It resolves lexical ambiguities (Word Sense Disambiguation) and rejects grammatically correct but logically meaningless sentences.
- *Example:* The syntax analyzer accepts "Colorless green ideas sleep furiously", but the semantic analyzer rejects it because ideas cannot be green, nor can they sleep.

**4. Discourse Integration:**
- **Function:** The meaning of an individual sentence often depends on the sentences that precede it. This level resolves references (like pronouns) across multiple sentences.
- *Example:* "John wanted the book. **He** asked Mary for **it**." Discourse integration figures out that "He" refers to John and "it" refers to the book.

**5. Pragmatic Analysis:**
- **Function:** The highest level of interpretation. It involves understanding the real-world context and the intended intent of the speaker, which might differ from the literal meaning.
- *Example:* If someone says "Can you pass the salt?", the literal semantic meaning is a question about your physical ability. The pragmatic meaning is a request/command to actually pass the salt. 

**Conclusion:** Together, these levels form a pipeline. Morphology identifies words, Syntax structures them, Semantics gives them literal meaning, Discourse gives them context across sentences, and Pragmatics extracts the true intended human meaning.
