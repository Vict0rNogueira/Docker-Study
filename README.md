# Docker-Study

Projeto de estudo de Docker com uma aplicação simples em FastAPI e configuração de `docker-compose`.

## Estrutura do projeto

- `Dockerfile` - define a imagem Docker para a aplicação FastAPI.
- `docker-compose.yml` - orquestra os serviços `app` e `db` (MySQL).
- `requirements.txt` - dependências Python do projeto.
- `app/main.py` - aplicação FastAPI com rota básica.

## Tecnologias

- Python 3.12
- FastAPI
- Uvicorn
- Docker
- Docker Compose
- MySQL (serviço de banco de dados apenas configurado no `docker-compose`)

## Instalação e execução

### 1. Build da imagem Docker

No diretório do projeto, execute:

```bash
docker-compose build
```

### 2. Iniciar os containers

```bash
docker-compose up
```

Isso iniciará:

- `app` em `http://localhost:8000`
- `db` MySQL em `localhost:5000`

### 3. Acessar a aplicação

Abra no navegador ou use curl:

```bash
curl http://localhost:8000/
```

Resposta esperada:

```json
{"message": "Hello World"}
```

## Observações

- O serviço `db` está configurado com as variáveis de ambiente:
  - `MYSQL_ROOT_PASSWORD=123456`
  - `MYSQL_DATABASE=testdb`
- O volume `mysql_data` persiste os dados do MySQL entre reinícios.
- O serviço `app` monta `./app` em `/code/app`, o que permite atualizações em tempo real durante o desenvolvimento.

## Comandos úteis

- Parar e remover os containers:

```bash
docker-compose down
```

- Reiniciar com rebuild:

```bash
docker-compose up --build
```

## Rota disponível

- `GET /` - retorna `{"message": "Hello World"}`
