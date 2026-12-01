FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd -m appuser
USER appuser
ENV APP_TITLE="CEBqwer 방명록" THEME_COLOR="#2563eb"
EXPOSE 5000
CMD ["python", "app.py"]
