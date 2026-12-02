# Voice Appointment Agent

![Actual interactive concept interface — sample data](assets/preview.jpg)

A typed-input appointment concept with visible intent, slot selection and human handoff states.

## Explore this project

- [Open the full interactive concept](https://ai.ricointegration.com/demo.php?id=35)
- [Read the technical case study](https://ai.ricointegration.com/work/voice-appointment/)

## Demonstrated behavior

Visitors enter typed requests and explore the original appointment interface and sample calendar logic. The input is processed by local deterministic rules, not speech inference.

## Architecture

Typed request → Intent + required fields → Fictional slot selection → Confirmation / handoff

## Current limitations

No actual voice call, speech recognition, language-model endpoint or external calendar booking is connected.

## Before a production build

An actual voice system needs separately approved telephony/model providers, consent-aware call handling, authenticated calendar access and representative end-to-end tests.

## Evidence and contribution

Demonstrates the conversation-to-scheduling interface, not a deployed calling service. The preview is a screenshot of the current browser-local interactive concept, not a client deployment or model-quality benchmark.

## Public/private boundary

This public repository contains only the showcase description, screenshot and copyright notice. No private implementation source, credentials, client data or model API keys are published. No paid model/provider connection is implied.

## Contact

[Rico Integration — AI Systems](https://ai.ricointegration.com/) · [CRM & automation practice](https://ricointegration.com/)
