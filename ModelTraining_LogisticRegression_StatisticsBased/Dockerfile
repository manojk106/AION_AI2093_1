FROM python:3.10-slim-buster
LABEL "usecase"="AI2093"
LABEL "usecase_test"="AI2093_test"
COPY  requirements.txt requirements.txt
COPY  config.json config.json
COPY  aionCode.py aionCode.py
COPY  utility.py utility.py
RUN pip install --no-cache-dir -r requirements.txt