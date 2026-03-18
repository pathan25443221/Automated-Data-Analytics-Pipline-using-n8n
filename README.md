# Automated-Data-Analytics-Pipline-using-n8n
A conversational AI analytics pipeline built with **n8n** that lets you query and  analyze a music database (Spotify track data) through natural language chat — and  automatically generates rich, chart-based reports in response.

## 🚀 Overview

This workflow demonstrates how to build a fully automated data analytics assistant 
without writing a backend. Users chat with an AI agent that understands natural 
language queries, fetches data from a **Baserow** database, and returns beautifully 
formatted analytical reports complete with bar charts and key observations.

## ✨ Features

- 💬 **Chat-based interface** — ask questions in plain English
- 📊 **Auto-generated reports** with inline bar charts
- 🗄️ **Baserow integration** — queries a structured Spotify track database
- 🧠 **Google Gemini AI** as the reasoning model
- 🪟 **Window Buffer Memory** — maintains conversation context across turns
- 📈 **Multi-dimensional analytics** including:
  - Song popularity trends by release year
  - Artist song count rankings (Top 10)
  - Tempo distribution (Slow / Medium / Fast BPM)
  - Loudness distribution (Very Quiet → Loud in dB)
  - Musical key distribution (pitch class analysis)
  - Energy level statistics

## 🛠️ Tech Stack

| Tool | Role |
|------|------|
| [n8n](https://n8n.io) | Workflow automation engine |
| [Baserow](https://baserow.io) | No-code database (stores Spotify track data) |
| Google Gemini | AI language model for reasoning |
| HTTP Request node | Fetches and filters database records |
| Window Buffer Memory | Maintains chat session context |

## 🔧 How It Works

1. User sends a message via the **chat trigger**
2. The **AI Agent** node interprets the query using Gemini
3. It calls the **Baserow HTTP tool** to filter/query the music database
4. Results are formatted using a structured JSON response schema
5. The agent returns a markdown report with charts and key observations

## 📋 Example Queries

- *"How many records exist in the database?"*
- *"Which artists have the most songs?"*
- *"Create a report on song popularity by year with charts"*
- *"Show me the tempo distribution of all songs"*
- *"Give me a loudness analysis report"*

## 📦 Setup

1. Import the workflow JSON into your n8n instance
2. Connect your Baserow database with Spotify/music track data
3. Add your Google Gemini API credentials
4. Activate the workflow and open the chat interface
