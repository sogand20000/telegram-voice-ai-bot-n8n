# 🤖 Telegram Bi-Directional Voice Bot (n8n + Gemini)

## 🌟 Project Overview
<img width="1690" height="522" alt="image" src="https://github.com/user-attachments/assets/d6595fc3-2c99-4aa1-9f79-617f103ff394" />

This repository contains an **n8n workflow** designed to power a Telegram bot capable of true **bidirectional voice interaction**.

The project demonstrates a solution for integrating AI models (Gemini) for both Speech-to-Text (STT) and Text-to-Speech (TTS) capabilities within a single, scalable automation architecture.

### Key Value Proposition:

* **Bidirectional Communication:** Handles both text and voice input/output seamlessly.
* **Data Standardization:** Solves the challenge of raw API audio output by generating industry-standard WAV headers.
* **Production Readiness:** Showcases how combining **Low-Code** (n8n) and **Custom Code** (JavaScript) creates a robust and standardized architecture.

## 📐 Workflow Architecture

The automation pipeline is built around three distinct stages: Input Processing, AI Generation, and Output Standardization.

### 1. Input Processing (STT)

| Component | Function |
| :--- | :--- |
| **Telegram Trigger** | Receives messages (voice or text). |
| **Transcribe (Gemini)** | Voice messages are converted to text using the **Gemini API (STT)**. |

### 2. AI Generation

* **AI Agent (Gemini Chat):** The transcribed text is sent to a lightweight **Gemini Chat Model**.
* The model is instructed via a System Message to generate **concise and brief** responses, prioritizing speed and minimizing the risk of TTS service timeouts/truncation.

### 3. Output Standardization (TTS)

This is the most critical part of the workflow, dedicated to solving audio format compatibility for Telegram.

| Component | Function |
| :--- | :--- |
| **HTTP Request** | Sends the AI-generated response text to the `gemini-2.5-flash-preview-tts` service. **Output is raw PCM audio without a header.** |
| **Code Node (JavaScript)** | **The Core Fix.** A custom function is executed to prepend a proper **44-byte WAV header** to the raw PCM data. This transforms the raw data into a standard, readable **WAV** file format. |
| **Convert to File** | The standardized WAV file is converted to **OGG/Opus**, which is the required and preferred compressed format for sending voice messages back to Telegram. |

---

## 💡 Technical Highlights: The Standardization Challenge

The primary challenge was the incompatibility between the raw audio output from the TTS service and the requirement of Telegram.

* **Problem:** The TTS service returned only raw audio bytes (PCM).
* **Solution:** A custom **JavaScript (Node.js)** step was implemented to manually construct and inject the **WAV RIFF header**. This ensures that subsequent automation steps can correctly identify, process, and compress the audio file, enabling a **fully standardized and production-ready** audio output pipeline.

This project serves as a practical example of **Integration and Standardization** in automation architecture, directly applicable to teams managing complex data transformations and API orchestration.

## ⚙️ Prerequisites

To run this workflow, you will need:

* An active **n8n** instance.
* Access to the **Google Gemini API** (for STT and TTS).
* A configured **Telegram Bot** token.
