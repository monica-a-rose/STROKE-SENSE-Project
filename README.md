# STROKE-SENSE: AI-Powered Stroke Prevention Platform

**[📄 Read the Full Project Proposal (PDF)](STROKE-SENSE-Project.pdf)**

## Overview

STROKE-SENSE is a comprehensive digital health transformation project designed to reduce first-ever stroke incidence by 20% in high-risk adults through AI-driven risk prediction and remote monitoring across 20 GP practices in Birmingham.

## Project Summary

**Objective:** Prevent approximately 60 strokes over 18 months through continuous monitoring and early intervention

**Target Population:** 11,600 high-risk adults (age 55+) with hypertension or atrial fibrillation in Birmingham

**Key Components:**
- Continuous blood pressure monitoring via Bluetooth devices
- Smartwatch heart rhythm tracking
- AI-powered risk prediction (target AUROC ≥0.85)
- Automated clinical alerts integrated into NHS GP systems
- Multi-tier intervention pathways (green/amber/red/critical alerts)

## Technical Architecture

- **Data Integration:** HL7 FHIR R4 standards for NHS system compatibility
- **AI Engine:** Ensemble model combining gradient-boosted trees with LSTM networks
- **Security:** AES-256 encryption, GDPR compliant, DCB 0129/0160 clinical safety standards
- **Deployment:** Edge-cloud architecture using TinyML for on-device preprocessing

## Clinical Impact

**Projected Outcomes:**
- 60 strokes prevented over 18 months
- 33 long-term disabilities avoided
- £2.7 million in NHS cost savings
- Break-even economics with substantial health benefits

## Implementation Framework

**Phased Rollout:**
- Phase 1 (Months 1-3): Pilot with 3 practices, ~500 patients
- Phase 2 (Months 4-9): Expansion to 10 practices, ~3,000 patients
- Phase 3 (Months 10-18): Full deployment across 20 practices

**Change Management:** ADKAR model for stakeholder engagement and adoption

## Policy Alignment

Directly supports:
- NHS Long Term Plan (150,000 CVD event prevention target)
- National Stroke Service Model
- NICE Guidelines (NG136, NG196)
- Core20PLUS5 health inequalities framework

## Economic Analysis

- **Programme Investment:** £2.6 million over 18 months
- **Cost Per Stroke Prevented:** £45,409 avoided per first stroke
- **Return on Investment:** 2:1 at 18 months
- **Cost Per Patient Per Year:** £155 net savings

## Key Innovations

1. **Integrated Multi-Parameter Monitoring:** First NHS-ready platform combining continuous BP, ECG, and activity data
2. **Automated Clinical Workflow Integration:** FHIR Task-based alerts directly into GP systems (EMIS, SystmOne)
3. **Health Equity Focus:** Device loan bank, multilingual support, explicit deprivation gap reduction target

## Evaluation Framework

**Success Metrics:**
- Clinical: 20% stroke reduction, 70% BP control rate
- Technical: ≥0.85 AUROC, <5% false positive rate
- Engagement: ≥75% daily monitoring adherence
- Economic: Cost per QALY <£20,000

## Documentation

The full 24-page proposal includes:
- Detailed population and power analysis
- Comprehensive economic evaluation
- NASSS-CAT complexity assessment
- Technical architecture specifications
- Implementation and change management plans
- Complete reference list (70+ sources)
---

*Note: This is an academic proposal demonstrating healthcare transformation planning, technical architecture design, and evidence-based policy development. It is not an active clinical implementation.*