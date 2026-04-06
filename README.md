# limited-angle-ct-notes

Paper reading notes on limited-angle CT and inverse problems

---

## 📅 20260405

### 1. **Wavelet-Improved Score-Based Generative Model for Medical Imaging**  
（TMI 2024 中山大学伍伟文老师组）

---

### problems:

The score-based generative model (SGM) has demonstrated remarkable performance in addressing challenging under-determined inverse problems in medical imaging.  
However, acquiring high-quality training datasets for these models remains a formidable task, especially in medical image reconstructions.

---

### priors:

Score prior（生成模型） + Wavelet prior（多尺度） + Regularization prior（稀疏/TV） + Data consistency（物理约束）

- Score prior（学习分布） 提供“生成方向”
- Wavelet prior（多尺度结构） 分离低频/高频；抑制噪声，保留结构
- Regularization prior（显式约束） wavelet-TV / sparsity / J-invariant 限制解空间
- Data consistency（物理先验） 保证重建符合测量

---

### methods:

无监督，在训练阶段引入 wavelet 子网络来修正数据分布：  
noisy data → wavelet → cleaner data → SGM;

Mutual Feedback‼：提出 wavelet ↔ SGM 双向互反馈机制：  
wavelet → SGM → refine wavelet;

在 diffusion 采样中引入 联合约束优化（DC + regularization）

---

### experiments:

low dose:+0.8 dB vs RED-CNN; +4.6 dB vs DIP; 相较于fbp增加13db; 相较于全监督-3db。  

60 views: 相较于fbp增加12db; 相较于全监督-4db。
