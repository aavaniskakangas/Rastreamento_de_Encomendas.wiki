# Quickstart

## Requirements
- Python 3.10+
- MySQL running locally (or Docker)
- Git

## Install
git clone https://github.com/cairibep/Rastreamento_de_Encomendas.git
cd Rastreamento_de_Encomendas
python -m venv .venv && source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt

## Configure
Create a file named `.env` in the project folder. Put this inside:

DB_USER=your_user
DB_PASS=your_password
DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=encomendas

## Run
uvicorn app.main:app --reload

Now open: http://127.0.0.1:8000
