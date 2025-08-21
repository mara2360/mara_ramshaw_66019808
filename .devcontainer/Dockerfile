FROM mcr.microsoft.com/devcontainers/universal:2

USER root
SHELL ["/bin/sh", "-c"]

RUN apt-get update && \
    apt-get install -y nodejs npm python3 python3-pip python3-dev build-essential && \
    rm -rf /var/lib/apt/lists/*

RUN pip3 install --upgrade pip
RUN pip3 install django flask pymongo dnspython

RUN mkdir -p /data/db

EXPOSE 3000 5000 8000 27017

USER vscode
