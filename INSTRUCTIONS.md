# Instructions to run this script

## Clone this repository

1. Open VS Code or any other IDE
2. Files > Open folder
3. Select Desktop
4. Open New Terminal
5. Write the following commands

```bash
git clone https://github.com/Aaditya-Vaid/offer-detection.git
cd offer-dectection
```

## Change environment variables

```bash
azure_openai_api_key = your-secret-api-key
azure_endpoint = your-azure-endpoint
azure_openai_api_version = version-as-written-in-endpoint
```

## Create virtual environment and Install dependencies

```bash
python venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Run the script

```bash
python main.py
```
