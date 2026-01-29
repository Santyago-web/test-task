ARG PYTHON_VERSION=3.11-alpine
FROM python:${PYTHON_VERSION}
WORKDIR /app
RUN adduser -D appuser
COPY app.py .
ENV PYTHONUNBUFFERED=1
USER appuser
EXPOSE 8080
CMD ["python", "app.py"]
