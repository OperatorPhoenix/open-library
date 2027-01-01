# External Literature and Prior-Art Review (`P01` to `P10` and `P04A` to `P07C`)

Every manuscript in this library now carries its own self-contained `References` section at the end of the paper and PDF, and the complete unified bibliography (including BibTeX citation templates and module-level formalization sources) lives in [`../../REFERENCES.md`](../../REFERENCES.md).

This companion note summarizes what is classical or contemporary prior art in each domain and where the machine-checked proofs and counterexamples in this collection draw new boundaries.

## 1. Divisive Normalization, Coupled Networks, Causal Emergence, and Developmental Steering

Foundational neuroscience, Markov lumpability, coupled-cell symmetry, multi-scale causal emergence, and brain-like steering vs. learning architectures engaged in `P01`, `P06`, `P08`, `P09`, and `P10`.

- Steven J. Byrnes (2022). *Intro to Brain-Like-AGI Safety*. LessWrong and AI Alignment Forum sequence (2022); archived on OSF Preprints, v4 (2026). `DOI: 10.31219/osf.io/fe36n_v4`. Cited in `P09`.
- Matteo Carandini, & David J. Heeger (2012). *Normalization as a canonical neural computation*. Nature Reviews Neuroscience, 13, 51-62 (published online Nov 2011; print issue Jan 2012). `DOI: 10.1038/nrn3136`. Cited in `P01`, `P06`, `P07`, `P07C`, `P08`, `P09`, `P10`.
- Martin Golubitsky, & Ian Stewart (2005). *Synchrony versus Symmetry in Coupled Cells*. In EQUADIFF 2003: Proceedings of the International Conference on Differential Equations, World Scientific, pp. 13-24. `DOI: 10.1142/9789812702067_0002`. Cited in `P01`, `P06`, `P08`, `P09`, `P10`.
- Erik P. Hoel, Larissa Albantakis, & Giulio Tononi (2013). *Quantifying causal emergence shows that macro can beat micro*. Proceedings of the National Academy of Sciences (PNAS), 110(49), 19790-19795. `DOI: 10.1073/pnas.1314922110`. Cited in `P01`, `P06`, `P08`, `P09`, `P10`.
- Erik Hoel (2025). *Causal Emergence 2.0: Quantifying emergent complexity*. arXiv preprint (DOI: 10.48550/arXiv.2503.13395). `arXiv:2503.13395`. Cited in `P01`, `P03`, `P06`, `P08`, `P09`, `P10`.
- John G. Kemeny, & J. Laurie Snell (1960). *Finite Markov Chains*. D. Van Nostrand (1960); reprinted Springer-Verlag, Undergraduate Texts in Mathematics (1976), Ch. 6 Sec. 6.3. `ISBN: 978-0-387-90192-3 (ISBN-10: 0-387-90192-2)`. Cited in `P01`, `P08`, `P09`.

## 2. Universality, Clockless Silicon, Algorithms, Coding, and Distributed Consensus

Counter-machine and cellular-automaton universality, asynchronous QDI circuits, symbolic BDD/CEGAR verification, classical network/coding algorithms, causal interventions, and Byzantine fault tolerance engaged in `P01`, `P02`, `P06`, `P08`, `P09`, and `P10`.

- Randal E. Bryant (1986). *Graph-Based Algorithms for Boolean Function Manipulation*. IEEE Transactions on Computers, C-35(8), 677-691. `DOI: 10.1109/TC.1986.1676819`. Cited in `P02`.
- Miguel Castro, & Barbara Liskov (1999). *Practical Byzantine Fault Tolerance*. Proceedings of the 3rd USENIX Symposium on Operating Systems Design and Implementation (OSDI '99), pp. 173-186. `DOI: 10.5555/296806.296824`. Cited in `P01`, `P02`, `P06`, `P10`.
- Miguel Castro, & Barbara Liskov (2002). *Practical Byzantine Fault Tolerance and Proactive Recovery*. ACM Transactions on Computer Systems (TOCS), 20(4), 398-461. `DOI: 10.1145/571637.571640`. Cited in `P01`, `P02`, `P06`, `P10`.
- Edmund M. Clarke, Orna Grumberg, Somesh Jha, Yuan Lu, & Helmut Veith (2000). *Counterexample-Guided Abstraction Refinement*. Computer Aided Verification (CAV 2000), LNCS 1855, pp. 154-169. `DOI: 10.1007/10722167_15`. Cited in `P02`.
- Matthew Cook (2004). *Universality in Elementary Cellular Automata*. Complex Systems, 15(1), 1-40. `DOI: 10.25088/ComplexSystems.15.1.1`. Cited in `P01`, `P08`.
- L. R. Ford, Jr., & D. R. Fulkerson (1956). *Maximal Flow Through a Network*. Canadian Journal of Mathematics, 8, 399-404. `DOI: 10.4153/CJM-1956-045-5`. Cited in `P02`.
- David Gale, & Lloyd S. Shapley (1962). *College Admissions and the Stability of Marriage*. The American Mathematical Monthly, 69(1), 9-15. `DOI: 10.1080/00029890.1962.11989827`. Cited in `P02`.
- Richard W. Hamming (1950). *Error Detecting and Error Correcting Codes*. Bell System Technical Journal, 29(2), 147-160. `DOI: 10.1002/j.1538-7305.1950.tb00463.x`. Cited in `P02`.
- Leslie Lamport, Robert Shostak, & Marshall Pease (1982). *The Byzantine Generals Problem*. ACM Transactions on Programming Languages and Systems (TOPLAS), 4(3), 382-401. `DOI: 10.1145/357172.357176`. Cited in `P01`, `P02`, `P06`, `P10`.
- Rolf Landauer (1961). *Irreversibility and Heat Generation in the Computing Process*. IBM Journal of Research and Development, 5(3), 183-191. `DOI: 10.1147/rd.53.0183`. Cited in `P02`.
- Alain J. Martin (1990). *The Limitations to Delay-Insensitivity in Asynchronous Circuits*. In W. J. Dally (Ed.), Advanced Research in VLSI (6th MIT Conference), MIT Press, pp. 263-278. `Proceedings chapter (MIT Press, 1990)`. Cited in `P02`.
- Marvin L. Minsky (1961). *Recursive Unsolvability of Post's Problem of "Tag" and Other Topics in Theory of Turing Machines*. Annals of Mathematics, Second Series, 74(3), 437-455. `DOI: 10.2307/1970290`. Cited in `P01`, `P08`.
- Judea Pearl (2009). *Causality: Models, Reasoning, and Inference (2nd ed.)*. Cambridge University Press. `DOI: 10.1017/CBO9780511803161`. Cited in `P02`, `P09`, `P10`.
- Marcel J. M. Pelgrom, Aad C. J. Duinmaijer, & Anton P. G. Welbers (1989). *Matching properties of MOS transistors*. IEEE Journal of Solid-State Circuits, 24(5), 1433-1439. `DOI: 10.1109/JSSC.1989.572629`. Cited in `P02`.
- Claude E. Shannon (1956). *The zero error capacity of a noisy channel*. IRE Transactions on Information Theory, 2(3), 8-19. `DOI: 10.1109/TIT.1956.1056798`. Cited in `P02`.
- Ivan E. Sutherland (1989). *Micropipelines*. Communications of the ACM, 32(6), 720-738. `DOI: 10.1145/63526.63532`. Cited in `P02`.
- Andrew J. Viterbi (1967). *Error bounds for convolutional codes and an asymptotically optimum decoding algorithm*. IEEE Transactions on Information Theory, 13(2), 260-269. `DOI: 10.1109/TIT.1967.1054010`. Cited in `P02`.

## 3. White-Box Neural Forensics, Sequence Architectures, Alignment, and Open-Weight Models

Transformer blocks, dictionary-learning sparse autoencoders, causal tracing, linear concept erasure, long-context sequence architectures, spectral-norm optimizers, root-lattice quantization, preference alignment, Trait Selection Decomposition, and open-weight model families engaged in `P03`, `P04`, `P04A`, `P04B`, and `P10`.

- Qwen Team (Alibaba) (2024). *Qwen2.5 Technical Report*. arXiv technical report. `arXiv:2412.15115`. Cited in `P03`.
- Qwen Team (Alibaba) (2025). *Qwen3 Technical Report*. arXiv technical report. `arXiv:2505.09388`. Cited in `P03`.
- Team OLMo (Allen Institute for AI) (2025). *2 OLMo 2 Furious*. arXiv technical report. `arXiv:2501.00656`.
- Loubna Ben Allal, Anton Lozhkov, Elie Bakouch, & et al. (2025). *SmolLM2: When Smol Goes Big -- Data-Centric Training of a Small Language Model*. arXiv technical report (Hugging Face). `arXiv:2502.02737`.
- Anima Anandkumar, Rong Ge, Daniel Hsu, Sham M. Kakade, & Matus Telgarsky (2012). *Tensor decompositions for learning latent variable models*. Journal of Machine Learning Research (JMLR), 15, 2773-2832 (arXiv:1210.7559). `arXiv:1210.7559`. Cited in `P03`.
- Mohammad Gheshlaghi Azar, Zhaohan Daniel Guo, Bilal Piot, Remi Munos, Mark Rowland, Michal Valko, & Daniele Calandriello (2024). *A General Theoretical Paradigm to Understand Learning from Human Preferences*. AISTATS 2024, Proceedings of Machine Learning Research (PMLR), Vol. 238, pp. 4447-4455. `arXiv:2310.12036; PMLR 238:4447-4455`. Cited in `P04`, `P04B`, `P10`.
- Nora Belrose, David Schneider-Joseph, Shauli Ravfogel, Ryan Cotterell, Edward Raff, & Stella Biderman (2023). *LEACE: Perfect linear concept erasure in closed form*. Advances in Neural Information Processing Systems (NeurIPS 2023). `arXiv:2306.03819`. Cited in `P03`.
- Jeremy Bernstein, & Laker Newhouse (2024). *Old Optimizer, New Norm: An Anthology*. arXiv preprint. `arXiv:2409.20325`. Cited in `P04`, `P04A`.
- Stella Biderman, Hailey Schoelkopf, Quentin Gregory Anthony, & et al. (2023). *Pythia: A Suite for Analyzing Large Language Models Across Training and Scaling*. ICML 2023, PMLR 202:2397-2430. `arXiv:2304.01373`. Cited in `P03`.
- Ralph A. Bradley, & Milton E. Terry (1952). *Rank Analysis of Incomplete Block Designs: I. The Method of Paired Comparisons*. Biometrika, 39(3/4), 324-345. `DOI: 10.1093/biomet/39.3-4.324`. Cited in `P04`, `P04B`.
- Trenton Bricken, Adly Templeton, Joshua Batson, Brian Chen, Adam Jermyn, Tom Conerly, et al. (2023). *Towards Monosemanticity: Decomposing Language Models With Dictionary Learning*. Transformer Circuits Thread. `URL: transformer-circuits.pub/2023/monosemantic-features`. Cited in `P03`.
- John H. Conway, & Neil J. A. Sloane (1999). *Sphere Packings, Lattices and Groups (3rd ed.)*. Grundlehren der mathematischen Wissenschaften, Vol. 290, Springer. `DOI: 10.1007/978-1-4757-6568-7; ISBN: 978-0-387-98585-5`. Cited in `P04`, `P04A`.
- Hoagy Cunningham, Aidan Ewart, Logan Riggs, Robert Huben, & Lee Sharkey (2023). *Sparse Autoencoders Find Highly Interpretable Features in Language Models*. International Conference on Learning Representations (ICLR 2024). `arXiv:2309.08600`. Cited in `P03`.
- Tri Dao, & Albert Gu (2024). *Transformers are SSMs: Generalized Models and Efficient Algorithms Through Structured State Space Duality*. ICML 2024. `arXiv:2405.21060`.
- Gemma Team (Google DeepMind) (2024). *Gemma 2: Improving Open Language Models at a Practical Size*. arXiv technical report. `arXiv:2408.00118`. Cited in `P03`.
- DeepSeek-AI (2024). *DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model*. arXiv technical report. `arXiv:2405.04434`. Cited in `P04`, `P04A`.
-  DeepSeek-AI, Aixin Liu, Bei Feng, Bing Xue, Bingxuan Wang, Bochao Wu, et al. (2024). *DeepSeek-V3 Technical Report*. arXiv technical report (DOI: 10.48550/arXiv.2412.19437). `arXiv:2412.19437`. Cited in `P04`, `P04A`.
- Alexey Dosovitskiy, Lucas Beyer, Alexander Kolesnikov, & et al. (2020). *An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale*. ICLR 2021. `arXiv:2010.11929`.
- Paolo Glorioso, Quentin Anthony, Yury Tokpanov, & et al. (Zyphra) (2024). *The Zamba2 Suite: Technical Report*. arXiv technical report. `arXiv:2411.15242`.
- Aaron Grattafiori, Abhimanyu Dubey, Abhinav Jauhri, & et al. (Meta) (2024). *The Llama 3 Herd of Models*. arXiv technical report. `arXiv:2407.21783`. Cited in `P03`.
- Albert Gu, & Tri Dao (2023). *Mamba: Linear-Time Sequence Modeling with Selective State Spaces*. COLM 2024. `arXiv:2312.00752`.
- Edward J. Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-Zhu, Yuanzhi Li, Shean Wang, Lu Wang, & Weizhu Chen (2022). *LoRA: Low-Rank Adaptation of Large Language Models*. International Conference on Learning Representations (ICLR 2022). `arXiv:2106.09685`. Cited in `P04`, `P04A`.
- Albert Q. Jiang, Alexandre Sablayrolles, Arthur Mensch, & et al. (Mistral AI) (2023). *Mistral 7B*. arXiv technical report. `arXiv:2310.06825`.
- Albert Q. Jiang, Alexandre Sablayrolles, Antoine Roux, & et al. (Mistral AI) (2024). *Mixtral of Experts*. arXiv technical report. `arXiv:2401.04088`.
- Kevin Meng, David Bau, Alex Andonian, & Yonatan Belinkov (2022). *Locating and Editing Factual Associations in GPT*. Advances in Neural Information Processing Systems (NeurIPS 2022), 35, 17359-17372. `arXiv:2202.05262`. Cited in `P03`.
- Aaron Mueller, Atticus Geiger, Sarah Wiegreffe, & et al. (2025). *MIB: A Mechanistic Interpretability Benchmark*. arXiv preprint. `arXiv:2504.13151`. Cited in `P03`.
- Niklas Muennighoff, Luca Soldaini, Dirk Groeneveld, & et al. (Ai2) (2024). *OLMoE: Open Mixture-of-Experts Language Models*. ICLR 2025. `arXiv:2409.02060`.
- Bo Peng, Eric Alcaide, Quentin Anthony, & et al. (2023). *RWKV: Reinventing RNNs for the Transformer Era*. Findings of EMNLP 2023. `arXiv:2305.13048`.
- Bo Peng, Daniel Goldstein, Quentin Anthony, & et al. (2024). *Eagle and Finch: RWKV with Matrix-Valued States and Dynamic Recurrence*. COLM 2024. `arXiv:2404.05892`.
- Bowen Peng, Jeffrey Quesnelle, Honglu Fan, & Enrico Shippole (2024). *YaRN: Efficient Context Window Extension of Large Language Models*. International Conference on Learning Representations (ICLR 2024). `arXiv:2309.00071`. Cited in `P04`, `P04A`.
- Alec Radford, Jeffrey Wu, Rewon Child, David Luan, Dario Amodei, & Ilya Sutskever (2019). *Language Models are Unsupervised Multitask Learners*. OpenAI Technical Report. Cited in `P03`.
- Rafael Rafailov, Archit Sharma, Eric Mitchell, Stefano Ermon, Christopher D. Manning, & Chelsea Finn (2023). *Direct Preference Optimization: Your Language Model is Secretly a Reward Model*. Advances in Neural Information Processing Systems (NeurIPS 2023, Oral). `arXiv:2305.18290`. Cited in `P04`, `P04B`, `P10`.
- Zhihong Shao, Peiyi Wang, Qihao Zhu, Runxin Xu, Junxiao Song, Xiao Bi, et al. (2024). *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models*. arXiv preprint. `arXiv:2402.03300`. Cited in `P04`, `P04B`.
- Noam Shazeer (2020). *GLU Variants Improve Transformer*. arXiv preprint. `arXiv:2002.05202; DOI: 10.48550/arXiv.2002.05202`. Cited in `P03`.
- Jianlin Su, Murtadha Ahmed, Yu Lu, Shengfeng Pan, Bo Wen, & Yunfeng Liu (2024). *RoFormer: Enhanced Transformer with Rotary Position Embedding*. Neurocomputing, 568, 127063. `DOI: 10.1016/j.neucom.2023.127063; arXiv:2104.09864`. Cited in `P04`, `P04A`.
- Yunhao Tang, & Rémi Munos (2025). *On a few pitfalls in KL divergence gradient estimation for RL*. arXiv preprint (DOI: 10.48550/arXiv.2506.09477). `arXiv:2506.09477`. Cited in `P04`, `P04B`.
- Teun van der Weij, Paul M. Schindler, Joschka Braun, Gabriel Wu, Richard Qi, Buck Shlegeris, & Alexander Meinke (2026). *Toward a Science of RL Dynamics: Introducing Trait Selection Decomposition*. arXiv preprint (DOI: 10.48550/arXiv.2612.04323). `arXiv:2612.04323`. Cited in `P04`, `P04B`.
- Guangxuan Xiao, Yuandong Tian, Beidi Chen, Song Han, & Mike Lewis (2024). *Efficient Streaming Language Models with Attention Sinks*. International Conference on Learning Representations (ICLR 2024). `arXiv:2309.17453`. Cited in `P04`, `P04A`.
- Songlin Yang, Bailin Wang, Yikang Shen, Rameswar Panda, & Yoon Kim (2023). *Gated Linear Attention Transformers with Hardware-Efficient Training*. ICML 2024. `arXiv:2312.06635`.
- Songlin Yang, Jan Kautz, & Ali Hatamizadeh (2024). *Gated Delta Networks: Improving Mamba2 with Delta Rule*. arXiv preprint (DOI: 10.48550/arXiv.2412.06464). `arXiv:2412.06464`. Cited in `P04`, `P04A`.
- Songlin Yang, Bailin Wang, Yu Zhang, Yikang Shen, & Yoon Kim (2024). *Parallelizing Linear Transformers with the Delta Rule over Sequence Length*. Advances in Neural Information Processing Systems (NeurIPS 2024). `arXiv:2406.06484`. Cited in `P04`, `P04A`.
- Jingwei Zuo, Maksim Velikanov, Dhia Eddine Rhaiem, & et al. (TII) (2024). *Falcon Mamba: The First Competitive Attention-free 7B Language Model*. arXiv technical report. `arXiv:2410.05355`.

## 4. Computer Arithmetic, Abstract Interpretation, Clearing Lattices, Sheaves, and Governance

Floating-point error analysis, formal arithmetic libraries, Galois abstract interpretation, financial clearing lattices, cellular sheaves, combinatorial Hodge theory, cooperative games, polycentric commons governance, and public organizational archives engaged in `P05`, `P05A`, `P05B`, `P06`, and `P10`.

- Sylvie Boldo, & Guillaume Melquiond (2011). *Flocq: A Unified Library for Proving Floating-Point Algorithms in Coq*. 20th IEEE Symposium on Computer Arithmetic (ARITH 2011), pp. 243-252. `DOI: 10.1109/ARITH.2011.40`. Cited in `P05`, `P05A`.
- Marco Campion, Mila Dalla Preda, Roberto Giacobazzi, & Caterina Urban (2026). *A Logic for the Imprecision of Abstract Interpretations*. Proceedings of the ACM on Programming Languages, 10, 1876-1904. `DOI: 10.1145/3776707`. Cited in `P05`, `P05A`.
- Patrick Cousot, & Radhia Cousot (1977). *Abstract interpretation: a unified lattice model for static analysis of programs by construction or approximation of fixpoints*. Conference Record of the Fourth Annual ACM SIGACT-SIGPLAN Symposium on Principles of Programming Languages (POPL '77), 238-252. `DOI: 10.1145/512950.512973`. Cited in `P05`, `P05A`, `P05B`.
- Rina Dechter, Itay Meiri, & Judea Pearl (1991). *Temporal constraint networks*. Artificial Intelligence, 49, 61-95. `DOI: 10.1016/0004-3702(91)90006-6`. Cited in `P03`, `P05A`.
- Boudewijn F. van Dongen (2015). *BPI Challenge 2015*. 4TU.ResearchData (Dataset Collection). `DOI: 10.4121/uuid:31a308ef-c844-48da-948c-305d167a0ec1`.
- Boudewijn F. van Dongen (2017). *BPI Challenge 2017*. 4TU.ResearchData (Dataset, CC0 1.0). `DOI: 10.4121/uuid:5f3067df-f10b-45da-b98b-86ae4c7a310b`. Cited in `P06`.
- Boudewijn F. van Dongen (2019). *BPI Challenge 2019*. 4TU.ResearchData (Dataset). `DOI: 10.4121/uuid:d06aff4b-79f0-45e6-8ec8-e19730c248f1`. Cited in `P06`.
- Larry Eisenberg, & Thomas H. Noe (2001). *Systemic Risk in Financial Systems*. Management Science, 47(2), 236-249. `DOI: 10.1287/mnsc.47.2.236.9835`. Cited in `P05`, `P05B`, `P06`, `P10`.
- Mahmood Ettehad, & Simon Foucart (2021). *Instances of Computational Optimal Recovery: Dealing with Observation Errors*. SIAM/ASA Journal on Uncertainty Quantification, 9, 1438-1456. `DOI: 10.1137/20M1328476`. Cited in `P05B`.
- Jakob Hansen, & Robert Ghrist (2019). *Toward a spectral theory of cellular sheaves*. Journal of Applied and Computational Topology, 3(4), 315-358. `DOI: 10.1007/s41468-019-00038-7`. Cited in `P05`, `P05B`, `P06`, `P10`.
- Nicholas J. Higham (2002). *Accuracy and Stability of Numerical Algorithms (2nd ed.)*. Society for Industrial and Applied Mathematics (SIAM). `DOI: 10.1137/1.9780898718027`. Cited in `P03`, `P04`, `P04A`, `P05`, `P05A`, `P10`.
- Xiaoye Jiang, Lek-Heng Lim, Yuan Yao, & Yinyu Ye (2011). *Statistical ranking and combinatorial Hodge theory*. Mathematical Programming, Series B, 127(1), 203-244. `DOI: 10.1007/s10107-010-0419-x`. Cited in `P04`, `P04B`, `P05`, `P05B`, `P06`, `P10`.
- Carlos E. Jimenez, John Yang, Alexander Wettig, Shunyu Yao, Kexin Pei, Ofir Press, & Karthik Narasimhan (2024). *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?*. International Conference on Learning Representations (ICLR 2024). `arXiv:2310.06770; DOI: 10.48550/arXiv.2310.06770`. Cited in `P06`.
- Bryan Klimt, & Yiming Yang (2004). *The Enron Corpus: A New Dataset for Email Classification Research*. European Conference on Machine Learning (ECML 2004), LNCS 3201, Springer. `DOI: 10.1007/978-3-540-30115-8_22`.
- Srijan Kumar, Francesca Spezzano, V. S. Subrahmanian, & Christos Faloutsos (2016). *Edge Weight Prediction in Weighted Signed Networks*. IEEE 16th International Conference on Data Mining (ICDM 2016). `DOI: 10.1109/ICDM.2016.0033`.
- Felix Mannhardt (2016). *Sepsis Cases - Event Log*. 4TU.ResearchData (Dataset). `DOI: 10.4121/uuid:915d2bfb-7e84-49ad-a286-dc35f063a460`.
- Antoine Mine (2006). *The Octagon Abstract Domain*. Higher-Order and Symbolic Computation, 19(1), 31-100. `DOI: 10.1007/s10990-006-8609-1`. Cited in `P05`, `P05A`.
- Elinor Ostrom (1990). *Governing the Commons: The Evolution of Institutions for Collective Action*. Cambridge University Press. `DOI: 10.1017/CBO9780511807763; ISBN: 978-0-521-40599-7`. Cited in `P06`.
- Ashwin Paranjape, Austin R. Benson, & Jure Leskovec (2017). *Motifs in Temporal Networks*. Proceedings of the Tenth ACM International Conference on Web Search and Data Mining (WSDM '17). `DOI: 10.1145/3018661.3018731`.
- Lloyd S. Shapley (1953). *A Value for n-Person Games*. In H. W. Kuhn & A. W. Tucker (Eds.), Contributions to the Theory of Games II, Princeton University Press, pp. 307-317. `DOI: 10.1515/9781400881970-018`. Cited in `P05`, `P05B`, `P06`, `P10`.
- Ward Steeman (2013). *BPI Challenge 2013*. 4TU.ResearchData (Dataset Collection). `DOI: 10.4121/uuid:a7ce5c55-03a7-4583-b855-98b86e1a2b07`.
- Robert West, Hristo S. Paskov, Jure Leskovec, & Christopher Potts (2014). *Exploiting Social Network Structure for Person-to-Person Sentiment Analysis*. Transactions of the Association for Computational Linguistics (TACL), 2, 297-310. `DOI: 10.1162/tacl_a_00184; arXiv:1409.2450`.
- Likang Yin, Zhiyuan Zhang, Qi Xuan, & Vladimir Filkov (2021). *Apache Software Foundation Incubator Project Sustainability Dataset*. Proceedings of the IEEE/ACM 18th International Conference on Mining Software Repositories (MSR 2021) / Zenodo. `DOI: 10.5281/zenodo.4566378`. Cited in `P06`.
- Justine Zhang, Jonathan P. Chang, Cristian Danescu-Niculescu-Mizil, Lucas Dixon, Yiqing Hua, Nithum Thain, & Dario Taraborelli (2018). *Conversations Gone Awry: Detecting Early Signs of Conversational Failure*. Proceedings of the 56th Annual Meeting of the Association for Computational Linguistics (ACL 2018). `DOI: 10.18653/v1/P18-1125; arXiv:1805.05345`.

## 5. Boolean Discrepancy, Tensor Complexity, Metric Geometry, Prime-Carry Algebra, and Biophysics

Boolean threshold walls, tensor rank, non-positive curvature, constraint-satisfaction polymorphisms, resolution complexity, Mahler polynomial inequalities, Witt/lambda-ring carry cocycles, cyclotomic polynomial inspirations, prebiotic autocatalysis, chemical reaction networks, and ecological/simplicial dynamics engaged in `P07`, `P07A`, `P07B`, `P07C`, and `P09`.

- James Borger (2009). *Lambda-rings and the field with one element*. arXiv preprint. `arXiv:0906.3146`. Cited in `P07`, `P07B`.
- Martin R. Bridson, & Andre Haefliger (1999). *Metric Spaces of Non-Positive Curvature*. Grundlehren der mathematischen Wissenschaften, Vol. 319, Springer-Verlag, Berlin. `DOI: 10.1007/978-3-662-12494-9; ISBN: 978-3-540-64324-1`. Cited in `P07`, `P07A`.
- Manfred Eigen (1971). *Selforganization of matter and the evolution of biological macromolecules*. Naturwissenschaften, 58(10), 465-523. `DOI: 10.1007/BF00623322`. Cited in `P07`, `P07C`.
- Martin Feinberg (2019). *Foundations of Chemical Reaction Network Theory*. Applied Mathematical Sciences, Vol. 202, Springer. `DOI: 10.1007/978-3-030-03858-8`. Cited in `P05B`, `P07`, `P07C`, `P09`.
- Jurgen Forster (2002). *A linear lower bound on the unbounded error probabilistic communication complexity*. Journal of Computer and System Sciences, 65(4), 612-625. `DOI: 10.1016/S0022-0000(02)00019-3`. Cited in `P07`, `P07A`.
- Georgy Frantsevich Gause (1934). *The Struggle for Existence*. Williams & Wilkins, Baltimore, MD (1934). `DOI: 10.5962/bhl.title.4489 (Biodiversity Heritage Library)`. Cited in `P07`, `P07C`.
- Kazuo Habiro (2004). *Cyclotomic completions of polynomial rings*. Publications of the Research Institute for Mathematical Sciences (Publ. RIMS), 40(4), 1127-1146. `DOI: 10.2977/PRIMS/1145475444 (also J-STAGE DOI: 10.2977/prims/1145474617); arXiv:math/0209324`. Cited in `P07`, `P07B`.
- Crawford Stanley Holling (1959). *Some Characteristics of Simple Types of Predation and Parasitism*. The Canadian Entomologist, 91(7), 385-398. `DOI: 10.4039/Ent91385-7`. Cited in `P07`, `P07C`.
- Iacopo Iacopini, Giovanni Petri, Alain Barrat, & Vito Latora (2019). *Simplicial models of social contagion*. Nature Communications, 10, Article 2485. `DOI: 10.1038/s41467-019-10431-6`. Cited in `P07`, `P07C`.
- Andre Joyal (1985). *Delta-anneaux et vecteurs de Witt*. Comptes Rendus Mathematiques de l'Academie des Sciences, La Societe Royale du Canada, 7(3), 177-182. `ISSN: 0706-1994 (Math. Rep. Acad. Sci. Canada, Vol. 7, No. 3, June 1985, pp. 177-182)`. Cited in `P07`, `P07B`.
- Edmund Landau (1905). *Sur quelques theoremes de M. Petrovic relatifs aux zeros des fonctions analytiques*. Bulletin de la Societe Mathematique de France, 33, 251-261. `DOI: 10.24033/bsmf.760`. Cited in `P07`, `P07B`.
- John H. Lindsey II (1964). *Assignment of numbers to vertices*. The American Mathematical Monthly, 71(5), 508-516. `DOI: 10.1080/00029890.1964.11992272`. Cited in `P07`, `P07A`.
- Kurt Mahler (1960). *An application of Jensen's formula to polynomials*. Mathematika, 7(2), 98-100. `DOI: 10.1112/S0025579300001637`. Cited in `P07`, `P07B`.
- Leonor Michaelis, & Maud Leonora Menten (1913). *Die Kinetik der Invertinwirkung*. Biochemische Zeitschrift, 49, 333-369 (1913); English translation: Johnson & Goody (2011), FEBS Letters 585(18), 2837-2841. `DOI: 10.1016/j.febslet.2011.07.019 (2011 historical translation)`. Cited in `P07`, `P07C`.
- Marvin Minsky, & Seymour Papert (1969). *Perceptrons: An Introduction to Computational Geometry*. MIT Press, Cambridge, MA. `ISBN: 978-0-262-63022-1; DOI: 10.7551/mitpress/11301.001.0001 (2017 reissue)`. Cited in `P07`, `P07A`.
- Robert T. Paine (1966). *Food Web Complexity and Species Diversity*. The American Naturalist, 100(910), 65-75. `DOI: 10.1086/282400`. Cited in `P07`, `P07C`.
- Thomas J. Schaefer (1978). *The complexity of satisfiability problems*. Proceedings of the 10th Annual ACM Symposium on Theory of Computing (STOC '78), pp. 216-226. `DOI: 10.1145/800133.804350`. Cited in `P07`, `P07A`.
- Volker Strassen (1969). *Gaussian elimination is not optimal*. Numerische Mathematik, 13(4), 354-356. `DOI: 10.1007/BF02165411`. Cited in `P07`, `P07A`.
- Volker Strassen (1988). *The asymptotic spectrum of tensors*. Journal fur die reine und angewandte Mathematik (Crelle's Journal), 384, 102-152. `DOI: 10.1515/crll.1988.384.102`. Cited in `P07`, `P07A`.
- Andrey Nikolayevich Tikhonov (1952). *Systems of differential equations containing small parameters in the derivatives*. Matematicheskii Sbornik (N.S.), 31(73), No. 3, 575-586. `Math-Net.Ru: sm5548 (Mat. Sb., 31(73):3, 575-586, 1952)`. Cited in `P07`, `P07C`.
- Grigori S. Tseitin (1968). *On the complexity of derivation in propositional calculus*. Zapiski Nauchnykh Seminarov LOMI, Vol. 8, pp. 234-259 (1968); English translation in Studies in Constructive Mathematics and Mathematical Logic, Part II, Seminars in Mathematics, V. A. Steklov Mathematical Institute, Leningrad, Vol. 8, Consultants Bureau (1970), pp. 115-125; reprinted in Automation of Reasoning 2, Springer (1983), pp. 466-483. `DOI: 10.1007/978-3-642-81955-1_28 (1983 Springer reprint)`. Cited in `P07`, `P07A`.
- Alasdair Urquhart (1987). *Hard examples for resolution*. Journal of the ACM (JACM), 34(1), 209-219. `DOI: 10.1145/7531.8928`. Cited in `P07`, `P07A`.
- Dmitriy Zhuk (2020). *A Proof of the CSP Dichotomy Conjecture*. Journal of the ACM (JACM), 67(5), Article 30, 1-78. `DOI: 10.1145/3402029`. Cited in `P07`, `P07A`.
