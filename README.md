# Structured Database Laboratory

A collection of database design exercises covering the transformation of real-world requirements into entity-relationship (ER) diagrams and relational schemas.

The repository contains ERD Plus project files and exported PNG diagrams for four case studies. Each experiment demonstrates a practical step in structured database design.

## Experiments

### Experiment 1: ER Diagrams

Conceptual data models created for the following systems:

| Case study | Main entities |
| --- | --- |
| [Car Insurance Company](./Experiment_01_ER%20Diagrams/Car_Insurance_Company.erdplus) | Customer, car, policy, accident, and premium payment |
| [Hospital Management System](./Experiment_01_ER%20Diagrams/Hospital_Management_System.erdplus) | Patient, doctor, test, and examination |
| [Sports Team Performance Tracking](./Experiment_01_ER%20Diagrams/Sports_Team_Performance_Tracking.erdplus) | Team, player, match, and match statistics |
| [University Registrar System](./Experiment_01_ER%20Diagrams/University_Registrar_System.erdplus) | Course, course offering, instructor, student, and enrollment |

PNG exports are available alongside each `.erdplus` source file in the same directory.

### Experiment 2: Relational Tables

Logical relational schemas derived from the ER diagrams. The schemas identify tables, primary keys, foreign keys, attributes, and relationship tables.

| Case study | Relational schema |
| --- | --- |
| [Car Insurance Company](./Experiment_02_Relational%20Tables/Car_Insurance_Company-Relational%20Schema.erdplus) | Customer, car, policy, accident, premium payment, involvement, and coverage |
| [Hospital Management System](./Experiment_02_Relational%20Tables/Hospital_Management_System-Relational%20Schema.erdplus) | Patient, doctor, test, and examination |
| [Sports Team Performance Tracking](./Experiment_02_Relational%20Tables/Sports_Team_Performance_Tracking-Relational%20Schema.erdplus) | Team, player, match, team match, and player match statistics |
| [University Registrar System](./Experiment_02_Relational%20Tables/University_Registrar_System-Relational%20Schema.erdplus) | Course, offering, instructor, student, enrollment, prerequisite, and teaching |

PNG exports are available alongside each `.erdplus` source file in the same directory.

## Repository Structure

```text
Structured-Database-Laboratory/
├── Experiment_01_ER Diagrams/
│   ├── <case-study>.erdplus
│   └── <case-study>.png.png
└── Experiment_02_Relational Tables/
    ├── <case-study>-Relational Schema.erdplus
    └── <case-study>-Relational Schema.png.png
```

## Using the Files

1. Open `.erdplus` files with [ERD Plus](https://erdplus.com/) to view or edit the diagrams.
2. Use the `.png.png` files for a quick read-only preview.
3. Compare the ER diagram and relational schema for each case study to see how entities, relationships, keys, and attributes are converted into tables.

## Case Studies

- Car Insurance Company
- Hospital Management System
- Sports Team Performance Tracking
- University Registrar System