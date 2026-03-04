🍽️ API de Restaurantes – FastAPI + Consumo de API Externa

Projeto desenvolvido para praticar:

Consumo de API externa com requests

Manipulação de JSON

Criação de endpoints com FastAPI

Geração de arquivos .json

Estruturação inicial de backend

📌 Sobre o Projeto

Este projeto consome a API pública:

https://guilhermeonrails.github.io/api-restaurantes/restaurantes.json

A partir dela, o sistema:

📥 Baixa os dados dos restaurantes

📂 Separa os restaurantes por nome

💾 Gera arquivos .json individuais para cada restaurante

🚀 Expõe endpoints via FastAPI para consulta dos dados

🛠 Tecnologias Utilizadas

Python 3

FastAPI

Requests

Uvicorn

📂 Estrutura do Projeto
RESTaurantes/
│
├── app.py              # Script para consumir API e gerar JSONs
├── main.py             # API construída com FastAPI
├── requirements.txt
├── .gitignore
└── venv/
🔧 Configuração do Ambiente

1️⃣ Criar ambiente virtual
python3 -m venv venv

2️⃣ Ativar ambiente

Mac/Linux:

source venv/bin/activate

Windows:

venv\Scripts\activate

3️⃣ Instalar dependências
pip install -r requirements.txt

Se ainda não existir:

pip install fastapi uvicorn requests
pip freeze > requirements.txt

▶️ Executando o Projeto
Gerar arquivos JSON separados
python3 app.py

Isso criará arquivos como:

McDonald's.json

Burger King.json

KFC.json

etc.

Rodar a API
uvicorn main:app --reload

Acesse no navegador:

http://127.0.0.1:8000/docs

Interface automática do Swagger.

🔌 Endpoints Disponíveis
GET /api/hello

Retorna:

{
  "Hello": "World!"
}
GET /api/restaurantes/

Retorna todos os restaurantes:

/api/restaurantes/

Filtrar por nome:

/api/restaurantes/?restaurante=KFC
📚 Conceitos Praticados

Requisições HTTP (GET)

Status code

Query parameters

Manipulação de listas e dicionários

Estruturação de API REST

Separação de responsabilidades

🎯 Objetivo Profissional

Este projeto faz parte da minha trilha de desenvolvimento com foco em:

Backend Python

Automação

Integração com APIs

Estruturação de serviços REST