# 📊 Starbucks Finance – MultiModal RAG System

## Overview

Starbucks Finance is a **multimodal Retrieval-Augmented Generation (RAG) system** designed to help financial analysts quickly retrieve and synthesize information from two primary sources:

- **Earnings call audio transcriptions**
- **Financial reports in PDF format**

By combining **textual embeddings** from transcribed calls with **visual embeddings** from PDF pages, the system provides **concise, context-rich answers** to specific financial queries.

This project demonstrates how **AI-powered multimodal retrieval** can improve the speed and accuracy of financial analysis.

---

## ✨ Features

- 🎙️ **Audio Transcription**: Automatically transcribes earnings call audio using [OpenAI Whisper](https://github.com/openai/whisper).
- 📄 **PDF Processing**: Converts financial reports into images for embedding and retrieval.
- 🔎 **Embedding & Retrieval**:
  - Text chunks from transcriptions are embedded using `SentenceTransformer (clip-ViT-B-32)`.
  - PDF pages are converted into images and embedded for comparison with textual queries.
- 🤖 **Query Handling**:
  - Retrieves the most relevant transcription segments.
  - Retrieves related PDF pages.
- 🧠 **Response Generation**:
  - Combines text + images into a well-rounded answer.
  - Uses OpenAI GPT models to generate concise, expert-level financial responses.

---

## 🛠️ Tech Stack

- **Python** (Google Colab environment)
- **OpenAI Whisper** – audio transcription
- **SentenceTransformers (CLIP)** – embeddings for text & images
- **pdf2image + Pillow** – PDF to image conversion
- **LangChain + OpenAI API** – generative response system
- **scikit-learn** – cosine similarity for retrieval

---

## 📂 Project Structure

```
├── transcript/                  # Saved audio transcriptions
├── images/                      # PDF pages converted to images
├── starbucks-q3.mp3             # Sample earnings call audio
├── 3Q24-Earnings-Release.pdf    # Sample financial report
├── notebook.ipynb               # Main implementation notebook
└── README.md                    # Project documentation
```

---

## 📊 Example Workflow

1. Upload an **earnings call audio file** (`.mp3`).
2. Upload a **financial report PDF**.
3. The system:
   - Transcribes audio → chunks → embeddings.
   - Converts PDF → images → embeddings.
   - Computes similarity between query and embeddings.
   - Retrieves top relevant text + images.
   - Generates a concise financial answer using GPT.

---

## 🧪 Sample Query

```python
query = "What are the short-term risks for the company?"
```

The system retrieves:

- Relevant **transcription segments** mentioning risks.
- Related **PDF pages** with financial risk disclosures.
- Combines them into a **context-rich answer**.

---

## 📈 Outcome

This project improves:

- **Speed** of financial analysis
- **Accuracy** of query responses
- **Contextual richness** by combining text + visuals

Analysts can now ask **specific financial questions** and receive **precise, multimodal answers**.

---

## 🤝 Contributing

Contributions are welcome!  
Feel free to open issues or submit pull requests to enhance functionality, add new features, or improve documentation.

---

## 📜 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

Would you like me to also create a **shorter version** of the README (like a one-page quickstart) for people who just want to run the notebook without reading all the details?
