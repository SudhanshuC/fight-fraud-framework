# 1. Abuse of Stolen AI Service Credentials

## Proposed Tactic
Resource Development

## Proposed Technique Name
Abuse of Stolen AI Service Credentials

## Description
Adversaries abuse exposed or stolen credentials for AI services and model providers to support fraud operations. Compromised AI service accounts may be used to automate phishing generation, impersonation content, synthetic identity creation, scam messaging, deepfake generation, fraudulent customer support interactions, or large-scale social engineering.

Rather than monetizing the credentials directly, adversaries operationalize the AI services as scalable fraud infrastructure.

## Example Scenarios
- Using exposed OpenAI or Gemini API keys to generate phishing content at scale
- Leveraging voice synthesis APIs for impersonation scams
- Using image-generation services to create fake KYC documents
- Automating romance or investment scam conversations using LLM APIs

## Possible Detection Signals
- Unusual AI API consumption patterns
- AI service usage originating from unfamiliar infrastructure
- Abuse spikes following public credential exposure
- Fraud campaigns linked to exposed AI credentials in public repositories

## Reason for Proposal
Current F3 techniques cover credential abuse broadly but do not model AI-service credential abuse as operational fraud infrastructure.

This technique captures a growing category of cyber-enabled fraud operations where AI platforms become force multipliers for social engineering and fraud automation.
