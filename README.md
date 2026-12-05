## Hi, I'm Priyanjali 👋

ML engineer with **6 years of experience building ML applications in industry**, followed by a **2-year MSc in AI at Leiden University** focused on **deep learning for medical imaging, satellite imagery and NLP**. I take models from raw, messy data all the way to production: data pipelines, training, ablations and error analysis.

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white)

### 🏆 Highlights

- 🛰️ Fine-tuned the **300M-parameter NASA/IBM Prithvi** foundation model for wildfire burn-severity mapping: **F1 0.59 vs 0.26** for the baseline
- 🩻 RSNA Knee MRI Kaggle competition: **ranked 14th of 6,300+ teams in the model-efficiency track**; 0.948 macro ROC-AUC on the public leaderboard with attention MIL and knowledge distillation
- 💊 Clinical NER on CADEC: showed a feature-engineered CRF beats BioBERT/PubMedBERT on precision (**0.655 vs 0.504**, significant at p < 0.01)
- 🎬 Similar-user search over **65M Netflix ratings** with MinHash + LSH

---

### ⭐ Featured projects

| Project | What it does | Stack |
|---|---|---|
| [**Burned Area Mapping**](https://github.com/GoelPri25/BurnedAreaMapping) | Fine-tunes the NASA/IBM **Prithvi** foundation model to segment wildfire burn intensity in HLS satellite imagery; compares UPerNet, DeepLabV3 and FCN decoders | PyTorch, TerraTorch |
| [**RSNA Knee Abnormality Detection**](https://github.com/GoelPri25/RSNA-Knee-Abnormality-Detection) | **14th of 6,300+ teams (efficiency track).** End-to-end pipeline for multi-series knee MRI: attention-based multiple-instance learning + knowledge distillation, with TensorRT inference | PyTorch, timm, TensorRT |
| [**Clinical NLP: Adverse Drug Events**](https://github.com/GoelPri25/clinical-nlp-adverse-drug-event-extraction) | Feature-engineered CRF vs fine-tuned BioBERT/PubMedBERT for adverse-drug-event NER on CADEC, with class-imbalance and error analysis | Transformers, CRF |
| [**Netflix Near-Duplicate Detection**](https://github.com/GoelPri25/netflix-near-duplicate-detection-lsh) | Finds similar users across **65M ratings** with MinHash signatures and banded LSH | Python, NumPy |
| [**PaperCrush**](https://github.com/GoelPri25/papercrush) | Swipe-style research-paper discovery app with grounded paper profiles from OpenAlex | React Native, FastAPI |
| [**ShineCV**](https://github.com/GoelPri25/Ctrl-Vibe) | Aligns a resume and GitHub profile to a job requirement: match report, missing terms and an evidence-backed resume draft | Python, Docker |
| [**Zuzi**](https://github.com/GoelPri25/zuzi-grit-barrier-map) | AI for Good hackathon: safe reporting for survivors turned away when seeking help, plus an accountability map for GRIT | FastAPI, Next.js, MapLibre |

<table>
  <tr>
    <td width="50%"><a href="https://github.com/GoelPri25/RSNA-Knee-Abnormality-Detection"><img src="https://raw.githubusercontent.com/GoelPri25/RSNA-Knee-Abnormality-Detection/main/docs/images/public_lb_progression.png" alt="RSNA Knee MRI public leaderboard progression"></a><br><sub><b>RSNA Knee MRI</b>: 14th of 6,300+ teams (efficiency track); public-leaderboard progression to 0.948 AUC</sub></td>
    <td width="50%"><a href="https://github.com/GoelPri25/zuzi-grit-barrier-map"><img src="https://raw.githubusercontent.com/GoelPri25/zuzi-grit-barrier-map/main/docs/tech-pipeline.png" alt="Zuzi technical pipeline"></a><br><sub><b>Zuzi</b>: from survivor report to accountability map</sub></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://github.com/GoelPri25/clinical-nlp-adverse-drug-event-extraction"><img src="https://raw.githubusercontent.com/GoelPri25/clinical-nlp-adverse-drug-event-extraction/main/figures/per_class_f1_test.png" alt="Per-class F1 on CADEC"></a><br><sub><b>Clinical NLP</b>: per-class F1, CRF vs transformers</sub></td>
    <td width="50%"><a href="https://github.com/GoelPri25/netflix-near-duplicate-detection-lsh"><img src="https://raw.githubusercontent.com/GoelPri25/netflix-near-duplicate-detection-lsh/main/docs/images/jaccard_similarity_pairs.png" alt="Jaccard similarity of detected pairs"></a><br><sub><b>Netflix LSH</b>: Jaccard similarity of detected user pairs</sub></td>
  </tr>
</table>

### 🧭 More by area

**Medical & scientific imaging** — [CT reconstruction with PDM-DART](https://github.com/GoelPri25/CT_Scan) · [EEG seizure detection with S-CNNs (CHB-MIT)](https://github.com/GoelPri25/brain-inspired-computing) · [Bacterial motor localisation in 3D tomograms](https://github.com/GoelPri25/BYU_tomography)

**Recommender systems & retrieval** — [Neural Collaborative Filtering on MovieLens](https://github.com/GoelPri25/Neural-Collaborative-Filtering) · [Multimodal two-tower recommender (text + image + metadata)](https://github.com/GoelPri25/MultiModal-Two-Tower-RS) · [Semantic knowledge-base search with Weaviate](https://github.com/GoelPri25/Knowledge_DB_Query)

**Spatio-temporal data** — [Routine detection in GPS trajectories (GeoLife)](https://github.com/GoelPri25/gps-trajectory-periodicity-detection-)

**Optimisation & RL** — [NSGA-II multi-objective bicycle routing](https://github.com/GoelPri25/pareto-optimization-and-bicycle-routing) · [REINFORCE / Actor-Critic / A2C on CartPole](https://github.com/GoelPri25/Reinforcement_learning)

**NLP** — [BERT token classification for NER](https://github.com/GoelPri25/Sequence-Labelling_NER_BERT)

**Generative & sequence models** — [VAEs, GANs and LSTMs](https://github.com/GoelPri25/DeepLearning)

**AutoML** — [SMBO and learning-curve-based model selection](https://github.com/GoelPri25/AutoML)
