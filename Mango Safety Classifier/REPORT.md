# Project Report — Mango Safety Classifier

**Dataset source:** Images were sourced from the FruitVision dataset
(Bijoy, Tasnim, Awsaf & Hasan, 2025, Mendeley Data, DOI:
10.17632/xkbjx8959c.2), keeping only the "Fresh Mango" and
"Formalin-Mixed Mango" classes and discarding the "Rotten Mango" class,
which this task does not use. Images were split 70/15/15 into
train/validation/test sets by class.

**How to use:** Open the deployed Streamlit URL, upload or capture a
mango photo, and the model returns a predicted class — "formalin-treated"
or "naturally fresh" — with a confidence score for each.

**Challenges & solutions:** Fresh and formalin-treated mangoes can look
visually similar, so augmentation (rotation, zoom, brightness jitter) and
MobileNetV2 transfer learning were used to help the model generalize from
a limited dataset. Free-tier hosting memory limits were solved with a
lightweight backbone instead of a deeper network.

**Possible improvements:** Larger dataset, Grad-CAM explainability, and
validation against real formalin test-kit results.

---
*Dataset citation: Bijoy, Md Hasan Imam; Tasnim, Syeda Zarin; Awsaf, Syed
Ali; Hasan, Md Zahid (2025), "FruitVision: A Benchmark Dataset for Fresh,
Rotten, and Formalin-mixed Fruit Detection", Mendeley Data, V2, doi:
10.17632/xkbjx8959c.2. License: CC BY-NC-ND 4.0.*
