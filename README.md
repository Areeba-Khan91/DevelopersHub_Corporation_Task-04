# 🏥 Developer Hub – Task 04

## **General Health Chatbot (Gemini + Flask + Ngrok + HTML UI)**

---

## 📌 **Task Overview**

The goal of this task is to build a **safe, AI-powered health information chatbot** using:

* **Gemini 2.5 Flash API**
* **Flask backend (Python)**
* **Ngrok tunnel for secure public access**
* **Frontend UI designed in HTML, CSS, and JavaScript**

This chatbot provides **general health information ONLY**, while following strict safety and medical guidelines.

---

## 🚀 **Technologies Used**

### **Backend**

* Flask
* Google-GenAI (Gemini API)
* PyNgrok
* Flask-CORS

### **Frontend**

* HTML
* CSS
* JavaScript (Fetch API)

---

## 🛠️ **Backend Setup (Flask + Gemini + Ngrok)**

### ✔ Install Required Libraries

```python
!pip install flask google-genai pyngrok
```

### ✔ Key Backend Features

* Flask REST endpoint `/chat`
* Ngrok public URL for connecting frontend from VS Code or browser
* Strict medical safety rules applied through a **System Prompt**
* Gemini 2.5 Flash used for generating AI responses
* CORS enabled for cross-origin access

### ✔ Safety System Prompt Rules

The chatbot must:

* NEVER diagnose diseases
* NEVER prescribe medication or dosage
* ALWAYS show a disclaimer at the beginning
* ALWAYS advise contacting a doctor for personal issues
* Maintain a friendly and supportive tone

### ✔ Error Handling Included For:

* Missing API Key
* Gemini API errors
* Ngrok failures
* User input errors

---

## 🧠 **How the Backend Works**

1. User sends a query → `/chat` endpoint
2. Flask forwards request to Gemini API
3. Gemini generates a **safe health response**
4. Flask sends response back as JSON
5. Ngrok exposes Flask server publicly

---

## 🌐 **Frontend (index.html)**

### ✔ UI Features

* Clean medical theme
* Chat layout with:

  * User messages
  * Bot messages
  * Typing animation
* Mobile-friendly responsive design
* Auto scrolling
* Safe reply formatting (pre-wrap)

### ✔ JavaScript Logic

* Sends user query to backend through Ngrok public URL
* Displays responses dynamically
* Shows typing indicator while waiting
* Proper error handling for API failures

---

## 🔗 **Connecting Frontend & Backend**

After starting Ngrok in Colab:

```
Your public URL: https://xxxxxx.ngrok-free.app
```

Insert this URL in:

```javascript
const REMOTE_BACKEND_URL = "YOUR_NGROK_PUBLIC_URL_HERE";
```

Example:

```javascript
const REMOTE_BACKEND_URL = "https://abcd1234.ngrok-free.app";
```

---

## ⚠️ **Important Security Notes**

* API key must NOT be hard-coded in production
* Use environment variables
* Ngrok URL changes each time, so update in frontend
* Flask debug mode should be OFF in production

---

## 🧪 **Testing the Chatbot**

Try questions like:

* "What are common causes of headaches?"
* "How can I improve sleep quality?"
* "Is walking daily good for health?"

The bot will respond with:

✔ General health knowledge
✔ Disclaimer
✔ Friendly tone
✔ Advice to consult a doctor

---

## 🎯 **What This Task Demonstrates**

* Backend API development
* Safe AI prompting
* Frontend-Backend integration
* Cloud tunneling (Ngrok)
* Error handling and production-style architecture
* Real-world deployment approach

---

## 📝 **Conclusion**

This task successfully builds a functional, safe, and user-friendly **AI Health Chatbot** using Gemini. It handles communication between a Flask server and a clean web interface through Ngrok, making it usable from any device.

This demonstrates strong skills in:

* Web development
* API integration
* AI systems
* UI design
* Application deployment

---

**Author:** Areeba Khan
**Internship:** Developer Hub
**Task:** 04 – Gemini Health Chatbot

![WhatsApp Image 2025-11-19 at 19 57 31](https://github.com/user-attachments/assets/525c362a-7c88-4a61-857d-0a16ce4448be)


![WhatsApp Image 2025-11-19 at 20 29 42](https://github.com/user-attachments/assets/021ecde8-13f9-40ba-bd05-2f0e7ec42d10)




