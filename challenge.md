# Can a 1-Qubit Gate Be Harder Than a 2-Qubit Gate?

## Summary

On paper, a 1-qubit gate looks easy to implement when compared to a 2-qubit gate.
In this challenge you will investigate when and why this intuition breaks down in practice.

Your team will study the family of 1-qubit rotations

$$
R_z(\pi/2^k),
$$

and build a technical case around a surprising claim (for the uninitiated!):

> A 1-qubit gate can be harder to implement than a 2-qubit gate.

Your final submission will be a **short technical write-up supported by code, figures, and simulations** (you can learn more about the specific deliverables in the [README](https://www.notion.so/README.md) file).
The strongest write-ups will make creative choices about how to introduce the topic, what examples to emphasize, and how to guide the reader toward the current frontier of quantum computing research.

Below we give a path for you to follow and learn more about the statement, while gathering evidence (in the form of code and visualizations) for your argument.

Following our suggested path, you will explore:

- QuEra’s open-source tools for building and simulating circuits,
- the standard Clifford+$T$ universal gate set,
- settings in which the $T$ gate is not directly available on the data qubit,
- how the story changes when moving from one physical qubit to one logical qubit.
- QuEra’s recent results on the **transversal STAR architecture**.

### Note on tools

For creating circuits and simulating them, we ask that you use the tools from QuEra’s Bloqade ecosystem:

- **Squin** for building circuits
- **PyQrack** for simulating small circuits
- **Tsim** for simulating larger, mostly-Clifford circuits
- **Cirq** (optional) for adding noise models and creating noisy circuits

For plotting data and visualizing state evolution, circuit structure, or gate action, you may use any tools you prefer.

---

# Suggested path

## Section 1 — Learn the language of Clifford+ $T$

Learn how to build and simulate simple circuits using **Bloqade Squin** and **Bloqade PyQrack**.

Build a few small 1-qubit and 2-qubit examples. Confirm that you understand how $H, S, T,$ and $CNOT$ act on simple input states.
Use this part to get comfortable creating, simulating, and visualizing circuits constructed from the Clifford+$T := \{H, S, CNOT, T\}$ gateset.

**Goal:** Build intuition for Clifford+T circuits and the simulation workflow.

---

## Section 2 — Synthesize the rotation family

Focus on the family

$$
R_z(\pi/2^n), \qquad n \in \{0,1,2,3,4,5\}.
$$

How can we implement these “dyadic” $Z$-rotations using only Clifford+$T$?

Try synthesizing these rotations as well as you can using only our chosen gate set for one qubit (yes, only 1 qubit), and different values of $k$. Some implementations may be exact while others may involve approximations, that is okay. It is up to you to explore different synthesis strategies and compare the circuits you find.

We suggest spending time on finding ways to visualize how your approximations act on different initial states, and reflecting on what you tried, how you judged quality, and what changed as the target angle became smaller.

**Goal:** Explore how small $Z$-rotations can be built from Clifford+ $T$ and explain the synthesis strategies you explored.

> **Distance metric**
>
> When comparing a target gate $U$ to an implementation $V$, use the following global-phase-invariant distance:
> 
> $$
> d(U,V)=\sqrt{1-\frac{|\mathrm{Tr}(U^\dagger V)|}{2}}.
> $$
>  
> Interpretation:
> 
> - $d=0$ means exact agreement up to global phase,
> - larger $d$ means a worse approximation.

---

## Section 3 — Non-Clifford gates are expensive

How would you approximate the family of rotations above if I now suddenly told you that $T$ gates can no longer be applied to your qubit? If you spent enough time thinking about part 1, the correct answer should be somewhere in the realm of "not good." Unfortunately, this is what often happens in reality (you will learn more about why this happens in the next part). It is up to you to find and implement a protocol to "inject" the effect of $T$ gates onto the main qubit.

To counteract this not-good news, you will now have access to auxiliary qubits on which you will be allowed to apply $T$ gates. You will now also be able to apply $CNOT$ gates using your main qubit as either target or control, as well as across auxiliary qubits. Other than that, it should be just $S$ or $H$ gates on your main qubit. We want you to approximate the rotations on your main qubit and benchmark them using the previous distance metric, working within the bounds of the simulators (i.e. if the circuit cannot be simulated the approximation does not count).

Track the new costs that appear: ancilla count, 2-qubit gate count, circuit depth, repeated trials, feed-forward, or any other relevant overhead.

**Goal:** Rebuild the same 1-qubit rotations in a setting where gates (the non-Clifford gate in the Clifford+ $T$ set) must be supplied indirectly.

---

## Section 4 — Move from one physical qubit to one logical qubit

![steane_code_construction.png](./assets/steane_code_construction.png)

Figure taken from *"Logical quantum processor based on reconfigurable atom arrays"* by *Bluvstein et al.*

Research the $[[7, 1, 3]]$
 Steane code and learn about which gates in the Clifford+ $T$ are "transversal" in this code. Then, construct a kernel that implements the $[[7, 1, 3]]$
 code (note, the circuit above encodes the $|0\rangle$ state) in Squin and use it to represent one logical qubit.

Keeping in mind which gates in the Clifford+ $T$ set are transversal and which ones are not, explore how to apply the same family of target rotations on this one logical qubit. This will require careful circuit design, smart synthesis, and some form of injecting  $T$-gates (but now onto a logical qubit).

Like in Part 3, benchmark your approximations, track the new costs that appear, and reflect on the overhead that moving from one physical qubit to one logical qubits creates. You can also explore the transition from one physical qubit to one logical qubit in a noisy setting (the tutorial we shared should help you think about how to add noise).

**Goal:** Show how the challenge changes when one physical qubit becomes one logical qubit (optionally with noise).

---

## Section 5 — QuEra gates and STAR

Now, for the last step, explore how the challenge changes when the physical gate set is set to QuEra’s $\{PhasedXZ, CZ\}$ gate set. 

#### Sub-section A

![rus.png](./assets/rus.png)

Figure taken from *"Partially Fault-Tolerant Quantum Computing Architecture with Error-Corrected Clifford Gates and Space-Time Efficient Analog Rotations"* by *Akahoshi et al.*

Assume that you are still working with a single logical qubit, using the Steane code encoding, but now explore how to synthesize the $R_z(\pi/2^n)$ logical rotations from the new $\{PhasedXZ,CZ\}$ gate set. You can also assume that the **transversal STAR architecture** described in QuEra’s recent paper is available to you. This architecture should allow you to inject small-angle rotations, which in turn should make the synthesis easier.

#### Sub-Section B

We will finally scale to more qubits! Using everything you have done, construct a QFT circuit factory on logical qubits (using a closure to control circuit size) and estimate how circuit depth and fidelity differs across different number of qubits for an implementation using the $\{PhasedXZ,CZ\}$ gateset and the **transversal STAR architecture** versus one that only uses the $\{H, S, CNOT, T\}$ set and no STAR.

**Goal:** Connect your findings to QuEra’s native gate set and to the promise of STAR for useful algorithms.

## Papers

Some papers you might find useful throughout the challenge are:

1. *“Quantum Computing, Universal Gate Sets”* https://www.scottaaronson.com/qclec/16.pdf
2. *“The Solovay-Kitaev Algorithm”* https://arxiv.org/pdf/quant-ph/0505030
2. *“Optimal ancilla-free Clifford+T approximation of z-rotations”* https://arxiv.org/abs/1403.2975
3. *“Efficient synthesis of universal Repeat-Until-Success circuits”* https://arxiv.org/abs/1404.5320
4. *“Partially Fault-tolerant Quantum Computing Architecture with Error-corrected
Cliﬀord Gates and Space-time Eﬃcient Analog Rotations”* https://arxiv.org/pdf/2303.13181
5. *“Practical quantum advantage on partially fault-tolerant quantum computer”* https://arxiv.org/pdf/2408.14848
6. *“Transversal STAR architecture for megaquop-scale quantum simulation
with neutral atoms”* https://arxiv.org/pdf/2509.18294
---