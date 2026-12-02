# Hi, I'm Sri Godugu

PhD Researcher, Electrical & Computer Engineering  
Wayne State University

**Research Interests:**  
ML & Deep Learning Researcher | Computer Vision | Multimodal Representation Learning | Autonomous Perception | Applied AI

---

## About
I am a PhD researcher working on robust perception systems for autonomous vehicles under challenging weather conditions.  
-	Research focuses on AI under uncertainty, Sensor Fusion, Robustness in safety critical systems, Multimodal Perception, Generative Modeling, Representation Learning and 3D Reconstruction.
-	Experienced in designing novel architectures, conducting large-scale experiments, and translating research into production-ready systems. Strong background in deep learning and multimodal architectures. Peer reviewed 10+ conference/journal papers in ML/CV.
-	I approach problems from a **systems perspective**, designing end-to-end pipelines that combine modeling, evaluation, and real-world validation. My research explores how to make perception/AI systems more reliable, interpretable, and deployable in safety-critical environments. 

---

## Research Themes
- Multimodal sensor fusion (Camera, LiDAR, Radar) for autonomous perception  
- Reliability-aware and weather-adaptive fusion strategies  
- Sensor restoration and regeneration using deep learning  
- Multi-task perception with HydraNet-style architectures  

---

## Current Work
- **Clear-Gen** — Deep Learning-Driven Perception for Multimodal Sensor Fusion in Challenging Weather  
- Dynamic sensor prioritization and restoration-guided fusion  
- Thesis-driven framework combining perception, restoration, and uncertainty awareness  

---

## Featured Projects

### Multimodal Fusion & Robust Perception
🔹 Clear-Gen: Multimodal Reconstruction for Robust Perception
- Deep learning framework to reconstruct clean visual representations from degraded camera inputs using LiDAR BEV and radar   👉 [View Repository](https://github.com/sri-godugu/clear-gen-multimodal-reconstruction)

🔹 HydraNet Multitask Learning
- Multi-head perception (detection, segmentation, depth, localization) 👉 [View Repository](https://github.com/sri-godugu/multitask-learning-and-sensor-fusion-using-hydranets)

🔹 Sensor Fusion Benchmarking
- Evaluating robustness under weather corruptions 👉 [View Repository](https://github.com/sri-godugu/weather-robustness-benchmark)

---

### Tracking & State Estimation
🔹 Multi-Object Tracking (DeepSORT-style)
- Tracking pipeline combining motion (Kalman filter) and appearance embeddings for robust identity tracking under occlusion 👉 [View Repository](https://github.com/sri-godugu/multi-object-tracking-motion-appearance-fusion)

🔹 MDP + Kalman Filtering
- Decision instability under perception uncertainty 👉 [View Repository](https://github.com/sri-godugu/mdp-kf-uncertainty)

---

### 3D Perception & Geometry
🔹 Visual Odometry (SLAM)
- Feature-based visual odometry using ORB + RANSAC + pose estimation  
- Robust localization under noisy feature correspondences 👉 [View Repository](https://github.com/sri-godugu/visual-odometry-pose-estimation)

🔹 Multi-View 3D Reconstruction (SfM)
Structure-from-Motion pipeline for reconstructing 3D scenes from multi-view images  
- Feature matching, triangulation, bundle adjustment 👉 [View Repository](https://github.com/sri-godugu/multi-view-3d-reconstruction)

---

### Multimodal & Foundation Models
🔹 Gen-Align
- JAX/Flax framework for aligning generative models (SFT, RLHF, DPO) 👉 [View Repository](https://github.com/sri-godugu/gen-align)

🔹 VLM Prompting Toolkit
- Benchmarking prompting strategies across GPT-4o, LLaVA, BLIP-2 👉 [View Repository](https://github.com/sri-godugu/vlm-prompting-toolkit)

---

### Audio & NLP systems
🔹 Speech Recognition Pipeline
- Whisper-based real-time transcription 👉 [View Repository](https://github.com/sri-godugu/speech-recognition-transcription-pipeline)

🔹 Neural TTS
- VITS-style text-to-speech with speaker conditioning 👉 [View Repository](https://github.com/sri-godugu/neural-tts-audio-generation)

---

## Publications
- S. A. Godugu, "The Static Fusion Paradox: A Degradation-Centric Survey of Multimodal Perception in Adverse Weather," 2026 IEEE Intelligent Vehicles Symposium (IV), Plymouth, MI, USA, 2026, pp. 2075-2081, doi: 10.1109/IV66570.2026.11624098. keywords: {Meteorology;Modeling;Weather;Weathering;Degradation;Image sensors;Printing;Architecture;Computer architecture;Sensor fusion;Autonomous vehicles;multimodal sensor fusion;adverse weather;deep learning;LiDAR;camera;radar;perception;asymmetric degradation;weather-adaptive fusion;attention mechanisms;generative restoration}
  
- *When Does Test-Time Adaptation Help? The Synthetic-to-Real Gap in Urban Driving Segmentation* - Accepted as **Spotlight** @WACVW IEEE/CVF 2027.
  
  TTA is usually validated on synthetic corruptions as a stand-in for real weather. The question is whether those gains hold up in real fog, rain, snow and night driving.
Key takeaways:
🔹 At matched difficulty, all 7 real adverse conditions receive 2.4–5.4 mIoU less benefit than synthetic trends promise.
🔹 The model can still adapt (+5.8 mIoU when supervised) — it's the unsupervised signal that fails, even making real fog worse.
🔹 Adapt-or-not gates tuned on synthetic data never learn to abstain; calibrate them on real conditions instead.
For anyone benchmarking TTA on natural shifts, the full suite is open: https://github.com/sri-godugu/tta-wacv2027

- *The Architectural Parity Principle: Understanding Cross-Modal Correspondence in Multi-Modal Fusion* - ECCV 2026 (Under Review)
- *The Reliability Prior — Reliability under Uncertainty must precede Optimization* — ICML 2026 (Positive Reviews)


---

## ⚙️ Tech Stack
Python | PyTorch | JAX | OpenCV | CUDA | C++

---

## Links
- GitHub: https://github.com/sri-godugu  
- LinkedIn: https://www.linkedin.com/in/sri-alekhya-g/ 
- Email: srialekhyag@gmail.com / hc0327@wayne.edu
