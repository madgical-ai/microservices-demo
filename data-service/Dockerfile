FROM python:3.11-slim

LABEL maintainer="AI DevOps Agent"
LABEL description="Data service microservice"
LABEL version="0.1.0"
LABEL name="data-service"

WORKDIR /app

# ---- Copy dependencies manifest first for layer caching ----
COPY requirements.txt .

# ---- Install dependencies ----
RUN pip install --no-cache-dir -r requirements.txt

# ---- Copy application code ----
COPY . ./

# ---- Run the service ----
CMD ["python", "app.py"]
