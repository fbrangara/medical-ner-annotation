# Medical Text Annotation Project

## Project Overview
This project demonstrates Named Entity Recognition (NER) annotation on medical text. The dataset consists of 20 patient records annotated for symptoms, medications, and diagnoses.

## Objective
The goal is to create a labeled dataset that can be used to train AI models for extracting key medical information from clinical notes.

## Tools Used
- Doccano (for annotation)
- Python (for data handling)
- JSONL format (for storing labels)

## Dataset Description
- `id`: Unique identifier for each record
- `text`: Patient report or medical statement
- `label`: List of annotated entities with start index, end index, and entity type

## Annotation Guidelines
Refer to the `Annotation_Guidelines.pdf` file.

## Sample Annotation
```json
{"id":161,"text":"Patient reports fever and headache for the past two days.","label":[[16,21,"Symptom"],[26,35,"Symptom"]]}

##Key Learnings

*Learned NER annotation for medical text

*Practiced using Doccano and JSONL

*Prepared dataset suitable for AI model training
