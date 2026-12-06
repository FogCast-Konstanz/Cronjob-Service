# TensorFlow's supported Linux wheels require glibc; use slim instead of
# Alpine so the Basic-LSTM runtime can be installed in the production image.
FROM python:3.12.7-slim

RUN apt-get update && apt-get install -y --no-install-recommends cron \
    && rm -rf /var/lib/apt/lists/*

RUN pip install --upgrade pip

COPY requirements.txt /app/requirements.txt
RUN pip install -r /app/requirements.txt

COPY . /app
WORKDIR /app

RUN pip install -e .

RUN crontab -u root crontab.txt

CMD ["cron", "-f"]
