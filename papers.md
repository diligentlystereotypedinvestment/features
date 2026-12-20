| Paper | What it means by a feature |
|---|---|
| *Adversarial Examples Are Not Bugs, They Are Features* (2019) | Any real-valued function of the input. ([arxiv.org][1]) |
| *Toy Models of Superposition* (2022) | A property that a sufficiently large network would reliably dedicate a neuron to representing, as a tentative working definition. ([transformer-circuits.pub][2]) |
| *Scaling Monosemanticity* (2024) | Both meaningful concepts and individual hidden units of a sparse autoencoder (SAE), depending on context. ([transformer-circuits.pub][3]) |
| *A is for Absorption* (2025) | A human-interpretable concept represented by the model, explicitly distinguished from an SAE latent. ([openreview.net][4]) |
| Toy Models of Superposition | 3 defns [5] |
| Alternating Gradient Flows | diff defns across mech interp and deep learning [6] |
| maybe? | https://arxiv.org/abs/2610.20139 |
| Paper | Definition of "feature" (explicit or implicit) | Property emphasized |
|---|---|---|
| Bengio, Courville & Vincent (2013), *Representation Learning: A Review* | Explicit: underlying explanatory factors of variation in the data. A good representation disentangles them. | Data |
| Locatello et al. (2019), *Challenging Common Assumptions in Disentanglement* | Accepts Bengio's definition, then shows the latent factors aren't identifiable without inductive biases (the identifiability problem the post raises). | Data (critique) |
| Ilyas et al. (2019), *Adversarial Examples Are Not Bugs, They Are Features* | Explicit and formal: a feature is any function from inputs to reals. "Useful" if correlated with the label, "robustly useful" if it stays correlated under perturbation. Semantic meaning is deliberately excluded. | Data / task |
| Mikolov et al. (2013), word2vec analogies | Implicit: a feature is a linear direction in embedding space that encodes a semantic relation. | Representation |
| Bau et al. (2017), *Network Dissection* | Implicit: a feature is a single unit, interpretable if its activation map aligns with a human-labeled concept. | Representation (neuron) |
| Olah et al. (2020), *Zoom In* | Explicit claim: features are the fundamental units of networks, correspond to directions, and can be rigorously studied. The working notion is semantic (curve detectors, dog-head detectors). | Representation + semantics |
| Elhage et al. (2022), *Toy Models of Superposition* | Explicit. Considers three candidates (arbitrary functions of the input; human-interpretable properties; properties a large enough network would give a dedicated neuron) and tentatively favors the third while admitting circularity. Inside the toy model, features are the sparse latent variables that generate the data. | Data (in the toy model) + representation |
| Olah (2023), *Distributed Representations: Composition & Superposition* (Transformer Circuits note) | Separates two reasons a representation is distributed: features composing combinatorially versus more features than dimensions (superposition). Treats features as the independent variables the representation encodes. | Representation |
| Bricken et al. (2023), *Towards Monosemanticity*; Templeton et al. (2024), *Scaling Monosemanticity* | Operational: a feature is what an SAE dictionary element captures, a sparse direction that reconstructs activations, validated afterwards by interpretability and steering. | Representation |
| Park, Choe & Veitch (2023; ICML 2024), *The Linear Representation Hypothesis and the Geometry of LLMs* | Formal. A concept is defined model-independently by counterfactual pairs (e.g., male-to-female word pairs). "Linear representation" is split into subspace, measurement (probing), and intervention (steering) senses, in both embedding and unembedding spaces. A "causal inner product," estimated by whitening with the unembedding covariance, makes causally separable concepts orthogonal and unifies probing with steering. | Data (counterfactuals) + representation + computation |
| Park et al. (2024; ICLR 2025), *The Geometry of Categorical and Hierarchical Concepts in LLMs* | Extends the same framework beyond binary concepts: categorical concepts are represented as polytopes, and hierarchically related concepts (e.g., animal vs. mammal-minus-animal) sit orthogonally. | Data (concept hierarchy) + representation |
| Olah (2024), *What is a Linear Representation? What is a Multidimensional Feature?* (Circuits Updates, July 2024) | Splits "linear" into (a) features are one-dimensional directions and (b) representations are mathematically linear: features compose by addition and intensity is encoded by magnitude. Argues (b) is the deep commitment. Multidimensional features are feature manifolds that still obey (b), with every feature having a magnitude dimension. | Representation (definitional) |
| Engels et al. (2024), *Not All Language Model Features Are Linear* | Explicitly broadens "feature" to irreducible multi-dimensional subspaces, such as circular representations of days of the week. Challenges one-feature-one-direction. | Representation (critique) |
| Csordás et al. (2024), *Recurrent Neural Networks Learn to Store and Generate Sequences using Non-Linear Representations* | Counterexample to the strong linear representation hypothesis: small gated RNNs encode token identity per position by magnitude ("onion" representations) rather than direction, so features can't be localized in distinct linear subspaces. | Representation (critique) |
| Geiger et al. (2021, 2023), causal abstraction / DAS | A feature is a variable in a high-level causal model, aligned to a subspace via interchange interventions. It counts only if intervening on it has the predicted downstream effect. | Computation |
| Marks et al. (2024), *Sparse Feature Circuits* | SAE latents, kept or discarded according to their causal effect on behavior. Representation-based units filtered by computational role. | Representation + computation |
| Gurnee et al. (2025), *When Models Manipulate Manifolds: The Geometry of a Counting Task* | Character-count features in Claude 3.5 Haiku are read two ways: as a family of discrete SAE features, or as a one-dimensional feature manifold in Olah's (2024) sense. Computation is described as geometric transformations of these manifolds. | Representation + computation |
| Michaud et al. (2023), *Quantization Model of Neural Scaling* | "Quanta": discrete computational modules or skills, learned in order of how often they're used in the data. | Computation + data + training |
| Lampinen, Chan & Hermann (2024), *Learned Feature Representations Are Biased by Complexity, Learning Order, Position, and More* | A feature is an abstract function of the input the model must compute. Shows that representation and computation dissociate: complexity, learning order, and prevalence barely change a feature's computational role but strongly bias how it is represented. | Separates representation from computation |
| Jacot et al. (2018), NTK; Chizat et al. (2019), *On Lazy Training* | Features are the tangent features or kernel at initialization. In the lazy regime they stay fixed. | Representation (defined by its absence over training) |
| Yang & Hu (2021), *Tensor Programs IV* | A feature is the whole hidden-layer activation vector. "Feature learning" means it moves by order-one per coordinate during training. | Representation (whole layer) + training |
| Ba et al. (2022); Damian, Lee & Soltanolkotabi (2022) | A feature is the low-dimensional relevant subspace of the target function (e.g., the index direction in a single-index model). Learning it means first-layer weights align with that subspace. | Data + training |
| Radhakrishnan et al. (2024, *Science*), Neural Feature Ansatz | Features are given by the matrix W^T W, which aligns with the average gradient outer product: the input directions the predictor is most sensitive to. | Computation (sensitivity) + training |
| Shai et al. (2024), *Transformers Represent Belief State Geometry in their Residual Stream* | A feature is a belief state about the hidden state of the data-generating HMM; the predicted geometry is probed in the residual stream and shown to emerge during training. | All four |
| Huh et al. (2024), *The Platonic Representation Hypothesis* | Implicit: features are a model-independent description of reality that different models converge on. | Data (universality) |
| Leask et al. (2025), *Sparse Autoencoders Do Not Find Canonical Units of Analysis* | Shows SAE features split and recombine as dictionary size changes, arguing against features being canonical (a position the post also takes). | Representation (critique) |

# ranked list

[2]: https://transformer-circuits.pub/2022/toy_model/index.html "Toy Models of Superposition"
[5]: https://transformer-circuits.pub/2022/toy_model/index.html
[13]: https://transformer-circuits.pub/2022/toy_model/index.html "Elhage et al. (2022), Toy Models of Superposition"
[6]: https://papers.nips.cc/paper_files/paper/2025/file/06cbd2e81dfbd3bb4cb0abce95b32584-Paper-Conference.pdf#page=19
[1]: https://arxiv.org/pdf/1905.02175 "Adversarial Examples Are Not Bugs, They Are Features"
[9]: https://arxiv.org/abs/1905.02175 "Ilyas et al. (2019), Adversarial Examples Are Not Bugs, They Are Features"
[27]: https://arxiv.org/abs/2405.05847 "Lampinen, Chan & Hermann (2024), Learned Feature Representations Are Biased by Complexity, Learning Order, Position, and More"
[12]: https://distill.pub/2020/circuits/zoom-in/ "Olah et al. (2020), Zoom In: An Introduction to Circuits"
[20]: https://arxiv.org/abs/2405.14860 "Engels et al. (2024), Not All Language Model Features Are Linear"
[19]: https://transformer-circuits.pub/2024/july-update/index.html#linear-representations "Olah (2024), What is a Linear Representation? What is a Multidimensional Feature?"
[15]: https://transformer-circuits.pub/2023/monosemantic-features/index.html "Bricken et al. (2023), Towards Monosemanticity: Decomposing Language Models With Dictionary Learning"
[3]: https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html "Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet"
[16]: https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html "Templeton et al. (2024), Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet"
[4]: https://openreview.net/pdf?id=Wzav8fesTL#page=9 "A is for Absorption: Studying Feature Splitting and Absorption in Sparse Autoencoders"
[24]: https://arxiv.org/abs/2403.19647 "Marks et al. (2024), Sparse Feature Circuits"
[30]: https://arxiv.org/abs/2011.14522 "Yang & Hu (2021), Tensor Programs IV: Feature Learning in Infinite-Width Neural Networks"
[17]: https://arxiv.org/abs/2311.03658 "Park, Choe & Veitch (2023), The Linear Representation Hypothesis and the Geometry of Large Language Models"
[18]: https://arxiv.org/abs/2406.01506 "Park et al. (2024), The Geometry of Categorical and Hierarchical Concepts in Large Language Models"
[36]: https://arxiv.org/abs/2502.04878 "Leask et al. (2025), Sparse Autoencoders Do Not Find Canonical Units of Analysis"
[14]: https://transformer-circuits.pub/2023/superposition-composition/index.html "Olah (2023), Distributed Representations: Composition & Superposition"
[34]: https://arxiv.org/abs/2405.15943 "Shai et al. (2024), Transformers Represent Belief State Geometry in their Residual Stream"
[7]: https://arxiv.org/abs/1206.5538 "Bengio, Courville & Vincent (2013), Representation Learning: A Review and New Perspectives"
[8]: https://arxiv.org/abs/1811.12359 "Locatello et al. (2019), Challenging Common Assumptions in the Unsupervised Learning of Disentangled Representations"
[11]: https://arxiv.org/abs/1704.05796 "Bau et al. (2017), Network Dissection: Quantifying Interpretability of Deep Visual Representations"
[22]: https://arxiv.org/abs/2106.02997 "Geiger et al. (2021), Causal Abstractions of Neural Networks"
[21]: https://arxiv.org/abs/2408.10920 "Csordás et al. (2024), Recurrent Neural Networks Learn to Store and Generate Sequences using Non-Linear Representations"
[25]: https://transformer-circuits.pub/2025/linebreaks/index.html "Gurnee et al. (2025), When Models Manipulate Manifolds: The Geometry of a Counting Task (arXiv: 2601.04480)"
[33]: https://www.science.org/doi/10.1126/science.adi5639 "Radhakrishnan et al. (2024), Mechanism for feature learning in neural networks and backpropagation-free machine learning models"
[28]: https://arxiv.org/abs/1806.07572 "Jacot, Gabriel & Hongler (2018), Neural Tangent Kernel"
[29]: https://arxiv.org/abs/1812.07956 "Chizat, Oyallon & Bach (2019), On Lazy Training in Differentiable Programming"
[23]: https://arxiv.org/abs/2303.02536 "Geiger et al. (2023), Finding Alignments Between Interpretable Causal Variables and Distributed Neural Representations (DAS)"
[32]: https://arxiv.org/abs/2206.15144 "Damian, Lee & Soltanolkotabi (2022), Neural Networks can Learn Representations with Gradient Descent"
[31]: https://arxiv.org/abs/2205.01445 "Ba et al. (2022), High-dimensional Asymptotics of Feature Learning: How One Gradient Step Improves the Representation"
[35]: https://arxiv.org/abs/2405.07987 "Huh et al. (2024), The Platonic Representation Hypothesis"
[10]: https://aclanthology.org/N13-1090/ "Mikolov, Yih & Zweig (2013), Linguistic Regularities in Continuous Space Word Representations"
[26]: https://arxiv.org/abs/2303.13506 "Michaud et al. (2023), The Quantization Model of Neural Scaling"

# original list

[1]: https://arxiv.org/pdf/1905.02175?utm_source=chatgpt.com "https://arxiv.org/pdf/1905.02175"
[2]: https://transformer-circuits.pub/2022/toy_model/index.html?utm_source=chatgpt.com "Toy Models of Superposition"
[3]: https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html?utm_source=chatgpt.com "Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet"
[4]: https://openreview.net/pdf?id=Wzav8fesTL&utm_source=chatgpt.com#page=9 "A is for Absorption: Studying Feature Splitting and"
[5]: https://transformer-circuits.pub/2022/toy_model/index.html
[6]: https://papers.nips.cc/paper_files/paper/2025/file/06cbd2e81dfbd3bb4cb0abce95b32584-Paper-Conference.pdf#page=19
[7]: https://arxiv.org/abs/1206.5538 "Bengio, Courville & Vincent (2013), Representation Learning: A Review and New Perspectives"
[8]: https://arxiv.org/abs/1811.12359 "Locatello et al. (2019), Challenging Common Assumptions in the Unsupervised Learning of Disentangled Representations"
[9]: https://arxiv.org/abs/1905.02175 "Ilyas et al. (2019), Adversarial Examples Are Not Bugs, They Are Features"
[10]: https://aclanthology.org/N13-1090/ "Mikolov, Yih & Zweig (2013), Linguistic Regularities in Continuous Space Word Representations"
[11]: https://arxiv.org/abs/1704.05796 "Bau et al. (2017), Network Dissection: Quantifying Interpretability of Deep Visual Representations"
[12]: https://distill.pub/2020/circuits/zoom-in/ "Olah et al. (2020), Zoom In: An Introduction to Circuits"
[13]: https://transformer-circuits.pub/2022/toy_model/index.html "Elhage et al. (2022), Toy Models of Superposition"
[14]: https://transformer-circuits.pub/2023/superposition-composition/index.html "Olah (2023), Distributed Representations: Composition & Superposition"
[15]: https://transformer-circuits.pub/2023/monosemantic-features/index.html "Bricken et al. (2023), Towards Monosemanticity: Decomposing Language Models With Dictionary Learning"
[16]: https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html "Templeton et al. (2024), Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet"
[17]: https://arxiv.org/abs/2311.03658 "Park, Choe & Veitch (2023), The Linear Representation Hypothesis and the Geometry of Large Language Models"
[18]: https://arxiv.org/abs/2406.01506 "Park et al. (2024), The Geometry of Categorical and Hierarchical Concepts in Large Language Models"
[19]: https://transformer-circuits.pub/2024/july-update/index.html#linear-representations "Olah (2024), What is a Linear Representation? What is a Multidimensional Feature?"
[20]: https://arxiv.org/abs/2405.14860 "Engels et al. (2024), Not All Language Model Features Are Linear"
[21]: https://arxiv.org/abs/2408.10920 "Csordás et al. (2024), Recurrent Neural Networks Learn to Store and Generate Sequences using Non-Linear Representations"
[22]: https://arxiv.org/abs/2106.02997 "Geiger et al. (2021), Causal Abstractions of Neural Networks"
[23]: https://arxiv.org/abs/2303.02536 "Geiger et al. (2023), Finding Alignments Between Interpretable Causal Variables and Distributed Neural Representations (DAS)"
[24]: https://arxiv.org/abs/2403.19647 "Marks et al. (2024), Sparse Feature Circuits"
[25]: https://transformer-circuits.pub/2025/linebreaks/index.html "Gurnee et al. (2025), When Models Manipulate Manifolds: The Geometry of a Counting Task (arXiv: 2601.04480)"
[26]: https://arxiv.org/abs/2303.13506 "Michaud et al. (2023), The Quantization Model of Neural Scaling"
[27]: https://arxiv.org/abs/2405.05847 "Lampinen, Chan & Hermann (2024), Learned Feature Representations Are Biased by Complexity, Learning Order, Position, and More"
[28]: https://arxiv.org/abs/1806.07572 "Jacot, Gabriel & Hongler (2018), Neural Tangent Kernel"
[29]: https://arxiv.org/abs/1812.07956 "Chizat, Oyallon & Bach (2019), On Lazy Training in Differentiable Programming"
[30]: https://arxiv.org/abs/2011.14522 "Yang & Hu (2021), Tensor Programs IV: Feature Learning in Infinite-Width Neural Networks"
[31]: https://arxiv.org/abs/2205.01445 "Ba et al. (2022), High-dimensional Asymptotics of Feature Learning: How One Gradient Step Improves the Representation"
[32]: https://arxiv.org/abs/2206.15144 "Damian, Lee & Soltanolkotabi (2022), Neural Networks can Learn Representations with Gradient Descent"
[33]: https://www.science.org/doi/10.1126/science.adi5639 "Radhakrishnan et al. (2024), Mechanism for feature learning in neural networks and backpropagation-free machine learning models"
[34]: https://arxiv.org/abs/2405.15943 "Shai et al. (2024), Transformers Represent Belief State Geometry in their Residual Stream"
[35]: https://arxiv.org/abs/2405.07987 "Huh et al. (2024), The Platonic Representation Hypothesis"
[36]: https://arxiv.org/abs/2502.04878 "Leask et al. (2025), Sparse Autoencoders Do Not Find Canonical Units of Analysis"
