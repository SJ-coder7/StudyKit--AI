# StudyKit AI

StudyKit AI is a Python application that turns lecture materials into study resources. Users can upload PDF lecture notes or audio recordings and generate a summary, flashcards, and an interactive quiz.

## Features

- Upload PDF lecture materials.
- Upload MP3 and M4A audio recordings.
- Extract text from PDFs with `pypdf`.
- Transcribe audio with Amazon Transcribe.
- Generate a study summary, flashcards, and a multiple-choice quiz with Amazon Bedrock (Amazon Nova Micro).
- Take the generated quiz in the Streamlit interface and receive a score with answer feedback.

## Architecture

```mermaid
flowchart TD
    A[User uploads PDF or audio] --> B[Streamlit application]
    B --> C{File type}
    C -->|PDF| D[pypdf text extraction]
    C -->|MP3 / M4A| E[Amazon S3]
    E --> F[Amazon Transcribe]
    D --> G[Lecture text]
    F --> G
    G --> H[Amazon Bedrock - Nova Micro]
    H --> I[Summary, flashcards, quiz]
    I --> J[StudyKit AI results and interactive quiz]
```

## Technologies

- Python
- Streamlit
- boto3
- Amazon S3
- Amazon Transcribe
- Amazon Bedrock — Amazon Nova Micro
- pypdf
- certifi

## How it works

1. The user selects a PDF, MP3, or M4A file in the Streamlit app.
2. The application uploads the file to Amazon S3.
3. For PDFs, lecture text is extracted locally. For audio, Amazon Transcribe converts the recording into text.
4. The extracted or transcribed lecture text is sent to Amazon Bedrock.
5. Bedrock generates a study pack containing a summary, flashcards, and quiz questions.
6. The application displays the generated material and lets the user complete and score the quiz.

## Experiment results

The application was tested with three PDF files, three MP3 recordings, and three M4A recordings (nine runs total).

| File format | Successful runs | Average processing time | p50 latency | p95 latency | Average flashcards |
|---|---:|---:|---:|---:|---:|
| PDF | 3/3 | 6.81 s | 6.89 s | 7.34 s | 16.33 |
| MP3 | 3/3 | 39.55 s | 36.65 s | 46.04 s | 15.67 |
| M4A | 3/3 | 40.31 s | 39.68 s | 44.59 s | 15.67 |

Across all nine formal tests:
- Successful runs: **9/9 (100%)**
- Average processing time: **28.89 seconds**
- Average flashcards generated: **15.89**
- Quiz questions generated: **10 per run**

**Latency note:** p50 is the median. p95 values are interpolated estimates from only three runs per file format, so they should be treated as indicative rather than reliable estimates of production tail latency. Audio processing time includes transcription; PDF processing time does not. Bedrock token counts were tracked separately and do not include Amazon Transcribe usage. These results describe this small test set and do not guarantee performance for all files.

## Running the application

The project uses Python and Streamlit. After cloning the repository, create and activate a virtual environment, install the project's dependencies, configure AWS credentials and the required settings, and start the app from the project root:

```bash
streamlit run app/main.py
```

AWS access is required for the S3, Transcribe, and Bedrock features. Do not commit AWS credentials, `.env` files, uploaded lecture materials, or other private data.

> **Project status:** Core PDF and audio upload, transcription, study-pack generation, and interactive quiz flows have been implemented and tested. Setup instructions and dependency files will be expanded as the repository is populated with the application source.

## Future improvements

- Add more study-pack presentation themes.
- Expand automated tests for file handling and generated content.
- Evaluate the accuracy and usefulness of generated study materials with a larger test set.
- Measure latency with more runs to produce more reliable percentile estimates.
