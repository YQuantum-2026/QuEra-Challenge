# YQuantum 2026 - QuEra Challenge

> "To T or not to T, that is the question." — *Hamlet, Prince of Denmark*

## Prologue: An Apparition in New Haven

Late last night, after arriving in New Haven, Hamlet, Prince of Denmark, wandered alone through Yale’s neo-gothic courtyards.  
He had come all the way from Denmark to YQuantum, eager to join a team and learn more about the current state of quantum computing research.

The air was cold.  
The stone walls were silent.  
Somewhere in the distance, a clock struck midnight.  
Then Hamlet saw him.

A pale figure emerged between the arches, dressed not in armor but with the unmistakable bearing of an old physicist deep in thought.  
The apparition looked at Hamlet with grave patience.  
It was the ghost of **Niels Bohr**, Denmark’s 1922 Nobel laureate in physics.

Hamlet, having once before been visited by the ghost of a great Danish man, was perhaps less startled than one encountering such a thing for the first time.

![image](assets/bohr_and_hamlet.png)

But then the ghost spoke and chills went down Hamlet's spine:

> *“List, list, O list.  
> If thou wouldst know the present state of quantum computing, mark me well:  
> a single-qubit gate can be harder to implement than a two-qubit gate.”*

“A one-qubit gate is smaller. Simpler. Surely it should be easier,” thought Hamlet.  
But before he could reply, the ghost of Bohr began to fade, whispering only:

> *“Think logical qubits. Remember me.”*

By morning, Hamlet had almost resolved to put on an **antic disposition** and wander the event in search of anyone who could explain the matter.  
Instead, the QuEra team intercepted him and offered him a better plan: the QuEra Challenge.

![image](assets/hamlet_and_quera.png)

Now he needs your help.

Using code, visualizations, and a technical write-up, your team will help Hamlet work through a genuine quantum mystery: why a seemingly simple one-qubit operation can become unexpectedly difficult to implement, especially once gate synthesis, error correction, and architecture constraints are considered in the picture.

If all goes well, Hamlet will leave with a clearer answer and your team will leave with a sharper understanding of some of the key open challenges in quantum computing.

---

## Contents
This repo contains everything you need to get going. Mainly:

- [`challenge.md`](challenge.md) contains the formal challenge statement, with directions and guidelines
- Inside the `assets` folder you'll find
  - tutorials explaining how to get started with QuEra's python quantum toolkit Bloqade
- [`pyproject.toml`](pyproject.toml) is a configuration file from which you can easily recover all packages needed for the challenge, in their correct version
  

### Coding Infrastructure

This challenge will get you started with basic knowledge to use QuEra's upcoming gate-based, error-correction-focused, hardware. For so, you will be operating on our SDK [Bloqade](https://bloqade.quera.com/latest/digital/). 

To get the minimal packages installed all you have to do is make use of [`pyproject.toml`](pyproject.toml) as follows:


### Setup (Python + `uv`)

**1) Install `uv`**
- **macOS / Linux:**
  ```bash
  curl -LsSf https://astral.sh/uv/install.sh | sh

* **Windows (PowerShell):**
  ```powershell
  irm https://astral.sh/uv/install.ps1 | iex
  ```

Verify:
```bash
uv --version
```

**2) Install dependencies from the provided TOML**

From the project folder (where the TOML lives):

```bash
# create and sync virtual environment according to toml
uv sync
# activate it
source .venv/bin/activate    # macOS/Linux
# .venv\Scripts\activate     # Windows (PowerShell)
```

With the above, you can just create python scripts and notebooks for your solution and run from the same folder where your new environment is. You will have the minimal infrastructure with which we can guarantee you can create meaningful solutions to the challenge! Still, you are welcome to bring other packages and software of your interest, if they can help you with your unique solutions! 

---
## Submission and final deliverables
To submit:
1. Fork the challenge repository
2. Push your changes to your fork
3. Open a pull request from your fork against the original repo

We will judge based on the latest commit we find in the pull request before the end of the competition (disregarding commits that were pushed after the end of the competition).

Your pull request should contain:

1. **A technical write-up** that explains, with plots, code examples and/or visualizations, when and why the statement above is true. The five parts below (with the fifth being a bonus) are a suggested path for building the understanding and gathering the material you will need to create an effective write-up. Your final write-up does not need to follow the order, but it should engage with the main ideas from each part (except for part 5 which is optional). You should assume the reader is already familiar with Bloqade so you should not explain what Squin, PyQrack, and other Bloqade tools are or how to use them.
2. **Supporting code and figures** used to build your argument. All the code that is mentioned or used in the write-up should be in one file (it can be a notebook or a script) and we should be able to run it. Make sure that all dependencies are documented in the `pyproject.toml` file and that you use `uv` to manage your Python environments. 
3. **A presentation** that you will deliver at the end of the competition, where you share with us what you learned and the results you found. We encourage to explain, to the best of your understanding, why this topic is important for the future of quantum computing.

Make sure all your files are on your pull request on time!

### Note on AI use
We will expect your team to be able to answer basic questions on whatever appears in your write-up and presentation.
As long as you can fulfill that expectation, you are welcome to use AI in any way you like. 
If you use AI tools, we just ask that you add a very brief section (just a few sentences) at the end of your write-up explaining what tools you have used and for what.

---
## Judging criteria
Remember that this is a **1-qubit challenge**.
A strong technical write-up should make a clear and engaging argument on why applying single-qubit gates can be surprisingly complicated.
The strongest submission will likely:

- Introduce the topic in a creative way
- Use visualizations to build intuition
- Explain what strategies were explored and why. How did you reason about what you discovered and what did you consider to be "better"?
- Connect the different parts into a coherent story
- Leave Hamlet (the reader) with a sharper sense of what is the current status of quantum computing research

For the code and presentation we will reward:

- Correctness. Does your code and the methods you used make sense in this context?
- Clarity (remember all the key code supporting the write-up should be in one file). Can we easily understand and run the key portions of your code?
- How far did you push the gate synthesis and the simulation methods? How did you navigate the different trade-offs presented in the challenge.
- Quality of visualizations and comparisons. How did you use your technical skills to visualize/compare different approaches.