+++
title = 'What is a Matroid?'
date = 2024-05-15T21:24:35+02:00
author = "Tigran Arsenyan"
draft = false
tags = ["Math", "Combinatorial Optimization"]
comments = true
+++

Matroid is a structure $(E, F)$ where $E$ is a finite set and $F \subseteq 2^E$, and elements of $E$ are 'building' the set $F$, which has the following properties:

- **(A1):** $\empty \in F$
- **(A2):** If $X \subseteq Y$ and $Y \in F$ then $X \in F$
- **(A3):** Let $X, Y \in F$ and $|X| < |Y|$ then $\exists y \in Y \backslash X$ such that $X \cup \ \\{y\\} \in F$ 

If $M$ is a matroid, then $E$ is called the `ground set`, elements of $F$ `independent sets`

### Example
 - **Ground set $E$**: Finite set of n elements
 - **Independent sets $F$** All subsets of $E$ that contain no more than k ($0 \leq k \leq n$, $k$ an integer) elements.

 So let:
 - $E :=  \\{1, 2, 3, 4, 5, 6, 7\\}$.
 - $k = 3$
 - Then: $F = \\{A \subseteq E : |A| \leq 3\\}$


### Independent System
If you have $(E, F)$ such that **(A1)** and **(A2)** hold, then $(E, F)$ is called Independent system.

Now, you may rightfully ask, what is an example of Independent system which is not a Matroid?
> {{< collapse summary="**Answer:**" >}}
Let graph $G = (V, E)$ where $V$ is the set of vertices and $E$ is the set of edges, Let's take $(E, F)$ where $E$(Ground set) is $E(G)$ and each element of $F$ is a matching in $G$.
$(E, F)$ is an Independent system but not Matroid, because:
- **(A1)** $\empty \in F$
- **(A2)** Take matching $Y \in F$, then $\forall X \subseteq Y: X \in F$, because all subsets of $Y$ are also matchings in G
- **(A3)** Doesn't hold: Take G := $C_4$ and perfect matching $M_1$, and any one-edge matching $M_2$ of $C_4$ such that $M_1 \cap M_2 = \empty$, then take any edge from $M_1$ and add to $M_2$ it won't be a matching. Hence (A3) doesn't hold, and $(E, F)$ is an Independent system (A1 and A2 hold), but not a matroid.
{{</ collapse >}}
---

### Some practice with matroids
**Problem:** Let $(E, F)$ be a matroid, $E^\prime \subseteq E$ and $F^\prime = \\{ I \cap E^\prime | I \in F \\}$, prove that $(E^\prime, F^\prime)$ is also a matroid.

Think of a solution for 5 minutes.

> {{< collapse summary="**Answer:**" >}}
To prove $(E^\prime, F^\prime)$ is a matroid, we should prove that the 3 properties of the matroid hold: (A1, A2, A3):
- **A1:** Since $\empty \in F$, for $I := \empty$, $I \cap E^\prime = \empty$ hence  $\empty \in F^\prime$, so **A1** holds
- **A2:** We should show that $\forall X^\prime \in F^\prime$, all subsets of $X^\prime$ are also in $F^\prime$. Take $X^\prime \in F^\prime$, for some $I \in F$, $X^\prime = I \cap E^\prime$ and $I \cap E^\prime \in F$, hence $X^\prime \in F$ as well, this implies that all subsets of $X^\prime$ are also elements $F$(Because $(E, F)$ is a matroid), hence all subsets of $X^\prime$ are also elements of $F^\prime$
- **A3:** let's prove it by contradiction: Which means, for an $X,Y \in F^\prime$ s.t $|X| > |Y|$, $\forall x \in X \backslash Y | (Y \cup \\{x\\})\notin F^\prime$, from the proof of **A2** we know that for some $I_x \in F$ such that $X = I_x \cap E^\prime$, $(I_x \cap E^\prime) \in F$, similar for some $I_y$ and $Y$. This means that $|I_x \cap E^\prime| > |I_y \cap E^\prime|$, and property **A3** holds for them, but this is contradiction, because if there is $x \in ((I_x \cap E^\prime) \backslash (I_y \cap E^\prime))$ such that $((I_y \cap E^\prime) \cup \\{x\\} \in F)$, then $(I_y \cap E^\prime) \cup \\{x\\} \in F^\prime$ by definition of $F^\prime$. Hence proving **A3**
{{</ collapse >}}
---
### Why should you care?
Matroids give framework to prove the correctness of [greedy algorithms](https://en.wikipedia.org/wiki/Greedy_algorithm). If you want to maximize the total nonnegative weight of an independent set of a matroid, then you can use the greedy algorithm that considers elements in decreasing order of weight and adds an element whenever independence is preserved. Conversely if this algorithm solves the problem for every assignment of nonnegative weights on a finite independence system, then the underlying structure must be a matroid.

---
This was a quick intro to matroids, structures in combinatorial optimization which can be seen in our daily life (if you are wondering where, then you just should look deeper 😄)