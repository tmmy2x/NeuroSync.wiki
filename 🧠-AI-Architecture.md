# 🧠 AI Architecture Overview

NeuroSync blends emotional intelligence with LLM-backed task planning.

## 📊 Multi-Modal Emotion Detection

| Input         | Method                          |
|---------------|----------------------------------|
| Text input    | Sentiment analysis (custom BERT) |
| Facial cues   | Lightweight emotion CNN model    |
| Voice tone    | Spectrogram + emotion classifier |

## 🔁 Planning Engine

- Uses `Langchain` + OpenAI for dynamic task chain generation
- Context includes:
  - Emotional state
  - Task complexity
  - Past completion patterns
  - Current workload and burnout level

## 🧠 AI Stack

- OpenAI GPT-4 + embeddings
- Langchain for prompt orchestration
- Custom NLP for emotion tracking
- Vector DB (e.g. Chroma or FAISS)
