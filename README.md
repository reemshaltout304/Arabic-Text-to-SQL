# Arabic Text-to-SQL

## Project Overview
This project explores different approaches for converting Arabic natural language questions into SQL queries using Natural Language Processing (NLP) and Transformer-based models.

The main objective is to investigate how Arabic questions can be processed and translated into SQL through different model pipelines.

## Approaches Implemented

Three approaches are explored in this project:

### 1. Arabic to English Translation
- Model: `Helsinki-NLP/opus-mt-ar-en`
- Translates Arabic questions into English.
- Saves the translated questions into a CSV file.

### 2. Direct Arabic to SQL
- Model: `T5-small`
- Uses a text-to-text generation approach to attempt direct Arabic-to-SQL conversion.
- Includes Arabic text normalization.

### 3. Arabic to English to SQL
- Arabic-to-English translation using MarianMT.
- English-to-SQL generation using T5-small.
- Saves Arabic questions, English translations, actual SQL queries, and predicted SQL queries.

## Technologies & Libraries

- Python
- Hugging Face Transformers
- MarianMT
- T5-small
- Pandas
- Scikit-learn
- JSON

## Dataset

The project was originally designed to use the `AR_spider.jsonl` dataset.

The dataset is not included in this repository and must be obtained separately to run the experiments.

The notebook expects JSONL records containing:
- `arabic`: Arabic natural language question.
- `query`: Corresponding SQL query.

## Project Structure

```text
Arabic-Text-to-SQL/
│
├── Arabic_Text_to_SQL.ipynb
└── README.md
```

## How to Run

1. Open the notebook using Google Colab.
2. Install the required Python libraries.
3. Obtain the required AR-Spider dataset.
4. Upload `AR_spider.jsonl` to the Colab environment.
5. Run the notebook cells sequentially.
6. Review the generated CSV outputs.

## Evaluation

The notebook includes an experimental SQL comparison approach and confusion matrix implementation.

The evaluation methodology and metrics require further validation before reliable performance results can be reported.

## Current Limitations

- The dataset is not included in the repository.
- The experiments use pretrained models without project-specific fine-tuning.
- Generated SQL queries have not been validated through database execution.
- Evaluation requires further improvement.

## Future Improvements

- Fine-tune transformer models on Arabic Text-to-SQL datasets.
- Improve SQL evaluation using Exact Match and Execution Accuracy.
- Explore larger and more specialized language models.
- Add database execution and validation.
- Improve Arabic language understanding and query generation.

---

**Author:** Reem Shaltout

**Field:** Artificial Intelligence | Natural Language Processing | Text-to-SQL
