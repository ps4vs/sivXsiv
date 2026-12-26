---
title: PAC Framework
tags:
date: "{{date}}"
---
Notes on PAC!!!

The framework I am using currently
1. Interact with ChatGPT to generate a Concept Tree
2. Search for a cheat sheet on the topic to get broad view of what is present
3. Learn the concept tree properly using ChatGPT
4. Watch introductory videos or do deep dive.
### Core Theorem

![[Pasted image 20251003223927.png]]
### Concept Tree
```
PAC Framework
│
├── 1. Setup
│   ├── Instance space (X): all possible inputs
│   ├── Concept class (C): true functions labeling data
│   ├── Hypothesis class (H): learner’s possible outputs
│   ├── Distribution (D): unknown data-generating distribution
│   └── Target concept (c ∈ C): the ground-truth function
│
├── 2. Learner
│   ├── Input: training samples (x, c(x)) ~ D
│   ├── Output: hypothesis h ∈ H
│   └── Goal: h ≈ c (low error on D)
│
├── 3. Error
│   ├── True error: err_D(h) = P[h(x) ≠ c(x)]
│   ├── Approximation: ≤ ε (accuracy requirement)
│   └── Confidence: ≥ 1 − δ (probability requirement)
│
├── 4. PAC Learnability
│   ├── Probably = success with prob ≥ 1 − δ
│   ├── Approximately = error ≤ ε
│   ├── Correct = hypothesis generalizes to D
│   └── Efficient = samples/time polynomial in (1/ε, 1/δ, n)
│
├── 5. Sample Complexity
│   ├── Finite H: O((1/ε)(log|H| + log(1/δ)))
│   ├── Infinite H: use VC Dimension
│   └── VCdim(H): capacity measure of H
│
├── 6. Variants
│   ├── Realizable PAC (assume target c ∈ H)
│   ├── Agnostic PAC (allow noise / imperfect H)
│   └── Proper vs Improper learning (h ∈ H vs outside H)
│
└── 7. Applications
    ├── Classical ML: decision trees, linear separators, SVMs
    ├── Deep learning: generalization bounds via VCdim/Rademacher
    ├── Boosting: proving weak→strong learnability
    └── Theory: hardness results (not all classes PAC-learnable)

```

### Example Setting

	you have 3 images A, B, C and corresponding true labels (cat, dog, cat), 
	and,
	you need to classify cat vs dog


Instance space is {image-A, image-B, image-C}
Concept class is {000, 001, ..., 111}, set all possible labelling which nature could have done, think in terms of functions
Hypothesis class is set of possible functions our learner can choose from
Distribution tells us with what probability each instance is generated in nature. (this is fixed, and stationary)
Target concept is the true labelling function the nature is using.



