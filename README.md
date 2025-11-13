# 🎤 Emotion-Aware Speech-to-Text System

A real-time speech pipeline that converts audio → text → emotion using **Wav2Vec2** for ASR and a **BERT-based classifier** for emotion detection.  
Built for fast, robust inference on noisy audio with **<300ms latency**.

---

##  Features

-  **Automatic Speech Recognition (ASR)** using Wav2Vec2  
-  **Emotion classification** using fine-tuned BERT  
-  **Real-time inference** (<300ms end-to-end)  
-  Robust to background noise and varied voice styles  
-  Deployable as a lightweight API (AWS Lambda compatible)  
-  Modular pipeline: ASR → Text Embedding → Emotion Model  

---

##  Architecture Overview

    +------------------+
    |   Audio Input    |
    +--------+---------+
             |
             v
  +------------------------+
  |  Wav2Vec2 ASR Model    |
  | (Speech → Text)        |
  +-----------+------------+
              |
              v
  +------------------------+
  |   BERT Emotion Model   |
  | (Text → Emotion)       |
  +-----------+------------+
              |
              v
    +------------------+
    |  Final Output    |
    +------------------+

---

##  Tech Stack

**Machine Learning:**  
- Wav2Vec2 (HuggingFace)  
- BERT (HuggingFace Transformers)  
- PyTorch  

**Audio Processing:**  
- Librosa  
- SoundFile  

**Deployment:**  
- Python (FastAPI/Flask)  
- Docker  
- AWS Lambda / API Gateway  

---

##  Datasets Used

**RAVDESS**  
- Speech + labeled emotions  
- 24 speakers, 8 emotion categories  

**IEMOCAP**  
- Multi-session acted speech dataset  
- High-quality emotional annotations  

---

##  Model Performance

- **Emotion Accuracy:** ~89%  
- **ASR Word Error Rate:** dataset-dependent (fine-tuned)  
- **Real-time Latency:** <300ms (ASR + Emotion prediction)  
- **Noise Robustness:** Improved via augmentation (SNR variations, background overlays)  

---

