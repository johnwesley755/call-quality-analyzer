# Call Quality Analyzer – ConversAIlabs Internship Assignment

This repository contains the implementation of the **Call Quality Analyzer**, developed as part of the Full Stack Development internship assignment at **ConversAIlabs**.

## 📋 Assignment Overview

The goal of this project is to build a system that analyzes a sales call recording and provides actionable insights. The system is designed to handle poor audio quality, process the audio efficiently within 30 seconds, and work on the free tier of Google Colab.

### Features implemented:
1. **Talk-time ratio** – Percentage of time each participant spoke.
2. **Number of questions asked** – Detects how interactive the conversation was.
3. **Longest monologue duration** – Identifies periods of extended speech.
4. **Call sentiment** – Analyzes whether the conversation tone is positive, negative, or neutral.
5. **Actionable insight** – Provides recommendations based on the conversation.
6. **Bonus** – Identifies sales representative and customer segments.

The solution is optimized to work with the provided test video ([YouTube link](https://www.youtube.com/watch?v=4ostqJD3Psc)).

---

## 🚀 Approach

The solution leverages the following tools and techniques:

- **Python libraries** such as `whisper`, `librosa`, `textblob`, `scikit-learn`, and `numpy` for audio processing and natural language analysis.
- **YouTube audio extraction** using `yt-dlp`.
- **Speech-to-text transcription** using OpenAI’s Whisper model (tiny version for faster processing).
- **Text analysis** to detect questions, calculate talk-time ratios, and assess sentiment.
- **Heuristics-based speaker identification** to differentiate between the sales representative and customer.
- **Performance optimizations** to ensure the system runs within the constraints of the free Colab environment.

The code is structured into separate functions with detailed comments explaining each step.

---

## 📂 Files in this Repository

- `john_wesley.ipynb` – The main Colab notebook with all implemented functionalities.
- `README.md` – This explanation of the project, usage, and approach.

---

## ✅ How to Run

1. Open the notebook in **Google Colab**.
2. Install the required libraries using the provided commands.
3. Run all cells in order.
4. The final output will display talk-time ratios, questions count, longest monologue, sentiment, and actionable insight.
5. The notebook is designed to process the provided test video efficiently.

---

## 📌 Notes

- The solution is tested on the free Google Colab environment.
- The transcription and analysis are optimized for speed and robustness against poor audio quality.
- The code includes clear comments explaining each part for better understanding.

---

## 📧 Contact

For any questions, feel free to contact:

**John Wesley**  
GitHub: [https://github.com/johnwesley755](https://github.com/johnwesley755)

---
