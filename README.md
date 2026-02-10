# 👁️ Haar-Eye Detector

A mini **computer vision** project that detects the **eye region in a face image** using classic techniques — no deep learning, just smart math 🧠

---

## ✨ What I built
- Implemented **Integral Images (Summed-Area Tables)**
- Computed **rectangle pixel sums in O(1)** time
- Designed a custom **Haar-like contrast kernel**
- Scanned face images to **locate and crop the eye region**

The Haar-like feature exploits natural brightness differences between the **forehead, eyebrows, and eyes**.

---

## 🧠 How it works (very briefly)
1. Convert image to grayscale  
2. Build the integral image  
3. Slide a Haar-like kernel over the image  
4. Pick the location with the highest contrast score  
5. Crop the detected eye region 👀

---

## 🛠️ Tech used
- Python  
- NumPy  
- Pillow / OpenCV  

---

## 🎯 Output
- Detected eye position  
- Cropped eye-region image

---

Classic CV. Fast math. Clean logic. 🚀
