# CIFAR-10 Image Classification with Custom CNN

PyTorch ile sıfırdan tasarlanmış CNN modeli kullanarak CIFAR-10 görüntü sınıflandırma.

## 📊 Sonuçlar

| Metric | Value |
|--------|-------|
| Dataset | CIFAR-10 (10 sınıf) |
| Model | Custom CNN |
| Val Accuracy | ~87% |
| Epochs | 20 |

## 🏗️ Model Mimarisi

- **Block 1:** Conv2d(3→64) → BatchNorm → ReLU → Conv2d → BatchNorm → ReLU → MaxPool → Dropout(0.3)
- **Block 2:** Conv2d(64→128) → BatchNorm → ReLU → Conv2d → BatchNorm → ReLU → MaxPool → Dropout(0.2)
- **Block 3:** Conv2d(128→256) → BatchNorm → ReLU → Conv2d → BatchNorm → ReLU → MaxPool → Dropout(0.2)
- **Classifier:** Flatten → Linear(4096→512) → ReLU → Linear(512→10)


## 🛠️ Gereksinimler

torch torchvision

## 🚀 Kullanım

Jupyter Notebook'u açıp hücreleri sırayla çalıştırın.

## 📝 Data Augmentation

- RandomHorizontalFlip
- RandomCrop (padding=4)
- Normalize

## 👤 Yazar

Emir - 2026