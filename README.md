# MediSarthi — AI-Powered Pre-Consultation Clinical Intake

**Smart India Hackathon group project.** MediSarthi is a multilingual voice/text kiosk that structures patient history before the consultation, so the doctor starts with context, not a blank page.

## Problem

India has roughly 1 doctor per 811 people. In busy OPDs, history-taking alone can take around 20 minutes of a consultation, and observed patient waits run to about 3.5 hours. Much of that time is spent collecting the same basics — chief complaint, duration, severity, allergies, medications — before clinical decision-making can even begin.

## How it works

1. The patient speaks or types in their preferred language at the intake kiosk.
2. The AI intake engine structures the history: chief complaint, duration, severity, associated symptoms, past history, allergies, medications, and uploaded reports/documents.
3. The patient receives a structured clinical summary and an OPD token.
4. The doctor opens a workstation view with the structured summary and transcript, verifies it with the patient, and proceeds to diagnosis and treatment.

## Architecture

- **Patient kiosk:** multilingual voice/text intake with speech-to-text and document/report upload.
- **AI intake engine:** converts free-form patient narration into a structured clinical history.
- **Doctor workstation:** summary + transcript verification, queue/OPD token handling, and decision support for the consultation.

## Principle

AI before the doctor, not AI instead of the doctor. MediSarthi does not diagnose; it removes the repetitive history-taking burden so doctors can spend consultation time on clinical judgement.

## Team

Smart India Hackathon group project. This repository is a fork of the team repository: [shloksanghavidev/Smart-India-Hackathon](https://github.com/shloksanghavidev/Smart-India-Hackathon).
