ARG BUILD_FROM=ghcr.io/home-assistant/amd64-base-python:3.12-alpine3.20
FROM ${BUILD_FROM}

WORKDIR /app

# pytuya-pilot-wire holds everything that knows Tuya. It comes from PyPI, at the version pinned in
# pyproject.toml.
COPY pyproject.toml /app/
COPY src /app/src
RUN pip install --no-cache-dir /app \
    && rm -rf /app/src /app/pyproject.toml /app/build

COPY run.sh /run.sh
RUN chmod a+x /run.sh

CMD ["/run.sh"]
