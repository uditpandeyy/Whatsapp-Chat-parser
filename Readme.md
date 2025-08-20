# 📊 WhatsApp Chat Analysis using Python  

## 🔎 About  
A data analytics project that extracts, cleans, and visualizes insights from exported WhatsApp conversations.  
The goal is to understand user behavior, activity trends, and engagement patterns using **Python, Pandas, Matplotlib, Seaborn, and WordCloud**.  

---

## ⚡ Features  
- Parse exported WhatsApp chat text files  
- Handle multi-line messages & media omissions  
- Extract tokens: **Date, Time, Author, Message**  
- Generate descriptive statistics:  
  - Total messages, links, media count  
  - Author-specific message counts, avg. words per message  
- 📈 Exploratory Data Analysis (EDA):  
  - Most active day of the week  
  - Most active user in chat  
  - Word cloud of most frequent words  
  - Daily, weekly, and hourly activity distribution  
- ⏱️ Time series analysis of chat activity  
  - Highly active dates & times  
  - Suitable hours for fastest response  

---

## 🛠️ Tech Stack  
- **Python** (pandas, numpy, regex, datetime)  
- **Visualization**: Matplotlib, Seaborn, Plotly  
- **Text Analysis**: WordCloud, regex  
- **Dataset**: Exported WhatsApp `.txt` chat  

---

## 📂 Project Flow  
1. Parse and clean raw chat data  
2. Structure into DataFrame (Date, Day, Time, Author, Message)  
3. Perform **EDA & visualization**  
4. Extract actionable insights (top authors, active hours, response times)  


---

## 🚀 How to Run  
1. Export your WhatsApp chat (`.txt` file)  
2. Place it in the project folder  
3. Update the filename in the script  
4. Run the notebook:  

```bash
pip install -r requirements.txt
jupyter notebook WhatsApp_Chat_Analysis.ipynb
