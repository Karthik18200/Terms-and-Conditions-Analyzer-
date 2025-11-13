

# **T&C Analyzer – Intelligent Legal Text Summarization Tool**

**T&C Analyzer** is a Chrome extension paired with a FastAPI backend that helps users interpret lengthy Terms & Conditions documents.
The system processes large blocks of legal text, generates clear summaries, and highlights clauses that may involve risks or sensitive conditions. It is designed to improve user awareness and simplify decision-making.

---

## **Key Capabilities**

* Automated summarization of extensive T&C content
* Detection of potentially risky or privacy-related statements
* Minimalistic and user-focused Chrome extension interface
* Low-latency backend built using FastAPI
* NLP transformer model for text understanding and risk identification
* Supports long-form and unformatted input text
* Smooth integration between frontend and backend

---

## **System Workflow**

```
User → Chrome Extension → FastAPI Service → NLP Model → Response
```

### **Extension**

* Popup interface for entering or pasting text
* Script to communicate with the backend
* Built on Manifest V3

### **Backend**

* REST API endpoints using FastAPI
* Transformer-based summarization and classification
* Utility functions for text preprocessing
* CORS enabled for extension communication

---

## **Directory Layout**

```
tandc-analyzer/
│
├── chrome-extension/
│   ├── manifest.json
│   ├── popup.html
│   ├── popup.js
│   └── styles.css
│
├── backend/
│   ├── main.py
│   ├── model.py
│   ├── requirements.txt
│   └── utils/
│
└── README.md
```

---

## **Technology Used**

### **Frontend**

* HTML
* CSS
* JavaScript
* Chrome Extension (MV3)

### **Backend**

* Python
* FastAPI
* Uvicorn
* Transformers
* Pydantic

---

## **Setup Instructions**

### **Backend**

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

### **Chrome Extension**

1. Open Chrome and go to `chrome://extensions/`
2. Turn on **Developer Mode**
3. Select **Load Unpacked**
4. Choose the `chrome-extension` directory

---

## **Endpoints Provided**

### **POST /summarize**

Produces a concise summary from the provided T&C input.

### **POST /risk-analysis**

Highlights risk-related statements with explanations.

---

## **Upcoming Improvements**

* Automatic scraping of visible webpage content
* Exportable summary reports (PDF)
* Context menu shortcut for quicker access
* User workspace for saving previous analyses

---

## **Author**

**Karthik C**
Information Science Engineering Student
Focused on **AI, backend system development, and cloud technologies**.

