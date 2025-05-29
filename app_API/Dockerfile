FROM python:3.9

WORKDIR /app

# Copiez d'abord le fichier requirements.txt et installez les dépendances
COPY ./app/requirements.txt /app/requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

# Copiez le reste de l'application
COPY ./app /app
COPY ./data /app/data

# Définissez les variables d'environnement
ENV MODEL_PATH=/app/model.pkl
ENV DATA_PATH=data/data.parquet.gzip
ENV DATA_TEST_PATH=data/test_df_cleaned.parquet.gzip
ENV PORT=8080

# Exposez le port
EXPOSE $PORT

# Commande pour exécuter l'application
CMD ["sh", "-c", "uvicorn main:app --host 0.0.0.0 --port $PORT"]
