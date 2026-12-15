<div align="center">

# Chandresh Pandey

**Machine Learning | Deep Learning and Reinforcement Learning | NLP and LLMs**

M.Tech by Research in Computer Science, Delhi Technological University, India

<br>

<a href="mailto:chandreshpandey.work@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://linkedin.com/in/cheenu080"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://github.com/chandresh080"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://orcid.org/0009-0004-6969-9822"><img src="https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=white" alt="ORCID"></a>

</div>

## About Me

I'm a machine learning engineer and researcher with a strong interest in the mathematical foundations of learning and their application to real-world problems. I enjoy working across **applied machine learning, deep learning, and reinforcement learning**, with a particular interest in how we can build models and learning systems that are effective, reliable, and computationally practical.

My current interests include reinforcement learning and LLM post-training, NLP, model evaluation, and optimization. I'm especially drawn to problems where careful experimentation and mathematical reasoning can improve how a system learns or makes decisions. I also enjoy understanding model behaviour beyond headline metrics: why a method works, where it breaks, and how robustly it performs under changing conditions.

My previous work and research have involved audio-text alignment, LLM-assisted annotation, recommendation and learning-to-rank, biomedical NLP, and statistical monitoring of LLM behaviour. These experiences have shaped my interest in developing applied ML systems while continuing to explore the ideas behind them.

Outside technology, I enjoy reading, cooking, and getting lost in a good novel. Always happy to connect with people working on applied ML, reinforcement learning, NLP, and research-driven AI.

## Projects

<table>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/chandresh080/postRL">PostRL</a></h3>
<p><strong>LLM Post-Training | Reinforcement Learning</strong></p>
<p>Fine-tuning Qwen2.5-1.5B-Instruct for constrained energy allocation. Combines 4-bit QLoRA supervised fine-tuning with GRPO and reward functions for demand, capacity, operating cost, and emissions.</p>
<p><strong>85%</strong> held-out constraint satisfaction<br>
<strong>65%</strong> out-of-distribution constraint satisfaction</p>
<p><sub>Python | PyTorch | Transformers | TRL | PEFT</sub></p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/chandresh080/llm-drift-monitor">LLM Drift Monitor</a></h3>
<p><strong>LLM Evaluation | Statistical Monitoring</strong></p>
<p>Monitors changes in LLM behaviour without requiring labelled production data. Uses canary prompts, sentence embeddings, distribution-shift measures, and statistical tests to identify response drift.</p>
<p><sub>Python | SciPy | Sentence Transformers | FastAPI | MLflow | Docker</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/chandresh080/promptseg">PromptSeg</a></h3>
<p><strong>Computer Vision | Parameter-Efficient Fine-Tuning</strong></p>
<p>Text-guided segmentation for drywall cracks and taping joints using CLIPSeg. Includes conversion of COCO polygons and bounding boxes into masks, followed by LoRA fine-tuning with BCE and Dice loss.</p>
<p><strong>0.468 mIoU</strong> with approximately 995K trainable parameters</p>
<p><sub>Python | PyTorch | OpenCV | CLIPSeg | LoRA</sub></p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/chandresh080/turing-attention">Turing Attention</a></h3>
<p><strong>CUDA | GPU Performance Engineering</strong></p>
<p>An inference-only attention forward pass for NVIDIA Turing (SM75). Uses tiled computation and WMMA Tensor Core operations, with a PyTorch extension, correctness tests, benchmark scripts, and a Hugging Face integration example.</p>
<p><sub>C++ | CUDA | PyTorch | WMMA</sub></p>
</td>
</tr>
</table>

## Experience

**Applied Scientist Intern | Amazon India, Amazon Music**  
*March 2026 to September 2026 | Bengaluru, India*

- Built SyncCorrection, a deep-learning alignment model for lyric timestamp correction, achieving 85 ms median onset error and placing 97.1% of line starts within 500 ms.
- Developed a dual-LLM annotation pipeline, evaluating seven models and reaching 73% evidence precision, 21 percentage points above baseline.
- Improved contextual-bandit recommendations using multi-label feedback, reducing content repetition by 40% and increasing diversity by 25%.

**Data Engineer Intern | Gramrite Solutions**  
*November 2022 to September 2023*

- Automated data collection and preprocessing using Python, SQL, and web scraping; maintained datasets and performed exploratory data analysis across data engineering and machine learning projects.
- Developed and evaluated tabular models using TabTransformer, SAINT, and TabPFN, benchmarking them against XGBoost, LightGBM, and CatBoost through comparative evaluation and ablation studies.
- Built a SmartIVR classification model using keypad interaction data, achieving approximately 91% accuracy.

## Publications

- **A Contextual and Sequential Model for Biomedical Named Entity Recognition.** C. Pandey and R. Katarya, IHCI 2025, Springer LNCS, 2026. [DOI](https://doi.org/10.1007/978-3-032-26349-0_35)
- **More Experts, Worse Dynamics: Inverse Scaling and Spectral Bias in Mixture-of-Experts State-Space Models.** C. Pandey, arXiv, 2026. [arXiv:2608.21840](https://arxiv.org/abs/2608.21840)

## Tools

<p>
<img src="https://skillicons.dev/icons?i=python,cpp,pytorch,linux,docker,git" alt="Python, C++, PyTorch, Linux, Docker, Git">
</p>

**Also working with:** Hugging Face Transformers, Scikit-learn, SQL, CUDA, FastAPI, MLflow, PEFT, TRL.

## Recognition

- 1st Place, Amazon Music Hackathon 2026.
- Leadership Recognition, Amazon Music, for a lyrics auto-fix demonstration.
