# Hi there! 👋 I'm Nikunj Madan

<p align="center"><b>AI Engineer · LLMs, Generative AI and Agentic AI</b></p>

<p align="center">
  <a href="https://github.com/Nikunjj44"><img src="https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://www.linkedin.com/in/nikunj-madan-79b8571b4/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:nmadan947@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

I build LLM applications and agentic systems, and I work on the parts that decide whether they hold up in use: retrieval quality, evaluation, efficiency and deterministic behaviour where it matters.

I'm completing an **MSc in Artificial Intelligence at Nanyang Technological University, Singapore** (expected Jan 2027). Before that I spent three years in industry at ZS Associates, followed by internships at American Express and Cisco in Singapore. That work covers terabyte-scale data pipelines, feature analysis on production models, and multi-agent LLM systems running on live network data.

## Technical Interests

- **Agentic workflows and multi-agent orchestration.** Building LLM-powered and agentic applications from 0-to-1, covering architecture, stateful graphs, supervisor and specialist agent patterns, tool calling, MCP, and human-in-the-loop checkpoints.
- **Retrieval-augmented generation.** Chunking, embeddings, vector search and grounding strategies that reduce hallucination without inflating context.
- **LLM fine-tuning and evaluation.** How parameter-efficient methods trade quality against memory and compute, and how far automated judges can be trusted.
- **End-to-end machine learning lifecycle.** Feature engineering and selection, model selection, experimentation, fine-tuning, deployment, monitoring and continuous improvement of production ML systems.
- **Reliability in LLM systems.** Keeping calculations in code and using the model for reasoning and explanation, so outputs are reproducible and auditable.
- **Efficient models.** Pruning, compact architectures and memory-aware inference, in both generative and vision models.

## Experience

**AI Engineer Intern, Cisco** · Singapore · Aug 2026 – Nov 2026
- Designed a LangGraph master agent that coordinates two specialist agents over Kafka on live Cisco ACI data. A single automated run replaced 60% of the manual NOC checks on BGP peering.
- Made LLM-generated network audit reports reproducible (100% identical findings and threat scores across runs) by moving all calculations into code and constraining the LLM to explanation.

**Data Science Intern, American Express** · Singapore · May 2026 – Jul 2026
- Evaluated 40 behavioural and engagement signals over 100B+ records with PySpark and SQL. Gini-based analysis showed 65% were redundant to the production model, and the remaining signals were consolidated into one composite feature for the next model refresh.
- Prototyped a real-time customer intent detection framework from in-app and website behaviour, with a projected 14× conversion lift for personalised campaigns.

**ZS Associates** · India · Feb 2022 – May 2025
*Business Technology Solutions Associate Consultant (Jan 2025 – May 2025) · Associate (Aug 2022 – Dec 2024) · Intern (Feb 2022 – Jul 2022)*
- Built a PySpark pipeline on AWS (S3, EC2, EMR) that turns 2–3 TB of raw data into analytics-ready datasets, reducing storage costs by 32%.
- Built a batch scoring and ranking tool for ML models from pre-computed metrics, cutting model comparison time by 45%.
- Benchmarked RAPIDS (cuDF), Dask and Pandas on 500 GB datasets, reducing processing time by up to 83% and compute cost by 50%. The method was adopted across 3 data operations.

## Currently Building: PEFT Arena

A controlled benchmark of LLM fine-tuning methods. The base model, data and task stay fixed, and only the fine-tuning method changes, so differences in quality, memory, training time and forgetting can be attributed to the method.

**Status: dataset stage complete, fine-tuning experiments not yet started.**

**Completed**
- Dataset preparation: train, validation and held-out splits.
- A golden evaluation dataset with slices for standard, ambiguous and adversarial cases, reviewed by hand and hashed so later results are tied to a fixed version.

**Planned**
- Eight fine-tuning approaches on one base model: Full Fine-tuning, LoRA, QLoRA, DoRA, Prompt Tuning, Prefix Tuning, IA³ and DPO.
- An evaluation comparison of reference metrics against pointwise and pairwise LLM-as-a-Judge, with judge calibration against human labels and checks for position and verbosity bias.
- An optional self-improving loop as an additional contender: failure analysis, targeted data generation, retraining and a regression gate, scored only on the held-out set.

**Stack:** Hugging Face Transformers, PEFT, TRL, bitsandbytes, PyTorch

## Featured Projects

### Chat with PDF: Conversational RAG
A conversational assistant that answers questions over technical and academic PDFs, with answers grounded in retrieved sources.

- **Approach:** recursive text chunking, OpenAI embeddings and FAISS vector search. Only the top 4 chunks are passed to the model, which reduced LLM input context by 92% per query.
- **Reliability:** context-constrained prompting and source-grounded generation to limit hallucination, plus 7 formatting rules for consistent LaTeX rendering.
- **Result:** 82% answer relevance on an 80-question evaluation set.
- **Stack:** LangChain, FAISS, OpenAI API, Streamlit

[Repository](https://github.com/Nikunjj44/chat_w_pdf) · [Live demo](https://chat-with-pdf-files.streamlit.app)

### Dynamic Channel Pruning for Stable Diffusion
Reduces the peak memory of the Stable Diffusion 1.5 U-Net while preserving image quality and generation speed.

- **Approach:** a learned channel importance scoring module decides which convolution channels stay active, then the original U-Net is replaced by the pruned one. Scores are trained with a dual loss: reconstruction loss preserves quality, and sparsity loss drives pruning.
- **Training:** 5K FFHQ images, with sweeps over sparsity and regularisation hyperparameters plus ablation studies.
- **Result:** about 24% lower peak memory at the chosen setting, and a tunable 8–48% memory saving range at 0.98–1.00× baseline inference speed.
- **Stack:** PyTorch, Diffusers

[Repository](https://github.com/Nikunjj44/Learned_Dynamic_Channel_Pruning)

### Lightweight Face Parsing
Semantic segmentation of facial regions on CelebAMask-HQ under a strict budget of 1.82M parameters.

- **Approach:** adapted MobileViT-XXS with multi-scale feature fusion and deep supervision, trained from scratch on 1K images.
- **Training:** a combined OHEM, Dice and boundary-aware loss, with augmentation and hyperparameter tuning across 26 ablation configurations, which improved F-measure by 4.8 points.
- **Result:** 0.86 test F-measure.
- **Stack:** PyTorch

[Repository](https://github.com/Nikunjj44/face_parsing_with_constraints)

### Movie Recommendation System
A content-based recommender over 4,800 TMDB movies, deployed on Streamlit Cloud.

- **Approach:** merged genres, keywords and cast into unified tags, then applied Porter stemming, TF-IDF vectorisation and cosine similarity for top-K retrieval.
- **Result:** 87% Precision@15 and 82.5% NDCG@10.
- **Stack:** Python, scikit-learn, Streamlit

[Repository](https://github.com/Nikunjj44/Movie_Recommendation_System) · [Live demo](https://movie-recommendation-system-nm.streamlit.app)

## Additional Projects

| Project | Approach | Result |
|---|---|---|
| **Football Match Prediction** | Scraped 4 Premier League seasons from FBref into 25+ match features; ensemble of logistic regression, random forest and XGBoost | 0.87 F1 on home-team wins |
| **Porto Taxi Trajectory Map Matching** | Tuned Fast Map Matching search parameters with an ST-Matching fallback for noisy GPS traces | Matching success raised from 84.5% to 99.4% on 1,481 trajectories |
| **Yelp Sentiment Analysis** | EDA on 8M+ reviews; NLTK pipeline with negation detection by scalar polarity inversion | +18% sentiment classification accuracy |

## Technical Skills

| Category | Skills |
|---|---|
| **Programming Languages** | Python, SQL, R, Bash |
| **LLM Engineering** | Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), Fine-tuning, Parameter-Efficient Fine-Tuning (PEFT), LoRA, QLoRA, DPO, Prompt Engineering, LLM Evaluation, LLM-as-a-Judge, Structured Outputs |
| **Agentic AI & Orchestration** | LangGraph, LangChain, Multi-Agent Systems, Agent Orchestration, Tool Calling, Function Calling, Model Context Protocol (MCP), Human-in-the-Loop (HITL), Stateful Workflows |
| **Retrieval & Knowledge Systems** | FAISS, Vector Databases, Embeddings, Semantic Search, Document Processing |
| **Machine Learning & Deep Learning** | PyTorch, TensorFlow, Scikit-learn, XGBoost, Model Training, Model Evaluation, Hyperparameter Tuning |
| **Computer Vision** | OpenCV, CNNs, Transformers, DETR, Object Detection, Image Segmentation, Model Optimisation |
| **Data Engineering & Processing** | PySpark, Apache Kafka, Pandas, NumPy, Dask, RAPIDS, Large-Scale Data Processing |
| **Backend & Databases** | PostgreSQL, REST APIs, FastAPI, Streamlit |
| **Cloud, Deployment & Infrastructure** | AWS, Docker, Kubernetes, Linux, Git, Model Deployment |
| **Experimentation & Evaluation** | Model Benchmarking, Ablation Studies, Statistical Evaluation, Dataset Curation |

**Core stack:**
<img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white" alt="PyTorch" />
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langgraph&logoColor=white" alt="LangGraph" />
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white" alt="LangChain" />
<img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat&logo=huggingface&logoColor=black" alt="Hugging Face" />
<img src="https://img.shields.io/badge/PySpark-E25A1C?style=flat&logo=apache-spark&logoColor=white" alt="PySpark" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" alt="Docker" />
<img src="https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white" alt="AWS" />

## Publications

- [Machine Learning Techniques for Disease Prediction in Rice Plant](https://ieeexplore.ieee.org/abstract/document/10760293), ICSSAS 2024 (IEEE)
- [Architects Companion: Simulation of Visual Impairments for Architectural Purposes](https://link.springer.com/chapter/10.1007/978-3-031-21385-4_36), ICAIDS 2021 (Springer)

## Education and Certifications

- **MSc Artificial Intelligence**, Nanyang Technological University, Singapore · **CGPA 4.5/5.0** · Aug 2025 – Jan 2027 (expected)
- **BE Computer Engineering**, Thapar Institute of Engineering & Technology, India · **CGPA 8.63/10** · 2018 – 2022
- **Certifications:** IBM RAG and Agentic AI Specialisation · IBM Data Science Specialisation · HarvardX: Linear Models and Matrix Algebra

## Contact

Open to **AI Engineer, ML Engineer, Data Science, LLM Engineer and Agentic AI** roles. Available for full-time opportunities in **Singapore from January 2027**.

[GitHub](https://github.com/Nikunjj44) · [LinkedIn](https://www.linkedin.com/in/nikunj-madan-79b8571b4/) · [Email](mailto:nmadan947@gmail.com)
