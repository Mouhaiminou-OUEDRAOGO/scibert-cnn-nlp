
FROM python:3.10

WORKDIR /app

# Configuration Python
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

# Installation des dépendances système
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# Installation des dépendances Python
COPY requirements.txt ./

RUN python -m pip install --no-cache-dir \
    --index-url https://download.pytorch.org/whl/cpu \
    torch==2.3.1+cpu

RUN python -m pip install --no-cache-dir -r requirements.txt \
    && python -m pip check

# Copie des fichiers de l'application
COPY main.py my_data.csv ./

# Configuration Streamlit
EXPOSE 8501

# Lancement de l'application
CMD ["streamlit", "run", "main.py", "--server.port=8501", "--server.address=0.0.0.0"]
