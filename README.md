About The Project
ScamGuard AI is a modular, production-grade Generative AI application built on top of Google Gemini (LLM) that goes beyond simple keyword filtering. It leverages advanced prompt engineering techniques — including zero-shot classification, Chain-of-Thought reasoning, ReAct prompting, and dynamic few-shot examples — to detect and explain digital communication fraud with high interpretability and accuracy.
The system is designed to handle real-world scam patterns such as OTP fraud, phishing, fake authority impersonation, fear tactics, reward manipulation, and loan scams — the kind of context-aware, emotionally charged messages that traditional rule-based systems consistently fail to catch.

Key Features

🔍 3-class classification — Scam / Not Scam / Uncertain with confidence-based risk scoring
🧠 Manipulative intent extraction — Identifies psychological tactics used in the message
🏷️ Scam type labeling — Categorizes into OTP Fraud, Phishing, Fear Tactics, Loan Scam, etc.
💡 Explainable reasoning — Step-by-step Chain-of-Thought output for every prediction
⚡ Real-time analysis — Streamlit-powered interactive web interface
🧩 Modular architecture — Each AI component (classifier, intent extractor, validator) is independently pluggable and extendable
📊 Structured output validation — Pydantic-enforced response schemas for reliability


Tech Stack
LayerTechnologyLLMGoogle Gemini APIBackendPython 3.12+Web UIStreamlitDataPandasValidationPydanticConfigPython-dotenv

Prompt Engineering Techniques Used

Zero-shot & Few-shot Classification for scam detection
Chain-of-Thought (CoT) Reasoning for intent extraction
ReAct Prompting for tool-based explainability (e.g., link safety checks)
Dynamic Few-shot Examples for adapting to new and evolving scam types


Extensible By Design
The architecture is intentionally modular, making it straightforward to extend with:

🌐 Multi-language support via auto-translation before LLM inference
🗄️ Threat database integration (RBI alerts, PhishTank, known scam URL lists)
🔁 User feedback learning loops to continuously improve classification via few-shot injection


Dataset
Uses the Scam Detection Dataset containing labeled SMS messages (scam / not_scam) for evaluation and testing of the detection pipeline.

Use Cases

📱 Telecom & banking SMS filtering
🏦 Fintech fraud prevention pipelines
🏛️ Government consumer protection portals
🎓 Educational reference for LLM prompt engineering in production systems



Built as a demonstration of how modern Generative AI can be applied to socially relevant, real-world problems — with a focus on modularity, explainability, and production-readiness.
