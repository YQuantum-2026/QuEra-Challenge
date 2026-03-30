# QuEra x Yale YQuantum Challenge

# Can a 1-Qubit Gate Be Harder Than a 2-Qubit Gate?

## Summary

On paper, a single-qubit gate looks easy to implement when compared to a two-qubit gate. 
In this challenge you will investigate when and why this intuition breaks down in practice.

Your team will study the family of single-qubit rotations

$$
R_z(\pi/2^k),
$$

and build a technical case around a surprising claim:

> A single-qubit gate can be harder to implement than a two-qubit gate.

This should help Hamlet regain his sanity.


Your final submission will be a **short technical write-up supported by code, figures, and simulations** (you can learn more about the specific deliverables in the [README](README.md) file). 
The strongest write-ups will make creative choices about how to introduce the topic, what examples to emphasize, and how to guide the reader toward the current frontier of quantum computing research.

Below we give a path for you to follow and learn more about the statement, while gathering evidence (in the form of code and visualizations) for your argument.

Following our suggested path, you will explore:

- QuEra’s open-source tools for building and simulating circuits,
- the standard Clifford+$T$ universal gate set,
- settings in which the $T$ gate is not directly available on the data qubit,
- and how the story changes when moving from one physical qubit to one logical qubit.

If you take on the **Bonus Challenge**, you will also connect your conclusions to QuEra’s recent results on the **transversal STAR architecture**.

### Note on tools

For creating circuits and simulating them, we ask that you use the tools from QuEra’s Bloqade ecosystem:

- **Squin** for building circuits
- **PyQrack** for simulating small circuits
- **Tsim** (optional) for simulating larger, mostly-Clifford circuits

For plotting data and visualizing state evolution, circuit structure, or gate action, you may use any tools you prefer.

---

# Suggested path


## Part 1 — Learn the language of Clifford+$T$

Learn how to build and simulate simple circuits using **Bloqade Squin** and **Bloqade PyQrack**.

Build a few small one-qubit and two-qubit examples. Confirm that you understand how $H$, $S$, $T$, and $CNOT$ act on simple input states. 
Use this part to get comfortable creating, simulating, and visualizing Clifford+$T$ circuits.

**Goal:** Build intuition for Clifford+$T$ circuits and the simulation workflow.

---

## Part 2 — Synthesize the rotation family

Focus on the family

$$
R_z(\pi/2^n), \qquad n \in \{0,1,2,3,4,5\}.
$$

How can we implement these $Z$-rotations using only Clifford+$T$? 
Try synthesizing these rotations as well as you can using only our chosen gate set one qubit (yes, only 1 qubit). 
Some implementations may be exact while others may involve approximations, that is okay. 
It is up to you to explore different synthesis strategies and compare the circuits you find. 

We suggest spending time on finding ways to visualize how your approximations act on different initial states, and reflecting on what you tried, how you judged quality, and what changed as the target angle became smaller.

**Goal:** Explore how small $Z$-rotations can be built from Clifford+$T$ and explain the synthesis strategies you explored.

> ## Distance metric
> When comparing a target gate $U$ to an implementation $V$, use the following global-phase-invariant distance:
> $$
d(U,V)=\sqrt{1-\frac{|\mathrm{Tr}(U^\dagger V)|}{2}}.
$$
> Interpretation:
>- $d=0$ means exact agreement up to global phase,
>- larger $d$ means a worse approximation.
---

## Part 3 — Non-Clifford gates are expensive

How would you approximate the family of rotations above if I now suddenly told you that $T$ gates can no longer be applied to your qubit? 
If you spent enough time thinking about part 1, the correct answer should be somewhere in the realm of "not good." 
Unfortunately, this is what often happens in reality (you will learn more about why this happens in the next part). 
It is up to you to find and implement a protocol to "inject" the effect of $T$ gates onto the main qubit.

To counteract this not-good news, you will now have access to auxiliary qubits on which you will be allowed to apply $T$ gates. 
You will now also be able to apply $CNOT$ gates using your main qubit as either target or control, as well as across auxiliary qubits.
Other than that, it should be just $S$ or $H$ gates.
We want you to approximate the rotations on your main qubit and benchmark them using the previous distance metric, working within the bounds of the simulators (i.e. if the circuit cannot be simulated the approximation does not count). 

Track the new costs that appear: ancilla count, two-qubit gate count, circuit depth, repeated trials, feed-forward, or any other relevant overhead.

**Goal:** Rebuild the same one-qubit rotation story in a setting where $T$ gates (the non-Clifford gate in the Clifford+$T$ set) must be supplied indirectly.

---

## Part 4 — Move from one physical qubit to one logical qubit

![image](assets/steane_code_construction.png)
Figure taken from *"Logical quantum processor based on reconfigurable atom arrays"* by *Bluvstein et al.*

Research the $[[7,1,3]]$ Steane code and learn about which gates in the Clifford+$T$ are "transversal" in this code. 
Construct a kernel that implements the $[[7,1,3]]$ code in Squin and use it to represent one logical qubit. 
Then, keeping in mind which gates in the Clifford+$T$ set are transversal and which ones are not, explore how to apply the same family of target rotations on this one logical qubit. 
This will require careful circuit design, smart synthesis, and some form of injecting $T$-gates (but now onto a logical qubit).

Like in Part 3, benchmark your approximations, track the new costs that appear, and reflect on the overhead that moving from one physical qubit to one logical qubits creates.

**Goal:** Show how the challenge changes when one physical qubit becomes one logical qubit.

---

## Bonus Challenge — QuEra gates and STAR
![image](assets/rus.png)
Figure taken from *"Partially Fault-Tolerant Quantum Computing Architecture with Error-Corrected Clifford Gates and Space-Time Efficient Analog Rotations"* by *Akahoshi et al.*

As a bonus, explore how the challenge changes when the physical gate set is replaced by QuEra’s $PhasedXZ+CZ$ gate set.

Study how this native gate language differs from Clifford+$T$, and how QuEra’s recent results on **transversal STAR** suggest a new path toward useful algorithms. 

Construct a QFT example on logical qubits and estimate how circuit depth would differ for an implementation using the Clifford+$T$ set versus the $PhasedXZ+CZ$ set with a transversal STAR architecture.

Some papers you might 

**Goal:** Connect your findings to QuEra’s native gate set and to the promise of STAR for useful algorithms.

