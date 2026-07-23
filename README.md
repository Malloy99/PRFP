# Incremental Railway Infrastructure Detection via Prototype-guided Proposal Refinement and Frequency-based Prompts from Noisy-annotated UAV Imagery



---

## 🔥 Highlights

- A robust incremental detection framework for noisy-annotated railway UAV imagery.
- Gaussian Mixture Model prototypes resolve class ambiguity in fine-grained structures.
- Adaptive proposal refinement handles spatial ambiguity from noisy annotations.
- Frequency-based prompts via wavelet transform mitigate knowledge corruption.
- Outperforms state-of-the-art under both accurate and noisy annotation settings.

---

## 🏗️ Framework

<p align="center">
  <img src="assets/PRFP.png" alt="PRFP Framework" width="95%">
</p>

---

## 🚀 Installation

### Prerequisites

- Python >= 3.8
- PyTorch >= 1.13.0
- CUDA >= 11.8 (for GPU acceleration)

### Setup Environment

```bash
# Clone the repository
git clone git@github.com:Malloy99/PRFP.git
cd PRFP

# Create conda environment
conda create -n PRFP python=3.8
conda activate PRFP

# Install PyTorch (example for CUDA 11.8)
conda install pytorch==1.13.1 torchvision==0.14.1 torchaudio==0.13.1 pytorch-cuda=11.8 -c pytorch -c nvidia

# Install dependencies
pip install -r requirements.txt
```

---

## 🏋️ Training
***The code will be released upon the acceptance of the paper.***

### Key Training Parameters

| Description                                       | Default       |
| ------------------------------------------------- | ------------- |
| Batch size                                        | 4             |
| Base learning rate                                | 0.002         |
| Total training epochs                             | 12            |
| Optimizer                                         | SGD optimizer |
| Starting from adaptive proposal refinement module | 6             |
| Iterative progressive expansion steps             | 4             |
| Mixture components                                | 2             |
| learnableprompts                                  | 6             |



---

## 📧 Contact

For questions and feedback, please contact:
Fabo Qin: fbqin@st.btbu.edu.cn

---

## 📄 License

This project is licensed under the License - see the [LICENSE](LICENSE) file for details.
