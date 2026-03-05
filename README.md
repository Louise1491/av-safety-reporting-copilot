## AI Safety Reporting Copilot

## An AI-powered compliance triage prototype for autonomous vehicle incident reporting.

## Demo Interface
<img width="1797" height="800" alt="Screenshot 2026-03-05 at 10 47 24 AM" src="https://github.com/user-attachments/assets/f21cc111-c243-4528-93be-f6d073e3709a" />
<img width="1795" height="276" alt="Screenshot 2026-03-05 at 10 47 44 AM" src="https://github.com/user-attachments/assets/6223ca95-6c64-4e25-b8fa-44ce2bf0a937" />

This project demonstrates how large language models (LLMs) can help normalize multi-source safety incident data, detect evidence conflicts, and assist in regulatory reporting workflows for autonomous vehicle operations.

The system simulates how an AI copilot could support safety and compliance teams by transforming unstructured incident descriptions into structured evidence and generating explainable risk assessments.


## Problem

Autonomous vehicle companies must report safety incidents to regulators such as:

	•	NHTSA Standing General Order (SGO)
	•	California DMV Autonomous Vehicle Reporting

However, incident information often comes from multiple inconsistent sources, including:

	•	vehicle telemetry logs
	•	police reports
	•	driver narratives
	•	internal incident summaries

These sources may contain conflicting information, making manual reconciliation slow and error-prone.

Safety teams must determine:

	•	whether reporting is required
	•	whether the incident presents elevated risk
	•	which evidence source should be trusted

This project explores how an AI-powered system could automate the early-stage compliance triage process.


## Solution

The AI Safety Reporting Copilot prototype performs four key functions:

1️⃣ Incident normalization

Uses an LLM to convert unstructured incident descriptions into a standardized structured schema.

Example extracted fields:

	•	collision_type
	•	vehicle_mode
	•	system_alert
	•	disengagement
	•	injury_severity


2️⃣ Multi-source evidence reconciliation

The system compares multiple incident sources such as:

	•	police report
	•	vehicle log

and identifies potential evidence conflicts.


3️⃣ Rule-based risk escalation

A rule engine evaluates incident conditions and determines whether escalation is required.

Example triggers:

	•	system_alert_triggered
	•	conflicting_evidence_detected
	•	high_risk_rule_triggered

The system classifies incidents into risk levels:

	•	Low
	•	Medium
	•	High


4️⃣ Explainable forensic analysis dashboard

The interface presents:

	•	structured incident fields
	•	evidence source attribution
	•	conflict detection
	•	rule-based risk assessment
	•	human-review recommendations

This allows safety teams to quickly understand why an incident was escalated.


## Demo Features

✔ Multi-source incident ingestion

✔ LLM-based structured extraction

✔ Evidence conflict detection

✔ Rule-based risk escalation

✔ Explainable forensic dashboard

Example dashboard components:

	•	Risk level classification
	•	Escalation reasons
	•	Forensic field analysis
	•	Rule assessment
	•	Case explanation

## Project Structure

app/
  config/
  pipeline/
  taxonomy/

data/
  raw/
  mock_cases/

demo_app.py

requirements.txt
README.md

Key modules:

	•	normalization.py – LLM-based structured extraction
	•	alignment.py – multi-source evidence reconciliation
	•	rule_engine.py – policy-based risk classification
	•	metrics.py – safety analytics logic

## Running the Demo

Install dependencies: 
pip install -r requirements.txt

Run the demo:
streamlit run demo_app.py

## Example Use Case

Given multiple incident sources:

Police report:
Rear-end collision at intersection. No injuries reported.

Vehicle log:
System alert triggered 2 seconds before impact.

The system will:

	1.	Normalize the information into structured fields
	2.	Detect potential evidence inconsistencies
	3.	Evaluate safety rules
	4.	Assign a risk classification
	5.	Generate an explainable case summary

## Future Development (Roadmap)

Planned extensions include:

	•	Incident database integration
	•	Safety metrics dashboard
	•	automated regulatory report drafting
	•	quarterly safety summary generation
	•	compliance analytics for fleet-level risk monitoring

## Project Context

This prototype was developed as part of a data analytics and AI systems project exploring how AI tools could support safety reporting workflows in the autonomous vehicle industry.

The goal is to demonstrate AI-assisted compliance intelligence, rather than full accident reconstruction or causal analysis.

## Author

Louise Wang
MS Business Analytics – USC Marshall School of Business/
Background in autonomous vehicle product planning and data systems.
