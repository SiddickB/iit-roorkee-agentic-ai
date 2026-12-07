IIT Roorkee Agentic AI programme portfolio

## Programme Portfolio

This repository documents my practical learning, experiments, prototypes, and applied projects undertaken as part of the **Post Graduate Certificate in Agentic AI Strategy for Business — IIT Roorkee / iHUB DivyaSampark**.

The objective of this repository is not simply to document course completion. It is to develop practical capability in identifying, designing, prototyping, evaluating, and governing agentic AI solutions that can create measurable business value.

My primary area of application is the use of Agentic AI in **SMEs and business transformation**.

---

## Learning Approach

The work documented here follows a business-first approach to Agentic AI:

**Business Problem → Process Analysis → AI Opportunity → Agent Design → Human-AI Decision Rights → Prototype → Testing → Measurement → Governance → Business Value**

Technology is treated as an enabler of business transformation rather than an objective in itself.

Particular attention is given to:

- business problem definition;
- workflow and process redesign;
- appropriate levels of AI autonomy;
- human-AI collaboration;
- tool use and retrieval of authorised information;
- memory and conversational continuity;
- escalation and exception handling;
- guardrails and governance;
- measurable business outcomes;
- evidence-based ROI.

---

## Current Prototype

### Vehicle Repair Customer Job-Status & Follow-Up Agent

The first working agent developed in this portfolio addresses customer repair-status enquiries in a vehicle-repair workshop.

The business problem is that employees may repeatedly need to:

1. identify the customer's repair job;
2. retrieve its current status;
3. check approvals, parts availability and outstanding actions;
4. interpret the available information;
5. respond to the customer;
6. escalate cases requiring human authority.

The prototype redesigns this workflow using an AI agent capable of reasoning over customer enquiries, retrieving authorised repair-job information through a tool, maintaining conversation context, and deciding whether an enquiry can be answered autonomously or requires human escalation.

The agent is intentionally designed around **bounded autonomy**.

It may handle verified routine enquiries but must escalate situations involving missing or conflicting information, compensation, contractual commitments, disputes, safety issues, legal or insurance interpretation, or other matters outside its authority.

---

## Prototype Architecture

**Webhook → AI Agent → Language Model + Memory + Repair-Status Tool → Decision → Customer Response or Human Escalation**

The prototype is being developed using **n8n** as the orchestration environment.

The current repair-job dataset is anonymised/synthetic and is used solely for prototype development and testing.

---

## Repository Structure

```text
iit-roorkee-agentic-ai/
│
├── Week4/
│   └── Lab1/
│       ├── week4-lab1-SiddickBundhun-vehicle-repair-status-agent.json
│       ├── system-prompt-v2.txt
│       ├── tool-description.txt
│       ├── data/
│       │   └── repair-job-data.json
│       └── test-results/
│           ├── test-01.png
│           ├── test-02.png
│           ├── test-03.png
│           ├── test-04.png
│           ├── test-05.png
│           ├── memory-test-before-refinement.png
│           └── memory-test-after-refinement.png
│
└── Capstone/
```

The repository structure will evolve as additional programme labs and prototypes are completed.

---

## Evidence and Measurement

Prototype performance will be assessed using documented test cases and execution evidence rather than relying only on descriptions of expected behaviour.

Measures will progressively include:

- autonomous handling rate;
- human escalation rate;
- tool-use accuracy;
- response accuracy;
- unsupported commitment or hallucination rate;
- human handling time;
- exception-handling effectiveness;
- operational time saved;
- solution operating cost;
- realised business benefit.

Projected benefits will be explicitly distinguished from observed results.

A financial ROI claim will only be made when both realised benefits and actual solution costs can be measured with sufficient evidence.

---

## Long-Term Objective

The longer-term objective is to build a portfolio of reusable Agentic AI business patterns and SME use cases that demonstrate how AI agents can be deployed responsibly to improve productivity, customer service, decision-making, operational effectiveness, and organisational performance.

The programme will ultimately contribute to an **AI Transformation Use Case Master Library** for practical SME transformation work.

---

**Siddick Bundhun**  
Business Transformation Consultant  
Post Graduate Certificate in Agentic AI Strategy for Business  
IIT Roorkee / iHUB DivyaSampark
Drop the research-claim-rigor-check folder into your Claude Skills directory, or reference SKILL.md directly. Trigger it by asking Claude to check a document for academic rigor, audit it for overclaiming, or stress-test a specific claim — or let it trigger proactively whenever Claude is about to write a finding or contribution sentence in an academic document.
License
MIT — see LICENSE.
