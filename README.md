# Mental Health Literacy Across Psychology Students and Large Language Models

Data, materials, and analysis code for the study *Mental Health Literacy Across Psychology Students and Large Language Models: Comparative Study*.

## Contents

| File | Description |
|---|---|
| `analysis_MH.Rmd` | R Markdown notebook that reproduces all analyses, tables, and figures of the manuscript and Multimedia Appendix 1 |
| `data/item_key.csv` | One row per statement with its type (myth or fact), label, SoSci Survey variable, English wording, and expert agreement |
| `data/data_students.csv` | Anonymized student data (SoSci Survey export, completed questionnaires) |
| `data/llm_responses.csv` | Raw responses of the four LLMs (80 runs per statement and model) |
| `data/data_expertrating.csv` | Anonymized ratings of the 5 independent experts |
| `German_statements.pdf` | Original German version of the 30 statements presented to the students |

The English statements and the prompt presented to the LLMs are reported in the manuscript (Tables 1 and 2 and the Procedure section) and in `data/item_key.csv`.

## Coding

**Student data.** Each statement is stored in the SoSci Survey variable listed in `data/item_key.csv` and coded 1 = correct, 2 = incorrect, 3 = do not know. Gender (A001) is stored with one variable per option (A001_01 male, A001_02 female, A001_03 diverse or not specified), coded 1 = not selected and 2 = selected. A003_01 is age, A004 the degree program (1 = Bachelor, 2 = Master), and A005 the semester (1–6 = semesters 1–6 of the Bachelor program, 7–10 = semesters 1–4 of the Master program).

**LLM data.** Each row is one response. `raw_response` contains the complete response of the model, `run` the run number (1–80), and `code` the classification relative to the answer key (0 = accurate, 1 = inaccurate, 2 = do not know).

**Expert data.** Variables M001_01 to M001_30 contain the classification of each statement (1 = myth, 2 = fact). The statement number corresponds to `item_no` in `data/item_key.csv`.

## Reproducing the analyses

The notebook was run with R 4.5.2 and requires the packages dplyr, tidyr, readr, purrr, ggplot2, scales, patchwork, lme4, emmeans, gghalves, and blme. Open `analysis_MH.Rmd` in RStudio with this folder as the working directory and knit the notebook. All tables and figures are written to `output/`.
