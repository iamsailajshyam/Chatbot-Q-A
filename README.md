# **🔍 Chat Search - AI-Powered Chat Retrieval System**

🚀 **Chat Search** is an AI-powered system developed by **Sailaj** that allows users to **search, retrieve, and display past chat conversations** efficiently. It uses **ChromaDB** for fast search operations and integrates AI-based responses for a smooth and intelligent user experience.

---

## **📌 Features**

✅ **Search Chats Instantly** – Retrieve past conversations using **keyword-based search**
✅ **AI-Powered Interaction** – Integrated with **Gemini AI** for smart responses
✅ **YouTube Transcript Search** – Supports Q&A from **YouTube video transcripts**
✅ **Streamlit UI** – Clean and interactive **web-based interface**
✅ **Persistent Storage** – Efficient chat storage using **ChromaDB**

---

## **🛠️ Tech Stack**

* **Python 3.12+** 🐍
* **Streamlit** 🎨
* **ChromaDB** 🔍
* **Gemini AI** 🤖

---

## **📂 Project Structure**

```
Searcher-in-Chatbot/
│── chroma_db_/          
│── data/
│   ├── search.py        
│   ├── store.py         
│── design/
│   ├── bar.py           
│   ├── chat.py          
│   ├── display_chat.py  
│   ├── gemini.py        
│   ├── youtube_qna.py   
│── app.py               
│── requirements.txt     
│── .gitignore           
│── README.md            
```

---

## **🚀 Installation & Setup**

### **1️⃣ Clone the Repository**

```bash
git clone https://github.com/niladrighosh03/Searcher-in-Chatbot.git
cd Searcher-in-Chatbot
```

### **2️⃣ Create a Virtual Environment**

```bash
python -m venv .venv
source .venv/bin/activate   # macOS/Linux
# OR
.venv\Scripts\activate      # Windows
```

### **3️⃣ Install Dependencies**

```bash
pip install -r requirements.txt
```

### **4️⃣ Run the Application**

```bash
streamlit run app.py
```

---

## **🖥️ Usage Guide**

1. Enter a keyword in the **Search Chat** box
2. Click on any result to view full conversation
3. Paste a YouTube link (optional) for transcript-based Q&A
4. Use AI responses for better understanding

---

## **👨‍💻 Developer**

💡 This project is designed and developed by **Sailaj**, focusing on building AI-powered tools for efficient information retrieval and enhanced user interaction.

---

## **💡 Contribution & Support**

🔹 Found a bug? Open an issue
🔹 Want to improve it? Submit a pull request
🔹 Need help? Feel free to reach out

✨ **Happy Coding!** 🚀

