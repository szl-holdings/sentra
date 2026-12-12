FROM python:3.12-slim@sha256:423ed6ab25b1921a477529254bfeeabf5855151dc2c3141699a1bfc852199fbf
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 PIP_NO_CACHE_DIR=1
WORKDIR /app
COPY requirements.txt ./requirements.txt
RUN python -m pip install --disable-pip-version-check --no-cache-dir --only-binary=:all: 'pip==26.2.1' \
    && python -m pip install --disable-pip-version-check --no-cache-dir --only-binary=:all: -r requirements.txt \
    && python -m pip check
COPY app.py config.json index.html panels.html szl_dsse.py szl_content_address.py szl_logging.py ./
RUN useradd --create-home --uid 1000 --shell /usr/sbin/nologin szl
USER szl
EXPOSE 7860
CMD ["uvicorn","app:app","--host","0.0.0.0","--port","7860","--no-server-header"]
