FROM python:3.12-alpine
WORKDIR /backend
RUN adduser -D person
COPY --chown=person:person backend.py .
USER person
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/', timeout=2)"
ENTRYPOINT ["python", "backend.py"]
