# ECE 549 Final Project

## Title
VLM-Guided Learning for Safety-Critical Object Detection in Autonomous Driving

## Objective
Investigate whether pretrained vision-language representations can improve the generalization of a conventional object detector to rare and safety-critical objects in autonomous driving scenes.

## Dataset
CODA2022

## Planned Experiments
1. Dataset analysis
2. YOLO baseline
3. Candidate recall and failure analysis
4. SigLIP2 zero-shot classification on GT crops
5. SigLIP2 linear probing
6. YOLO + SigLIP2 candidate reranking

## Project Structure

- `papers/`: Related papers
- `notebooks/`: Exploration and experiments
- `src/`: Reusable Python code
- `configs/`: Configuration files
- `splits/`: Train/dev split definitions
- `outputs/`: Experiment outputs
- `report/`: Progress and final report materials
