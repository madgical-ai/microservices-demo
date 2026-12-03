FROM python:3.11-slim

LABEL maintainer="AI DevOps Agent"
LABEL description="Data service"
LABEL version="0.1.0"
LABEL name="data-service"

WORKDIR /app

# ---- Copy dependencies manifest first for layer caching ----
COPY data-service/requirements.txt .

# ---- Install dependencies ----
RUN pip install --no-cache-dir -r requirements.txt

# ---- Copy application code ----
COPY data-service/ ./

EXPOSE 4000

CMD ["python", "app.py"]
