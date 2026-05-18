# 🌐 Multi-Purpose Edge AI Assistant — V2

> **Gemma 4 Hackathon Project** · Fully Tested on Google Colab · Powered by Gemma 4 (26B) + Unsloth

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)
[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![Gemma](https://img.shields.io/badge/Model-Gemma%204%2026B-orange.svg)](https://ai.google.dev/)
[![Gradio](https://img.shields.io/badge/UI-Gradio-yellow.svg)](https://gradio.app/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 🎯 What Is This Project?

This is a **single Jupyter notebook** that runs **6 different AI assistants** all in one place. You open it in Google Colab, run the cells in order, and you get a full **Gradio web dashboard** with all the tools ready to use.

It runs the **Gemma 4 model (26B parameters)** directly on a free Colab GPU using **Unsloth** for fast and memory-efficient loading. No expensive server needed. No paid subscription needed.

---

## 🧩 The 6 AI Assistants

### 📚 1. AI Tutor (Education)
Helps students learn any subject. You pick the topic, the subject, and how hard you want the explanation. It gives you a clear definition, a simple example, key points, and even a quick quiz at the end.

- **Subjects:** Math, Science, History, Geography, English, Computer Science
- **Levels:** Beginner, Intermediate, Advanced
- **Languages:** English, Hindi, Spanish, French
- **Also solves problems** step by step (great for math!)

### 🏥 2. Health Assistant (Healthcare)
Gives you general health information based on symptoms. It is **not a doctor**, but it helps you understand what might be going on and when you need to go to the hospital.

- Enter your symptoms, age, gender, and how long you've had them
- It checks for **emergency keywords** (like "chest pain") and tells you to call 911 immediately
- Paste a **medical report** and it explains it in plain, simple language

> ⚠️ For educational use only. Always see a real doctor for medical advice.

### 🚨 3. Disaster Response AI (Safety)
Gives you clear, step-by-step instructions for what to do during a disaster — floods, earthquakes, fires, hurricanes, tsunamis, and landslides.

- Tells you what to do **right now** (first 5 minutes)
- What **not** to do
- How to communicate and get help
- Special instructions if you have **children or elderly** people with you
- Also generates a **personalized emergency kit checklist** for your family

### 🗣️ 4. Local Language AI (Inclusivity)
Breaks language barriers. Translates and explains text into many languages. Also explains **government schemes** in simple language for people who may not be well-educated.

- **Languages:** Hindi, Spanish, French, Arabic, Bengali, Tamil, Telugu
- Explains **government programs** (like Ayushman Bharat) in the local language, simply
- Gives a glossary of key terms so nothing is confusing

### ✅ 5. AI Fact Checker (Trust & Safety)
Checks if a claim is true or false. It gives you a verdict, a confidence level, its reasoning, and tells you what to look for to verify it yourself.

- **Verdict types:** True / False / Partially True / Unverifiable
- Detects **red flags** in a claim (no source, all caps, emotional language, etc.)
- Also **debunks common myths** with full explanations (e.g., "We only use 10% of our brain")
- Categories: Health, Science, Politics, Finance, Technology, General

### 🌾 6. Smart Farming Assistant (Agriculture)
Helps farmers take care of their crops. You tell it what crop you're growing, what soil you have, and what season it is — and it gives you practical advice.

- Advice on **watering, fertilizing, spacing, and weather adaptation**
- Enter a crop problem (like "yellowing leaves") and get a diagnosis
- **Pest and disease identification** from symptoms — with both organic and chemical treatment options

---

## 🚀 How to Run (Step by Step)

> ⚠️ **Run cells in order — top to bottom. Do not skip any cell.**

### Step 1 — Open in Google Colab
Upload `Multi_Purpose_Edge_AI_V2_FIXED.ipynb` to [Google Colab](https://colab.research.google.com/).
Make sure to set the runtime to **GPU** (T4 is free and works great).

### Step 2 — Add Your Google API Key
1. Click the 🔑 **Secrets** icon in the left sidebar of Colab
2. Add a secret with the name: `GOOGLE_API_KEY`
3. Paste your key from [Google AI Studio](https://aistudio.google.com/) — it's free!

### Step 3 — Run the Cells in Order

| Cell | What It Does |
|------|-------------|
| **Cell 2** | Installs packages (smart — skips if already installed) |
| **Cell 3** | Imports libraries and connects to the API |
| **Cell 4** | Loads Gemma 4 (26B) model using Unsloth — takes 2–5 minutes |
| **Cell 5** | Tests the core AI engine — should show ✅ |
| **Cell 6** | Loads all 6 AI assistants |
| **Cell 7** | Builds and launches the Gradio dashboard |
| **Cell 8** | (Optional) Runs validation tests on all 12 features |

### Step 4 — Use the Dashboard
After Cell 7, you will see a **public Gradio link** like `https://xxxx.gradio.live`. Click it to open your AI dashboard in the browser!

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| 🤖 **Gemma 4 (26B) — `gemma-4-26b-a4b-it`** | Main language model for all 6 assistants |
| ⚡ **Unsloth** | Loads the model 2x faster with less GPU memory (4-bit quantization) |
| 🎨 **Gradio** | Creates the interactive web dashboard |
| 🔧 **Transformers + PyTorch** | Model loading and text generation pipeline |
| 🔑 **Google AI Studio API** | API access to Gemma and Gemini models |
| 💾 **BitsAndBytes** | 4-bit model quantization for efficient GPU usage |

---

## 📊 Features at a Glance

| Assistant | Input | Output | Emergency Mode |
|-----------|-------|--------|----------------|
| 📚 AI Tutor | Topic + level | Explanation + quiz | ❌ |
| 🏥 Health | Symptoms / report | Health info | ✅ Auto-detects |
| 🚨 Disaster | Disaster type | Step-by-step protocol | ✅ Always urgent |
| 🗣️ Language AI | Text / scheme name | Translation + explanation | ❌ |
| ✅ Fact Checker | Claim / myth | Verdict + reasoning | ❌ |
| 🌾 Smart Farming | Crop + symptoms | Advice + pest guide | ❌ |

---

## 📁 File Structure

```
Multi-Purpose-Edge-AI/
│
├── Multi_Purpose_Edge_AI_V2_FIXED.ipynb   # Main notebook — all 6 AI assistants + Gradio dashboard
└── README.md                               # This file
```

---

## 🔬 Validation Results

After running the notebook, Cell 8 runs **12 automated tests** — two per assistant. Here's what gets tested:

- ✅ Tutor explains a concept (Gravity)
- ✅ Tutor solves a math problem (2x + 5 = 15)
- ✅ Health checks symptoms (headache and fever)
- ✅ Health explains a medical report (blood sugar result)
- ✅ Disaster gives earthquake instructions
- ✅ Disaster generates an emergency kit checklist
- ✅ Language AI translates "Hello" to Hindi
- ✅ Language AI explains the Ayushman Bharat scheme
- ✅ Fact checker verifies "Earth is flat"
- ✅ Fact checker debunks "We use 10% of our brain"
- ✅ Farming gives rice crop advice
- ✅ Farming identifies a pest from symptoms

All 12 tests passed successfully in Google Colab (T4 GPU). ✅

---

## 💡 Important Notes

- **GPU required:** The Gemma 4 26B model needs a GPU. Use Colab's free T4 GPU.
- **First run takes longer:** Downloading the model takes 2–5 minutes the first time.
- **Gradio link expires:** The public Gradio link is valid for **1 week** from when you run it.
- **Privacy:** The notebook is designed to run locally on your Colab instance. Your data stays in your session.

---

## 🏆 Hackathon Submission

| Item | Detail |
|------|--------|
| **Event** | Gemma 4 Hackathon 2026 |
| **Model Used** | `google/gemma-4-26b-a4b-it` |
| **Platform** | Google Colab (T4 GPU, free tier) |
| **UI Framework** | Gradio 5.50.0 |
| **Key Feature** | 6 real-world AI tools in one notebook |
| **Tested** | ✅ Fully working — all 12 validation tests pass |

---

## ⚠️ Disclaimer

- The **Health Assistant** gives general information only. It is **not** a substitute for real medical advice. Always consult a qualified doctor.
- The **Fact Checker** is an AI tool. Always verify important information from trusted, official sources.
- The **Disaster Response** instructions are general guidelines. Follow official emergency services in your area.

---

## 📄 License

This project is open source under the [MIT License](LICENSE).

---

*🌐 Multi-Purpose Edge AI — Six tools, one notebook, zero cost.*
