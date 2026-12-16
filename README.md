# Gabriel Bilciurescu

**Applied AI Engineer & Researcher** · Agent infrastructure at Roam
Multi-agent systems · agent harnesses · evaluation · weight-space programming
Bucharest, Romania · [gabi2015a1b1@gmail.com](mailto:gabi2015a1b1@gmail.com) · [Website](https://gabriel-x-1.github.io)

I work on the infrastructure and the science of agentic systems: how to design agent harnesses, how multiple agents divide work and recover from failure, and how to evaluate long-horizon agents honestly. At **Roam** I design and operate the agent harness and SDK behind a production generation platform.

## Research

**Weight-space programming** (2026, article in preparation). Four frontier models wrote and read the raw weights of 23 neural networks with no training, verified exactly on every input and compared with gradient descent on identical architectures.

- 268 of 276 networks correct on the first write (97%), 275 with test feedback
- Gradient descent never solved 5 of 18 comparable tasks across 10 seeds. The models solved all five
- Function identified from raw weights in 94% of clean networks, 92% of scrambled ones
- Writing a program that builds the weights passed 72 of 72 runs, up to 95,952 parameters

Also interested in how pre-training and mid-training data and recipes shape agentic capability.

## Production AI

| System | Scale |
|---|---|
| Government document intelligence (AFM, Romanian subsidy programs) | 10,000+ documents/month, 92% classification accuracy |
| Clinical speech-to-text with multi-pipeline fallback | 200+ doctors, 95% accuracy |
| Autonomous support agents (Broadcom, Netwrix, Microsoft partners) | End-to-end ticket resolution, 65% faster response |
| Enterprise test automation (Netwrix Stealth Audit) | QA cycle time cut by 50% |

## Stack

Python · TypeScript · C++ · Claude Agent SDK · MCP · RAG · Whisper · Azure AI · Redis · FastAPI · Docker · Kubernetes · Terraform

## Education

M.Sc. Artificial Intelligence (in progress) and B.Sc. Computer Science, Politehnica University of Bucharest · Microsoft Certified: Azure AI Engineer Associate · 1st place NASA Space Apps Challenge
