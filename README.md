# RAG 
This is my learning journey of RAG systems

## Requirements 
- python 3.10 or later

#### Install python using Miniconda
#### Windows
1) Download and install MiniConda from [here](https://docs.anaconda.com/free/miniconda/#quick-command-line-install)
2) Create a new environment using the following command:
```bash
conda create -n rag_env python=3.10
```
3) Activate the environment:
```bash
conda activate rag_env
```

#### Linux (Development Environment)
1) Download the Miniconda installer script:
```bash
wget [https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh](https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh)
```
2) Run the installer:
```bash
bash Miniconda3-latest-Linux-x86_64.sh
```
3) Create a new environment (Python 3.10 is recommended):
```bash
conda create -n rag_env python=3.10 -y
```
4) Activate the environment:
```bash
conda activate rag_env
```
### (Optional) Setup you command line interface for better readability

```bash
export PS1="\[\033[01;32m\]\u@\h:\w\n\[\033[00m\]\$ "
```
## Installation

### Install the required packages

```bash
$ pip install -r requirements.txt
```

### Setup the environment variables

```bash
$ cp .env.example .env
```

Set your environment variables in the `.env` file. Like `OPENAI_API_KEY` value.

## Run the FastAPI server

```bash
$ uvicorn main:app --reload --host 0.0.0.0 --port 5000
```

## POSTMAN Collection

Download the POSTMAN collection from [/assets/mini-rag-app.postman_collection.json](/assets/mini-rag-app.postman_collection.json)