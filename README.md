# AWS Bedrock Multi-Agent System: Enterprise Travel Agent

[![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/)
[![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-%23FF4B4B.svg?style=for-the-badge&logo=Streamlit&logoColor=white)](https://streamlit.io/)
[![Amazon Bedrock](https://img.shields.io/badge/Amazon%20Bedrock-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/bedrock/)

A modern, Streamlit-based chat interface designed to test and demonstrate an AWS Bedrock multi-agent system. This application allows users to interact with a centralized **Supervisor Agent** that orchestrates complex workflows across multiple sub-agents to handle HR questions and hotel bookings.

---

## 📖 Overview

This repository hosts the testing interface for the **Enterprise Travel Agent** system, powered by **Agents for Amazon Bedrock**. The system showcases hierarchical agent collaboration:
- **Supervisor Agent (`Enterprise_Travel_Agent`)**: The single entry point that orchestrates user requests and delegates tasks to specialized collaborator agents.
- **HR Agent**: A collaborator agent responsible for leave balance checks (interacting with a DynamoDB database via an AWS Lambda function) and HR policy lookups (interfacing with an S3-backed Amazon Bedrock Knowledge Base).
- **Hotel Booking Agent**: A collaborator agent responsible for room availability checks and hotel room bookings (interacting with a DynamoDB database via an AWS Lambda function).

The interface is built with **Streamlit** and features step-by-step trace expansion (Pre-Processing, Orchestration, Post-Processing), citations for RAG responses, and conversation session resets.

---

## 📐 Architecture

Below is the conceptual architecture showing how the Supervisor Agent orchestrates user prompts and interacts with backend services:

```mermaid
graph TD
    User([User / Streamlit Front-End]) <--> |Invoke Agent| Supervisor[Supervisor Agent<br><i>Enterprise_Travel_Agent</i>]
    
    %% Collaborators
    Supervisor <--> |Orchestrate & Delegate| HR[Collaborator Agent: HR_Agent]
    Supervisor <--> |Orchestrate & Delegate| Hotel[Collaborator Agent: Hotel_Room_Booking_Agent]
    
    %% HR Agent Actions
    HR -->|Action Group| LambdaHR[AWS Lambda: HR Service]
    LambdaHR <-->|Query Balance| DynamoHR[(DynamoDB: Leave Balance Table)]
    HR -->|RAG Query| KB[Amazon Bedrock Knowledge Base]
    KB <-->|Search Documents| S3HR[Amazon S3: HR Policies]
    
    %% Hotel Agent Actions
    Hotel -->|Action Group| LambdaHotel[AWS Lambda: Booking Service]
    LambdaHotel <-->|Check / Book Rooms| DynamoHotel[(DynamoDB: Hotel Bookings Table)]
    
    classDef supervisor fill:#f96,stroke:#333,stroke-width:2px;
    classDef agent fill:#69c,stroke:#333,stroke-width:1px;
    classDef aws fill:#e9f,stroke:#333,stroke-width:1px;
    class Supervisor supervisor;
    class HR,Hotel agent;
    class LambdaHR,DynamoHR,KB,S3HR,LambdaHotel,DynamoHotel aws;
```

---

## 🛠️ Tech Stack

- **Orchestration**: AWS Bedrock Agents (Supervisor/Collaborator pattern)
- **RAG / Knowledge Base**: Amazon Bedrock Knowledge Base, Amazon S3
- **Compute**: AWS Lambda (Python-based functions for Action Groups)
- **Database**: Amazon DynamoDB
- **Frontend**: Python, Streamlit
- **Configuration & Environment**: Python-dotenv, PyYAML

---

## 📋 Prerequisites

Before running the application, make sure you have the following:
1. **Python 3.8+** installed on your local machine.
2. **AWS CLI** installed and configured (`aws configure`) with credentials that have permission to call the `bedrock-agent-runtime` APIs.
3. An active **Amazon Bedrock Agent** deployed with a corresponding **Agent Alias ID**.

---

## 🚀 Setup & Installation

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/adithyavaddadi/aws-bedrock-multi-agent.git
   cd aws-bedrock-multi-agent
   ```

2. **Create a Virtual Environment**:
   ```bash
   python -m venv venv
   # On Windows:
   .\venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure Environment Variables**:
   Copy the `.env.template` file to `.env` and fill in your AWS Bedrock Agent details:
   ```bash
   cp .env.template .env
   ```

---

## ⚙️ Environment Variables

| Variable | Description | Required / Default |
| :--- | :--- | :--- |
| `BEDROCK_AGENT_ID` | The unique ID of your Supervisor Bedrock Agent. | **Required** |
| `BEDROCK_AGENT_ALIAS_ID` | The ID of your Agent Alias. | Defaults to `TSTALIASID` |
| `BEDROCK_AGENT_TEST_UI_TITLE` | The title displayed in the Streamlit application header. | Defaults to `Welcome to Enterprise Travel Agent` |
| `BEDROCK_AGENT_TEST_UI_ICON` | The favicon for the Streamlit UI (e.g. `:robot_face:`). | Optional (Streamlit default) |
| `LOG_LEVEL` | Logging level (`DEBUG`, `INFO`, `WARNING`, `ERROR`). | Defaults to `INFO` |

---

## 🏃 How to Run

Start the Streamlit application locally with the following command:

```bash
streamlit run app.py --server.port=8080 --server.address=localhost
```

Once running, navigate to `http://localhost:8080` in your web browser.

---

## 📁 Project Structure

```text
aws-bedrock-multi-agent/
│
├── services/
│   ├── __init__.py
│   └── bedrock_agent_runtime.py   # Handles communication with AWS Bedrock API
│
├── app.py                         # Streamlit UI Frontend and main app logic
├── Dockerfile                     # Containerization instructions
├── .env.template                  # Environment template file
├── .gitignore                     # Git ignore rules
├── LICENSE                        # Project license
├── logging.yaml.template          # Advanced logging configuration template
├── README.md                      # This portfolio file
└── requirements.txt               # Required Python packages
```

---

## 🖼️ Demo & Screenshots

### 1. Welcome Screen & HR Querying
Interact with the Supervisor Agent to ask about your leave balance. The system automatically fetches your details from DynamoDB.
![Welcome & HR Leave Query](screenshot1.png)

### 2. Multi-Agent Conversation Flow
The Supervisor orchestrates booking inquiries by delegating availability checks and room reservations to the Hotel Booking Agent.
![Booking Flow](screenshot2.png)

### 3. AWS Bedrock Agent Console
Our deployed agents listed in the Amazon Bedrock console: `Enterprise_Travel_Agent`, `HR_Agent`, and `Hotel_Room_Booking_Agent`.
![AWS Bedrock Console](screenshot3.png)

### 4. Step-by-Step Execution Trace
Expand trace steps in the sidebar to inspect raw orchestration logic, model input/outputs, and reasoning traces for each agent invocation.
![Execution Trace & Citations](screenshot4.png)
