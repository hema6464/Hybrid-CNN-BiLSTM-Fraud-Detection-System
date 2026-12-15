🛡️ Hybrid CNN‑BiLSTM with Adaptive Sampling for Temporal Fraud Detection

📖 Overview
This project presents a Hybrid CNN‑BiLSTM architecture enhanced with an Adaptive Sampling Module (ASM) to detect temporal fraud patterns in transaction data. The model combines CNN for local motif extraction, Bi‑LSTM for long‑range temporal dependencies, and adaptive sampling to handle class imbalance and concept drift.

Dataset: MLG-ULB Credit Card Fraud dataset from Kaggle (284,807 transactions, 0.172% fraud) - originally from Université Libre de Bruxelles, hosted on Kaggle. Used as a proxy for UPI-style temporal transaction streams.

🎯 Objectives
Detect fraudulent transactions in UPI-style payment systems.

Handle class imbalance using adaptive sampling.

Improve robustness against concept drift in temporal data.

Achieve higher precision, recall, and F1 scores compared to baseline models.

🛠️ Methodology
CNN Front-End: Extracts spatial features from transaction sequences (Filters: [64, 128]).

Bi-LSTM Layer: Captures temporal dependencies across sequences (Hidden size: 64, 2 layers, Bidirectional).

Adaptive Sampling Module (ASM) - Proposed & Prototyped: Informativeness score based sampling with time-decay reservoir and KL-divergence based drift detection. Core CNN-BiLSTM model trained and evaluated with this sampling strategy.

Classification Head: Fully Connected layers (128 -> 32 -> 1) with Dropout 0.5 for fraud / non-fraud prediction.

📊 Results
Outperformed baseline models (Random Forest, XGBoost, CNN, LSTM).

Achieved higher recall and AUPRC values.

Demonstrated resilience to concept drift in transaction streams.

⚙️ Implementation
Frameworks: PyTorch (Primary), TensorFlow

Hardware: Trained on standard laptop CPU (Google Colab CPU runtime used for experimentation). Model is lightweight and designed to run on CPU for inference, GPU optional for large-scale training.

Hyperparameters:
CNN filters: [64, 128]
LSTM hidden size: 64, 2 layers, Bidirectional
Batch size: 256
Learning rate: 1e-3
Loss Function: BCEWithLogitsLoss with class-weighting (Focal-style)

Preprocessing: StandardScaler, Train-Test Split, PyTorch DataLoader for sequence creation

Evaluation: Confusion Matrix, Classification Report, ROC-AUC, Precision-Recall Curve, Calibration Curve

🚀 Future Work
Integration with graph neural networks for relational fraud detection.

Federated learning for privacy-preserving fraud detection.

Contrastive pretraining for better temporal embeddings.

Full production integration of ASM with real-time inference optimization.

✨ “Elegant deep learning solutions for real-world fraud detection.”
