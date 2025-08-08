# 🚘 Distynt — Real-Time Car Distance Estimator

**Distynt** is a mobile-optimized, real-time car distance estimation system that uses a hybrid ensemble of **YOLOv8 (ONNX)**, **Depth Anything V2**, **MiDaS**, and **ARCore/ARKit** to accurately measure how far a car is from the camera — using just a browser.

> 💡 Built for browser. Calibrated for clarity. Designed for distance.

---

## 🔍 Key Features

- ✅ **Car Detection** using YOLOv8 (ONNX)
- ✅ **Depth Estimation** using Depth Anything V2 & MiDaS
- ✅ **Mobile-Ready Interface** in pure HTML + JavaScript
- ✅ **Real-Time Alerts** when distance is too close / far
- ✅ **Supports ARCore/ARKit** on smartphones for enhanced accuracy
- ✅ **Lightweight Deployment** (no server needed!)

---

## 🧠 Tech Stack

| Component        | Tech Used                              |
|------------------|----------------------------------------|
| Car Detection    | [YOLOv8 (ONNX)](https://github.com/ultralytics/ultralytics) |
| Depth Mapping    | [Depth Anything V2](https://github.com/LiheYoung/Depth-Anything) |
| Depth Refinement | [MiDaS](https://github.com/isl-org/MiDaS) |
| HTML Interface   | Pure HTML + JS + CSS                   |
| AR Integration   | ARCore (Android), ARKit (iOS)          |

---

## 📦 Installation

```bash
# Clone the repo
git clone https://github.com/agdanish/Distynt.git
cd Distynt

# (Optional) Create virtual environment
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows

# Install required packages
pip install -r requirements.txt
```

---

## 📁 Directory Structure

```
Distynt/
├── index.html              # Mobile-ready UI
├── models/
│   ├── best.onnx           # YOLOv8 model
│   ├── depth_anything_v2.pth
│   └── midas_v21_small_256.pt
├── js/
│   ├── yolo.js
│   ├── depth_anything.js
│   └── arcore_integration.js
├── css/
│   └── styles.css
└── README.md
```

---

## 🚀 Usage

1. Open `index.html` on your smartphone or browser
2. Allow camera access
3. Point at a car
4. See the real-time distance with visual feedback  
   🟥 Too Close  🟩 Ideal Range  🟦 Too Far

---

## ⚙️ Calibration

Before real-time use:

- Open `calibration.html`
- Place an object at a known distance
- Adjust pixel-to-meter mapping using observed depth values

---

## 📱 Mobile Compatibility

| Feature          | Supported |
| ---------------- | --------- |
| Android (ARCore) | ✅         |
| iOS (ARKit)      | ✅         |
| Chrome / Safari  | ✅         |
| Works Offline    | ✅         |

---

## 📄 License

This project is licensed under the [Apache 2.0 License](LICENSE).

---

## 👨‍💻 Author

**Danish A. G.**  
AI Engineer & Researcher  
📫 [LinkedIn](https://www.linkedin.com/in/xzashr)

---

## 🌟 Star the repo if you like it!

> “Measuring distance shouldn't require fancy Lidar — just smart AI.”
