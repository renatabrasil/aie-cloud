FROM python:3.11-slim

USER appuser

WORKDIR /app

COPY . .


RUN pip install -r requirements.txt --no-cache-dir


CMD ["python", "app.py"]