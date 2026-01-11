# End-to-End-medicalchatbot

🩺 End-to-End Medical Chatbot

I built this End-to-End Medical Chatbot to demonstrate how a modern AI-driven conversational system can be architected to provide context-aware medical responses and support using large language models (LLMs), a vector knowledge store, and a lightweight web interface.

This project reflects a complete AI application — from data indexing and embeddings, to LLM reasoning, to real-time interaction via a web service — with components that mirror patterns seen in production AI systems. It’s designed to be practical, extensible, and easy to deploy.

💡 What This Project Does

This chatbot allows users to:

Ask medical questions in natural language

Retrieve relevant medical knowledge using semantic indexing

Generate meaningful, context-aware responses powered by a large language model

Interact through a web interface powered by Flask

Rather than simple rule-based responses, this chat assistant uses Retrieval-Augmented Generation (RAG) principles — forming a knowledge index, retrieving relevant medical chunks, and then letting the LLM synthesize accurate and informative responses.

🧠 Why I Built This

In real-world healthcare scenarios:

Patients seek fast, reliable responses to common questions

Information overload can make understanding medical content difficult

Conversational assistants help bridge knowledge gaps without replacing professionals

This project explores how AI and NLP can be responsibly used to provide preliminary medical guidance, while keeping the user experience intuitive and responsive. It mirrors how medical assistants and telemedicine tools approach conversational support today.

💻 Core Architecture
🧱 Components

Data Processor & Knowledge Builder

Reads source medical text or datasets

Breaks documents into semantic chunks

Generates vector embeddings using an LLM embedding model

Stores those vectors in a vector database (e.g., Pinecone) for efficient retrieval

Retrieval Layer

Receives user queries

Converts the query into an embedding

Finds the most relevant chunks from the knowledge store

LLM Response Generator

Feeds the retrieved context + user query into a large language model

Produces a contextual, human-readable answer

Flask Web API

Serves chat interaction endpoints

Handles user sessions and response rendering

Utilities & Scripts

Tools for retraining the index

Scripts to support deployment and monitoring workflows

This modular design enables easy upgrading of each component (e.g., switching models, improving embedding strategies, adding security layers).

🛠 Tech Stack

Python — core language

LangChain — orchestrates LLM and retrieval logic

Flask — lightweight API/web interface

Pinecone (or another vector store) — semantic index for retrieval

Large Language Models (LLMs) — for conversational response generation

This stack reflects a real-world pattern used in modern production AI systems and prototypes.

🚀 Getting Started
🔹 Requirements

Create a Python environment

conda create -n medicalbot python=3.10 -y
conda activate medicalbot


Install dependencies

pip install -r requirements.txt


Create a .env file with keys:

PINECONE_API_KEY=your_pinecone_key
OPENAI_API_KEY=your_openai_or_llm_api_key


Build the semantic index:

python store_index.py


Launch the web app:

python app.py


Open your browser to:

http://localhost:5000

📌 Usage Scenario

This chatbot can be adapted for:

Preliminary informational medical assistance

Telemedicine prototypes

Healthcare knowledge bases

Patient education services

Internal medical support applications

While informative, it is important to note that this tool is not a medical diagnosis system — users should always consult a qualified healthcare professional for medical decisions.

💼 What This Demonstrates

This project highlights my ability to:

Build end-to-end AI applications, not just isolated models

Integrate LLMs with vector retrieval systems

Engineer seamless user interaction layers (APIs/web)

Deploy systems that can be scaled and extended

Apply practical AI/ML design patterns used in industry

It reflects a solid understanding of how to move from raw data → embeddings → conversational output in a reliable, modular way.

🔄 Future Enhancements

Potential improvements include:

Fine-tuning models on domain-specific medical data

Adding user authentication & logging

Deploying with CI/CD pipelines

Monitoring and analytics dashboards

Safety filters and medical fact verification layers

How to run?

### STEPS:

Clone the repository

```bash
Project repo: https://github.com/
```

### STEP 01- Create a conda environment after opening the repository

```bash
conda create -n medibot python=3.10 -y
```

```bash
conda activate medibot
```

### STEP 02- install the requirements

```bash
pip install -r requirements.txt
```

```bash
# run the following command to store embeddings to pinecone
python store_index.py
```

```bash
# Finally run the following command
python app.py
```

Now,

```bash
open up localhost:
```

### Techstack Used:

- Python
- LangChain
- Flask
- GPT
- Pinecone

# AWS-CICD-Deployment-with-Github-Actions

## 1. Login to AWS console.

## 2. Create IAM user for deployment

    #with specific access

    1. EC2 access : It is virtual machine

    2. ECR: Elastic Container registry to save your docker image in aws

    #Description: About the deployment

    1. Build docker image of the source code

    2. Push your docker image to ECR

    3. Launch Your EC2

    4. Pull Your image from ECR in EC2

    5. Lauch your docker image in EC2

    #Policy:

    1. AmazonEC2ContainerRegistryFullAccess

    2. AmazonEC2FullAccess

## 3. Create ECR repo to store/save docker image

    - Save the URI: 970547337635.dkr.ecr.ap-south-1.amazonaws.com/medicalchatbot

    679516651619.dkr.ecr.ap-south-1.amazonaws.com/medicalchat

## 4. Create EC2 machine (Ubuntu)

## 5. Open EC2 and Install docker in EC2 Machine:

    #optinal

    sudo apt-get update -y

    sudo apt-get upgrade

    #required

    curl -fsSL https://get.docker.com -o get-docker.sh

    sudo sh get-docker.sh

    sudo usermod -aG docker ubuntu

    newgrp docker

# 6. Configure EC2 as self-hosted runner:

    setting>actions>runner>new self hosted runner> choose os> then run command one by one

# 7. Setup github secrets:

- AWS_ACCESS_KEY_ID
- AWS_SECRET_ACCESS_KEY
- AWS_DEFAULT_REGION
- ECR_REPO
- PINECONE_API_KEY
- OPENAI_API_KEY
