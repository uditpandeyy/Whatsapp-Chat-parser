:

📊 WhatsApp Chat Analysis using Python
🔎 About

A data analytics project that extracts, cleans, and visualizes insights from exported WhatsApp conversations. The goal is to understand user behavior, activity trends, and engagement patterns using Python, Pandas, Matplotlib, Seaborn, and WordCloud.

⚡ Features

Parse exported WhatsApp chat text files

Handle multi-line messages & media omissions

Extract tokens: Date, Time, Author, Message

Generate descriptive statistics:

Total messages, links, media count

Author-specific message counts, avg. words per message

📈 Exploratory Data Analysis (EDA):

Most active day of the week

Most active user in chat

Word cloud of most frequent words

Daily, weekly, and hourly activity distribution

⏱️ Time series analysis of chat activity

Highly active dates & times

Suitable hours for fastest response

🛠️ Tech Stack

Python (pandas, numpy, regex, datetime)

Visualization: Matplotlib, Seaborn, Plotly

Text Analysis: WordCloud, regex

Dataset: Exported WhatsApp .txt chat

📂 Project Flow

Parse and clean raw chat data

Structure into DataFrame (Date, Day, Time, Author, Message)

Perform EDA & visualization

Extract actionable insights (top authors, active hours, response times)

📸 Sample Outputs

Word cloud of most used words

Activity distribution by weekday

Top active users in chat

Hourly activity analysis

🚀 How to Run

Export your WhatsApp chat (.txt file)

Place it in the project folder

Update the filename in the script

Run the notebook:

pip install -r requirements.txt
jupyter notebook WhatsApp_Chat_Analysis.ipynb

🎯 Learnings

Working with unstructured text data

Cleaning + tokenizing chats

Building EDA pipelines

Applying visualization for real-world insights
