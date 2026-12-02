# data-service/Dockerfile
FROM python:3.11-slim

WORKDIR /app

# ---- Copy requirements and install ----
COPY data-service/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# ---- Copy application code ----
COPY data-service/ ./

# ---- Run the service ----
CMD ["python", "app.py"]
