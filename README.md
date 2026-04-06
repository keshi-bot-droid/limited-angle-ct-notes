# limited-angle-ct-notes

Paper reading notes on limited-angle CT and inverse problems

---

## 📅 2026-04-05  
### 1. Wavelet-Improved Score-Based Generative Model for Medical Imaging  
*(TMI 2024, 中山大学伍伟文老师组)*

---

### ❗ Problems
The score-based generative model (SGM) has demonstrated remarkable performance in addressing challenging under-determined inverse problems in medical imaging.  
However, acquiring high-quality training datasets remains a formidable task, especially in medical image reconstruction.

---

### 🧠 Priors

- **Score prior（生成模型）**：学习数据分布，提供生成方向  
- **Wavelet prior（多尺度）**：分离低频/高频，抑制噪声，保留结构  
- **Regularization prior（稀疏/TV）**：限制解空间（wavelet-TV / sparsity / J-invariant）  
- **Data consistency（物理约束）**：保证重建符合测量  

---

### ⚙️ Methods

- 无监督训练  
- 引入 wavelet 子网络修正数据分布  
