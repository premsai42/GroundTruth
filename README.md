
# Hyper-Personalized Customer Support Agent
GroundTruth Mini AI Hackathon — Track H-002

## Overview
This project delivers an intelligent customer support agent capable of producing context-aware, personalized responses for retail customers. Unlike traditional chatbots, it retrieves customer history, location context, and brand data to provide meaningful, situation-aware assistance.

## Problem
Retail support systems are often slow and generic. The objective of this solution is to design an autonomous support agent that:
- Understands user intent
- Fetches relevant contextual data securely
- Generates personalized responses
- Protects customer privacy

## Key Features
### Context-Aware Responses
Based on geolocation, profile history, preferences, and external context.

### Retrieval-Augmented Generation (RAG)
Uses a vector database to store and retrieve knowledge from FAQs, policies, loyalty logs, and catalog data.

### Secure Masked AI Processing
Sensitive personal details are anonymized before inference, enforcing privacy compliance.

### Personalized Recommendations
Delivers store location, offers, and member benefits dynamically.

## System Architecture
```
Customer → Messaging Channel → Context Engine → RAG Service → Vector Database & Profile Store
                                             ↓
                                      LLM Response Engine
```

### Components
- Web/Chat interface
- Spring Boot or FastAPI backend
- ChromaDB/PGVector vector store
- Gemini/Llama LLM interface
- Privacy enforcement mask layer

## Tech Stack
| Layer | Technologies |
| Backend | Spring Boot / FastAPI |
| RAG | ChromaDB / PGVector |
| AI | Gemini / Llama models |
| Databases | PostgreSQL, MongoDB |
| Identity | JWT, RBAC |
| Deployment | Docker, Kubernetes |
| UI | React interface or WhatsApp webhook |

## Workflow Example
1. User message received: “I am cold”
2. Intent engine extracts need and profile context
3. Store database & offer engine queried
4. Personalized response generated

Example response:
“You are 50 meters from Starbucks. Your membership rewards include 10% off hot chocolate. Indoor seating available.”

## Privacy and Security
- Hash-based masking for user IDs
- RBAC based access control
- No raw identifiers sent to LLMs
- Secure logs without sensitive payloads

## Modules
- Input ingestion
- Knowledge indexing
- Intent understanding
- Retrieval inference pipeline
- Response generator
- Masking and compliance middleware

## Sample Usage
```
POST /chat
{
  "message": "I am cold",
  "lat": 17.234,
  "long": 78.456
}
```

System reply returns precise guidance with masked metadata.

## Setup Instructions
1. Clone repository:
```
git clone https://github.com/<username>/hyper-personalized-agent.git
```
2. Setup backend:
```
cd backend
mvn clean install
```
3. Launch vector database:
```
docker run -p 8000:8000 chromadb/chroma
```
4. Start application:
```
java -jar target/application.jar
```

## Future Improvements
- Voice and sentiment-aware responses
- IoT-assisted availability checks
- Multi-agent orchestration

## Author
Prem Sai Konatham
Backend and AI Systems Engineering Specialist

This project demonstrates production-ready personalization, secure AI integration, and deployable architecture for real-world retail AI automation.
