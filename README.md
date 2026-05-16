# 🧠 Handwritten Digit Recognition using MLP on MNIST
### Neural Networks Project — PyTorch

---

## 📌 Project Overview

This project builds a **Multi-Layer Perceptron (MLP)** neural network to classify handwritten digits (0–9) from the **MNIST dataset**. Two experiments are conducted to compare the effect of different activation functions and network sizes on model performance.

**Problem:** Computers cannot intuitively understand handwritten digits. A human-written "7" can look very different from person to person.

**Solution:** Train a neural network on 70,000 labeled digit images so it learns to recognize patterns and generalize to unseen handwriting.

---

## 📁 Project Structure

```
mnist-mlp/
│
├── mnist_mlp.py          # Main training & evaluation script
├── data/                 # Auto-downloaded MNIST dataset
└── README.md             # Project documentation
```

---

## 📊 Dataset: MNIST

| Split       | Samples |
|-------------|---------|
| Train       | 48,000  |
| Validation  | 12,000  |
| Test        | 10,000  |
| **Total**   | **70,000** |

- Image size: **28 × 28 pixels** (grayscale)
- Classes: **10** (digits 0–9)
- Normalization: pixel values scaled to `[-1, 1]`

---

## ⚙️ Requirements

```bash
pip install torch torchvision matplotlib pandas numpy scikit-learn
```

---

## 🔬 Experiments

### Experiment 1 — ReLU + 128 Neurons

```
Input (784)  →  Linear(784→128)  →  ReLU  →  Dropout(0.2)
             →  Linear(128→64)   →  ReLU
             →  Linear(64→10)    →  Output
```

| Hyperparameter  | Value           |
|-----------------|-----------------|
| Activation      | ReLU            |
| Hidden Layer 1  | 128 neurons     |
| Hidden Layer 2  | 64 neurons      |
| Dropout         | 0.2             |
| Optimizer       | Adam (lr=0.001) |
| Epochs          | 7               |

---

### Experiment 2 — Sigmoid + 256 Neurons

```
Input (784)  →  Linear(784→256)  →  Sigmoid  →  Dropout(0.2)
             →  Linear(256→128)  →  Sigmoid
             →  Linear(128→10)   →  Output
```

| Hyperparameter  | Value           |
|-----------------|-----------------|
| Activation      | Sigmoid         |
| Hidden Layer 1  | 256 neurons     |
| Hidden Layer 2  | 128 neurons     |
| Dropout         | 0.2             |
| Optimizer       | Adam (lr=0.001) |
| Epochs          | 7               |

---

## 📈 Results

| Experiment    | Activation | Neurons | Test Accuracy | Test Loss |
|---------------|------------|---------|---------------|-----------|
| Experiment 1  | ReLU       | 128     | 96.14%        | 0.1146    |
| Experiment 2  | Sigmoid    | 256     | **96.82%**    | **0.1015** |

> ✅ **Experiment 2** achieved better accuracy and lower loss, primarily due to the larger network capacity (more neurons), which allowed the model to learn more complex features.

---

## 🔍 Key Differences & Analysis

| Aspect            | Exp 1 (ReLU + 128)        | Exp 2 (Sigmoid + 256)    |
|-------------------|---------------------------|--------------------------|
| Network Size      | Smaller                   | Larger (+2× neurons)     |
| Activation Range  | [0, ∞)                    | (0, 1)                   |
| Training Speed    | Faster                    | Slightly slower          |
| Gradient Flow     | Strong (no saturation)    | Can saturate             |
| Final Accuracy    | 96.14%                    | 96.82%                   |

**Why did Experiment 2 win?**
The doubling of neurons (128→256, 64→128) gave the network significantly more capacity to learn digit features. While Sigmoid is generally slower due to vanishing gradient issues, the use of the **Adam optimizer** mitigated this, and the network depth (only 2 hidden layers) was shallow enough for Sigmoid to work effectively.

---

## 🧪 Evaluation Metrics

- **Accuracy** — percentage of correctly classified digits
- **Loss** — Cross-Entropy loss measuring prediction confidence
- **Classification Report** — Per-class Precision, Recall, and F1-Score
- **Confusion Matrix** — Visual breakdown of predictions vs. true labels

---

## 🏃 How to Run

```bash
python mnist_mlp.py
```

The script will:
1. Download the MNIST dataset automatically
2. Display sample training images
3. Train both models for 7 epochs each
4. Print per-epoch training & validation metrics
5. Evaluate both models on the test set
6. Display comparison table, classification report, and visualizations

---

## 📉 Training Curves

Training and validation loss/accuracy curves are plotted for both experiments to monitor learning behavior and detect overfitting.

---

## 👨‍💻 Technologies Used

| Tool        | Purpose                    |
|-------------|----------------------------|
| Python      | Programming language       |
| PyTorch     | Neural network framework   |
| torchvision | MNIST dataset & transforms |
| scikit-learn| Evaluation metrics         |
| matplotlib  | Plotting & visualization   |
| pandas      | Results comparison table   |

---

## 📌 Conclusion

Both MLP architectures achieve **over 96% accuracy** on the MNIST test set, demonstrating that even simple fully-connected networks can solve handwritten digit recognition effectively. Experiment 2's larger network yielded a slight but consistent improvement, highlighting the importance of **network capacity** in classification tasks.

---

*Project completed successfully ✅*
