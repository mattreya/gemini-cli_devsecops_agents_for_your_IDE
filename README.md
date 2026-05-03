# DevSecOps Sub-Agents for Your IDE

This repository contains a framework for a team of autonomous AI sub-agents that run as subprocesses to monitor your local development environment and provide real-time, context-aware DevSecOps suggestions. 

The sub-agents are designed to emulate a "Navi-style" interaction, offering helpful nudges natively within your IDE and terminal.

## Agents
- **Developer Agent**: Local API service for real-time IDE code explanations and linting feedback.
- **Network Agent**: Evaluates network topologies, tunneling, and API calls.
- **OS Engineer**: Reviews Dockerfiles, bash scripts, and environment setups.
- **Security Professional**: Utilizes local SAST/DAST tools and dynamic discovery to review code against the OWASP top 10, generating an audit log for UAT to PROD deployments.

## Setup
```bash
pip install -r requirements.txt
```
