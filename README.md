# ISL Alphabet Data Generator 📸🤟

This project automates **data generation and augmentation** for Indian Sign Language (ISL) alphabet recognition. It provides two key processing pipelines:

1. **Background Replacement & Upscaling** – remove original backgrounds, add random new backgrounds, and enhance resolution.
2. **Image Sharpening** – apply Gaussian blur and unsharp masking to create sharper, more detailed training images.

These steps create a richer, more diverse dataset to improve the performance of deep learning models for ISL alphabet detection.

---

## 📂 Repository Contents

| File | Purpose |
|------|---------|
| **`change_bg.py`** | Removes backgrounds from ISL alphabet images, replaces them with random backgrounds, and upscales images using Real-ESRGAN for higher resolution. |
| **`image_sharpening.py`** | Sharpens the images produced by `change_bg.py` using Gaussian blur and unsharp masking to create a final, ready-to-train dataset. |

---

## ✨ Features

- **Automated Background Removal** – Uses `rembg` (AI background remover) to isolate sign images.
- **Random Background Addition** – Randomly selects new backgrounds from a dataset to increase visual diversity.
- **Image Upscaling** – Integrates [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) to enhance image resolution.
- **Sharpening & Edge Enhancement** – Uses OpenCV's Gaussian blur + unsharp masking for crisp, detailed images.
- **Zip Packaging** – Automatically zips processed datasets for easy download.

---

## 🏗️ Setup

### Prerequisites

- Python 3.7+
- Google Colab **or** a local machine with:
  - `pip`
  - GPU (recommended for Real-ESRGAN)

### Installation

Clone the repository:
```bash
git clone https://github.com/Palaksarna/isl-alphabet-data-generator.git
cd isl-alphabet-data-generator
```

Install dependencies (if running locally):
```bash
pip install rembg pillow onnxruntime gfpgan facexlib opencv-python
```

---

## 🧩 Workflow

### 1️⃣ Change Backgrounds

Run:
```bash
python change_bg.py
```

This will:
- Extract a Random Backgrounds zip and rename files for consistency.
- Extract an ISL Alphabet dataset zip (A–Z and 0–9 folders).
- Remove backgrounds from each image.
- Overlay random new backgrounds.
- Upscale results using Real-ESRGAN.
- Save the processed dataset to `/content/ISL_new` and zip it as `ISL_new.zip`.

**Input requirements:**
- `Random_background.zip` – a folder of random images to serve as new backgrounds.
- `isl_alphabets.zip` – the original ISL dataset (images of alphabets 0–9 and A–Z).

### 2️⃣ Image Sharpening

After background replacement, sharpen images:
```bash
python image_sharpening.py
```

This will:
- Extract the processed dataset (`ISL_new_alphabets.zip`).
- Apply Gaussian blur + unsharp masking to each image.
- Save the sharpened dataset to `/content/ISL_new_alphabets_sharp` and zip it.

---

## ⚙️ How It Works

### Background Replacement

1. `rembg` removes the original background.
2. A random background image from the background dataset is resized to match the sign image size.
3. A Gaussian-blurred alpha mask softly blends edges for natural results.

### Image Sharpening

1. **Gaussian Blur** smooths low-frequency areas.
2. **Unsharp Masking** boosts high-frequency edges:
   ```
   sharp = original + amount × (original - blurred)
   ```
3. Adjustable `amount` controls sharpening intensity:
   - `0.5` → subtle
   - `1.0` → balanced (default)
   - `1.5` → strong

---

## 📁 Directory Structure

```
isl-alphabet-data-generator/
├── change_bg.py              # Background replacement script
├── image_sharpening.py       # Image sharpening script
├── README.md                 # This file
└── requirements.txt          # Python dependencies
```

---

## 🎯 Usage Example

1. Prepare your datasets:
   - Place `Random_background.zip` in the project directory
   - Place `isl_alphabets.zip` in the project directory

2. Run background replacement:
   ```bash
   python change_bg.py
   ```

3. Run image sharpening:
   ```bash
   python image_sharpening.py
   ```

4. Your final processed dataset will be available as `ISL_new_alphabets_sharp.zip`

---

## 🛠️ Requirements

```txt
rembg
pillow
onnxruntime
gfpgan
facexlib
opencv-python
```

---

## 📊 Results

The pipeline produces:
- **Higher quality images** through Real-ESRGAN upscaling
- **Diverse backgrounds** to improve model generalization
- **Enhanced sharpness** for better feature detection
- **Ready-to-train datasets** in organized zip files

---

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) for image upscaling
- [rembg](https://github.com/danielgatis/rembg) for background removal
- OpenCV for image processing utilities

---

## 📞 Contact

**Palak Sarna** - [@Palaksarna](https://github.com/Palaksarna)

Project Link: [https://github.com/Palaksarna/isl-alphabet-data-generator](https://github.com/Palaksarna/isl-alphabet-data-generator)
