# AI Security Lab

A collection of interconnected projects exploring how intelligent systems can be attacked, evaluated, and hardened. My work focuses on adversarial machine learning, security detection and evasion, model robustness, and the security of LLM-based agents.

## Research Direction

I explore security across the lifecycle of intelligent systems: from detecting malicious activity and studying adaptive evasion to evaluating defensive mechanisms and testing the security of AI agents.

## Research and Development Status

The AI Security Lab is an evolving collection of independent but related experiments exploring machine learning security, adversarial robustness, AI-agent security, and defensive evaluation.

Each project addresses a different aspect of the security lifecycle, from generating and analyzing security telemetry to evaluating learned detectors, investigating robustness and exploring security risks in AI-enabled systems.

The current repositories represent initial implementations and experimental foundations. I am actively developing the lab toward more reproducible evaluations, deeper analysis, improved testing, and integrated security experimentation. The longer-term goal is to use these projects as a foundation for continued exploration of AI security problems and the development of practical evaluation and defense techniques.I plan to continue developing and adding results like logs and dashboards as I progress.

## Projects

### The Range — Experimental Security Environment
A containerized laboratory built around a deliberately vulnerable ML inference API for security experimentation and evaluation.

[Repository](https://github.com/vars-alt/the-range)

### Sentinel — Detection
A developing intrusion detection component using traffic-derived features to identify suspicious behavior within the experimental environment.

[Repository](https://github.com/vars-alt/Sentinel)

### Mirage — Adversarial Evaluation
Explores how adversarial behavior can exploit weaknesses in learned detection systems and tests the resilience of detection mechanisms.

[Repository](https://github.com/vars-alt/mirage)

### Aegis — Robustness and Defense
Investigates adversarial training and defense strategies against evasive examples, evaluating improvements in detection robustness.

[Repository](https://github.com/vars-alt/aegis)

### Redcell — AI Agent Security
A red-team evaluation framework for studying security vulnerabilities in LLM-based agents, including prompt injection, malicious tool outputs, excessive agency, and tool-use security.

[Repository](https://github.com/vars-alt/redcell)

## How the Projects Connect

The Range provides the experimental environment; Sentinel explores detection; Mirage investigates adversarial evasion; and Aegis evaluates defensive approaches. Redcell extends the broader adversarial evaluation perspective to LLM-based agents and tool-integrated systems.

Each project has its own repository containing its implementation, documentation, and evaluation details.

## Focus Areas

- Adversarial Machine Learning
- AI Security and Robustness
- Security Detection and Evasion
- LLM and Agent Security
- AI System Evaluation
