# Instructions to run this script

## 1. Clone this repository

1. Open VS Code or any other IDE
2. Files > Open folder
3. Select Desktop
4. Open New Terminal
5. Write the following commands

```bash
git clone https://github.com/Aaditya-Vaid/offer-detection.git
cd offer-dectection
```

## 2. Create environment variables
Create a new file named .env and paste these variables in the file.
```bash
azure_openai_api_key = your-secret-api-key
azure_endpoint = your-azure-endpoint
azure_openai_api_version = version-as-written-in-endpoint
```

## 3. Create virtual environment and Install dependencies

```bash
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## 4. Run the script
Before running make the following changes.

1. Paste your csv file path in ```CSV_FILE_PATH``` variable.

   CSV file must contain atleast ```brand name``` and ```brand url```.

   On line number 26 in ```main.py```

   ```python
   ...
   CSV_FILE_PATH = Path(
       r"paste\your\path\here\your_csv_file.csv" <--- paste your path here
   )
   JSON_FILE_PATH = CSV_FILE_PATH.with_suffix(".json")
   ...
   ```
2. Change the model.

   On line number 699 in ```main.py```

   ```python
   ...
   agent = OpenAIAgent(
     model="gpt-4o-mini", <--- change with the model you are using
     ocrTexts=keep_text_only)
   offers, tokens_used = agent.run_classification_agent()
   ...
   ```
3. Run the script
   ```bash
   python main.py
   ```
