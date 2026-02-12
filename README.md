# LLM-Based Database Query System using MCP Architecture
## 🚀 Project Overview

This project demonstrates how a Large Language Model (LLM) can be integrated with MongoDB to enable **natural language database querying**.

Users can type queries in plain English such as:

> Show CSE students with marks above 60

The system uses an MCP-style (Model Context Protocol) tool architecture to:

1. Interpret the user query using an LLM  
2. Convert it into structured MongoDB arguments  
3. Execute a backend tool (`findStudents`)  
4. Display formatted results on the frontend  

---

## 🏗️ Architecture

User → Express Server → LLM (Ollama) → Tool Invocation → MongoDB → Frontend  

### Tech Stack

- **Frontend:** HTML, CSS, JavaScript  
- **Backend:** Node.js, Express  
- **Database:** MongoDB Atlas  
- **LLM Engine:** Ollama (llama3)  
- **Architecture Style:** MCP-style tool invocation  

---

## Database Structure

- Database Name: `college`
- Collection Name: `students`

### Fields

- name (String)
- marks (Number)
- branch (String)

---

## Features

- Natural Language to MongoDB query conversion
- MCP-style tool architecture
- Structured JSON parsing
- Secure backend execution
- Clean formatted result display
- Error handling
