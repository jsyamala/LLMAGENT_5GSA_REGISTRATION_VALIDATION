
🚀 5G LLM Agent–Based Log Validation


A production-style reference project demonstrating how LLM agents can be used to validate 5G SA network logs by combining deterministic telecom engineering with AI-assisted reasoning.




🔑 Key philosophy

Deterministic validation first.

AI on structured, trusted data — not raw logs.





📌 Problem Statement


5G networks generate:




Massive NAS & SBA logs


Multi-interface signaling (N1, N2, N4, SBI)


Vendor-specific behaviors




Traditional approaches rely on:




Regex scripts


Static rule engines


Manual Wireshark analysis




These do not scale.


This project shows how LLM agents can:




Reduce boilerplate code


Improve explainability


Assist engineers without replacing protocol knowledge





🧠 Solution Overview


We model log validation as a multi-agent system, where each agent has a clear responsibility, similar to real telecom teams.


Raw Logs
   ↓
Parser Agent
   ↓
Protocol Expert Agent
   ↓
Policy Validation Agent
   ↓
Anomaly Detection Agent
   ↓
Explainable Diagnosis




🧩 Agent Responsibilities


🔹 Parser Agent




Parses NAS / SBI logs


Extracts key messages & timestamps


Outputs structured JSON




🔹 Protocol Expert Agent




Validates 3GPP message order


Detects missing or out-of-sequence steps


Focus: 5G Registration procedure




🔹 Policy Validation Agent




Validates slice, policy, and subscription assumptions


Checks for silent failures




🔹 Anomaly Agent




Detects unusual retries, latency spikes


Identifies patterns beyond static rules





📁 Project Structure


5g-llm-agent-log-validator/
│
├── agents/               # Individual LLM agents
│   ├── parser_agent.py
│   ├── protocol_agent.py
│   ├── policy_agent.py
│   └── anomaly_agent.py
│
├── orchestrator/         # Agent routing & coordination
│   └── agent_router.py
│
├── tools/                # Deterministic utilities
│   └── regex_parser.py
│
├── data/                 # Sample logs
│   └── sample_nas.log
│
├── outputs/              # Validation reports
│
├── prompts/              # (Future) LLM prompts
├── config/               # Configurations
│
├── main.py               # Entry point
├── requirements.txt
└── README.md




⚙️ Tech Stack




Python 3.10+


Deterministic parsing (regex, protocol rules)


LLM-ready architecture (LangChain / LangGraph compatible)


Vendor-agnostic design






⚠️ Current version runs without calling an LLM

(LLM hooks can be added easily)





▶️ How to Run


pip install -r requirements.txt
python main.py



Sample output:


{
  "protocol_valid": true,
  "missing_steps": [],
  "policy": "valid",
  "anomaly": "none"
}




🎯 Why This Project Matters


✔ Real telecom problem

✔ Deterministic + AI hybrid design

✔ Agent-based architecture

✔ Explainable outputs

✔ Interview & research ready


This is not a chatbot.

This is AI-assisted telecom engineering.



🚧 Future Enhancements




Integrate LangGraph / CrewAI


Wireshark .pcap → JSON parsing


Vector DB for known-good call flows


Fine-tuned LLM for vendor-specific logs


UI dashboard for validation reports





📚 Target Audience




5G / LTE Core Engineers


Network Validation & Testing teams


AI + Telecom researchers


Engineers exploring LLM agents beyond chatbots




💬Author:

Syamala Jayanthi 

https://www.linkedin.com/in/syamala-jayanthi-30a91b65








