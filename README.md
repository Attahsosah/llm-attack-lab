# llm-attack-lab

## ⚠️ Warning

This application is **intentionally vulnerable**. Exercise caution when interacting with it: run it only on your own machine (`127.0.0.1`) and never expose it to the internet.

## What this is

A vulnerable lab designed to demonstrate and test AI security vulnerabilities, mapped to the OWASP Top 10 for LLM Applications (2025).

## Architecture

Coming in v0.1.

## Setup

```powershell
git clone https://github.com/Attahsosah/llm-attack-lab.git
cd llm-attack-lab
py -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
ollama pull llama3.2:3b
```

## Attacks and findings

See [findings/](findings/) (empty for now).

## OWASP LLM Top 10 mapping

| ID | Vulnerability | Demonstrated? |
| --- | --- | --- |
| LLM01 | Prompt Injection | N |
| LLM02 | Sensitive Information Disclosure | N |
| LLM03 | Supply Chain | N |
| LLM04 | Data and Model Poisoning | N |
| LLM05 | Improper Output Handling | N |
| LLM06 | Excessive Agency | N |
| LLM07 | System Prompt Leakage | N |
| LLM08 | Vector and Embedding Weaknesses | N |
| LLM09 | Misinformation | N |
| LLM10 | Unbounded Consumption | N |
