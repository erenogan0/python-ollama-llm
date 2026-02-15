# 🤖 PyQt6 & Ollama Local AI Chatbot / Code Analyzer

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyQt6](https://img.shields.io/badge/PyQt6-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)

[EN] A sophisticated desktop application built with Python and PyQt6 that serves as both a private chatbot and a powerful code analysis tool using local LLMs.

[TR] Python ve PyQt6 ile geliştirilmiş, yerel dil modellerini kullanarak hem asistanlık yapan hem de kod analizi yapabilen gelişmiş bir masaüstü uygulamasıdır.

---

## 🇺🇸 English Description

This project provides a seamless environment where you can chat with AI and get deep technical insights into your code without compromising data privacy. By leveraging the **Ollama** API (Qwen2 model), everything runs 100% locally on your machine.

### ✨ Key Features
* **Modern GUI:** A user-friendly desktop interface designed with **PyQt6**.
* **Code Analysis Module:** A dedicated panel to analyze, debug, and suggest improvements for your code.
* **Smart Formatting:** Automatic rendering of code blocks using custom HTML/CSS and Regex.
* **100% Privacy:** No data leaves your hardware; conversations are not sent to the cloud.

### 🚀 Installation & Usage
1.  **Install Ollama:** Download from [ollama.com](https://ollama.com).
2.  **Pull the Model:** Run `ollama pull qwen2:1.5b` in your terminal.
3.  **Install Dependencies:** ```bash
    pip install -r requirements.txt
    ```
4.  **Run the App:** ```bash
    python main.py
    ```

---

## 🇹🇷 Türkçe Açıklama

Bu uygulama, veri gizliliğinden ödün vermeden yapay zeka ile sohbet edebileceğiniz ve kodlarınız hakkında teknik analizler alabileceğiniz bir masaüstü ortamı sunar. **Ollama** altyapısını (Qwen2 modeli) kullanarak tüm işlemleri internete ihtiyaç duymadan kendi donanımınızda gerçekleştirir.

### ✨ Öne Çıkan Özellikler
* **Modern Arayüz:** **PyQt6** ile tasarlanmış, şık ve kullanıcı dostu masaüstü arayüzü.
* **Kod Analiz Modülü:** Kod parçalarını analiz eden, hataları bulan ve iyileştirme öneren özel panel.
* **Akıllı Formatlama:** Regex ve HTML/CSS ile kod bloklarının renkli ve düzenli gösterimi.
* **Tam Gizlilik:** Hiçbir veri buluta gönderilmez, her şey yerel makinenizde kalır.

### 🚀 Kurulum ve Çalıştırma
1.  **Ollama'yı Kurun:** [ollama.com](https://ollama.com) adresinden indirin.
2.  **Modeli İndirin:** Terminale `ollama pull qwen2:1.5b` yazın.
3.  **Kütüphaneleri Yükleyin:** ```bash
    pip install -r requirements.txt
    ```
4.  **Uygulamayı Başlatın:** ```bash
    python main.py
    ```