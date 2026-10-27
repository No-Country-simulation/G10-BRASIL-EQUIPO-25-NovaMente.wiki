# Manual de instalação e execução do NovaMente

Este documento consolida todas as instruções necessárias para clonar, configurar o ambiente de desenvolvimento, executar o backend (FastAPI) e o frontend (Next.js).

---

## 1. Pré-requisitos do Sistema (Ubuntu / Linux)
Antes de iniciar, certifique-se de que o sistema possui as ferramentas básicas de compilação, o gerenciador de pacotes Node.js e o Git instalados.

Atualize os pacotes do sistema:
```bash
sudo apt update && sudo apt upgrade -y
```

---

## 2. Clonagem do Repositório e Mudança para a Branch de Desenvolvimento
Abra o terminal, escolha o diretório de preferência e execute:

```bash
# Clone o repositório oficial
git clone https://github.com/No-Country-simulation/G10-BRASIL-EQUIPO-25-NovaMente.git

# Entre na pasta do projeto
cd G10-BRASIL-EQUIPO-25-NovaMente

# Mude para a branch develop
git checkout develop
git pull origin develop
```

---

## 3. Configuração do Python 3.11 com `pyenv` (Backend)
O backend do NovaMente utiliza o **Python 3.11**. Caso a sua distribuição Linux venha com outra versão nativa, utilize o `pyenv` para evitar conflitos.

### 3.1. Instalar dependências de compilação
```bash
sudo apt install -y build-essential curl git \
  libssl-dev zlib1g-dev libbz2-dev libreadline-dev \
  libsqlite3-dev libffi-dev liblzma-dev \
  libncurses-dev xz-utils tk-dev pkg-config \
  libjpeg-dev python3-dev
```

### 3.2. Instalar o `pyenv` e configurar o Shell
```bash
curl -fsSL https://pyenv.run | bash

echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
echo '[[ -d "$PYENV_ROOT/bin" ]] && export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(pyenv init -)"' >> ~/.bashrc

source ~/.bashrc
```

### 3.3. Instalar o Python 3.11.18
```bash
pyenv install 3.11.18
pyenv versions
```

---

## 4. Configuração e Execução do Backend (FastAPI)

### 4.1. Acessar a pasta do backend
```bash
cd backend
```

### 4.2. Criar e ativar o ambiente virtual
```bash
~/.pyenv/versions/3.11.18/bin/python -m venv venv
source venv/bin/activate
```

### 4.3. Instalar dependências Python
```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4.4. Configurar as Variáveis de Ambiente (`.env`)
Crie o arquivo `.env` na raiz da pasta `backend/`:
```bash
touch .env
```
Adicione o seguinte conteúdo com a sua chave real da API do Google Gemini:
```env
# [OBRIGATÓRIO] Chave da API do Google Gemini (Gerada no Google AI Studio)
GOOGLE_API_KEY=sua_chave_api_do_google_aqui

# Configurações do motor e persistência
MODELO_LLM=gemini-3.5-flash-lite
CHROMA_DIR=./chroma_db
DEBUG=true
```

### 4.5. Iniciar o Servidor do Backend
```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```
* **API REST:** `http://localhost:8000`
* **Swagger Docs:** `http://localhost:8000/docs`

---

## 5. Configuração e Execução do Frontend (Next.js)
Abra uma **nova aba ou janela do terminal**, mantendo o backend rodando.

### 5.1. Acessar a pasta do frontend
```bash
cd frontend
```

### 5.2. Configurar o arquivo de ambiente local (`.env.local`)
```bash
touch .env.local
```
Adicione o conteúdo:
```env
API_BASE_URL=http://localhost:8000
NEXT_PUBLIC_API_MOCK=0
```

### 5.3. Instalar dependências Node.js e executar
```bash
npm install
npm run dev
```
* **Interface Web:** `http://localhost:3000`

---
