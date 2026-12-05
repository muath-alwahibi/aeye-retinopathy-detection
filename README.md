# AEYE: AI Diabetic Retinopathy Screening

Bachelor of Computer Engineering graduation project, University of Technology and Applied Sciences (UTAS), Muscat.
Exhibited at **IEEE Day 2026: Student Project & Innovation Exhibition** (IEEE UTAS-Muscat Student Branch, October 2026).

AEYE grades a retinal fundus photograph into the five standard stages of diabetic retinopathy and turns
the result into a screening report with a referral recommendation, so patients who need a specialist are
flagged early.

**Live demo:** https://aeye-screening.streamlit.app (uses a synthetic demo patient)

## Results

| | |
|---|---|
| Model | EfficientNetB3 (transfer learning), 224 × 224 input |
| Classes | No DR · Mild · Moderate · Severe · Proliferative DR |
| Test accuracy | **98.26 %** |

## What it does

- **Preprocessing:** resizes the photo and boosts contrast with CLAHE so vessels and lesions stand out.
- **Grading:** the model gives a probability for each of the 5 stages; low-confidence results are marked for manual review.
- **Both eyes in one report:** upload the left and right eye; the overall referral follows the worse eye.
- **Referral guidance:** each stage maps to a follow-up interval and a referral level, from routine to urgent.
- **PDF export:** a one-page screening report for the patient file.

## Status

| Part | State |
|---|---|
| Model training and evaluation | Done |
| Screening app with PDF reports (Streamlit) | Done, hosted online |
| Hospital platform (FastAPI, Next.js, PostgreSQL, HL7 FHIR) | In progress |

## Tech stack

Python · TensorFlow/Keras · EfficientNetB3 · OpenCV · Streamlit · ReportLab · Google Colab

## Source code

The code and trained model are in a private repository and can be shared on request.

## Team

- **Maadh Ahmed Al-Wahaibi**: UTAS, Muscat, Oman
- **Fatma Ahmed Ali Al Moosawi**: UTAS, Muscat, Oman
- **Ahad Muslem Nasser Al-Battashi**: UTAS, Muscat, Oman

Contact: muad454545@gmail.com

> AEYE is a student project and decision-support demo, not a medical device. Every grade needs review by a qualified clinician.
