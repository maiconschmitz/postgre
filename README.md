# PostgreSQL com Docker Compose

Este repositório, `postgresql`, contém a configuração Docker Compose para executar
a imagem oficial `postgres:15-alpine`. Ele não constrói uma imagem própria.
As opções do servidor são definidas por variáveis de ambiente.

## Pré-requisitos

- [Docker](https://www.docker.com/) instalado
- [Docker Compose](https://docs.docker.com/compose/) instalado

## Configuração

1. Crie um arquivo `.env` na raiz do diretório baseando-se no exemplo:
   ```bash
   cp .env.example .env
   ```
2. Edite o arquivo `.env` conforme sua necessidade:

   ```env
   # Usuário do banco
   POSTGRES_USER=postgres
   
   # Senha do usuário
   POSTGRES_PASSWORD=secret
   
   # Nome do banco de dados inicial
   POSTGRES_DB=postgres

   # Nome da rede Docker compartilhada
   NETWORK_NAME=app_network

   # Caminho para persistência de dados
   DATA_PATH=./data
   ```

> **Nota:** O arquivo `.env` contém credenciais e não deve ser versionado.

## Utilização

### Iniciar o servidor

Para iniciar o serviço em segundo plano:

```bash
docker-compose up -d
```

O PostgreSQL estará acessível em `127.0.0.1:5432`.

### Parar o servidor

Para parar e remover os containers:

```bash
docker-compose down
```

### Verificar logs

Para visualizar os logs:

```bash
docker-compose logs -f
```

## Estrutura

- `docker-compose.yml`: Definição do serviço PostgreSQL.
- `.env.example`: Modelo das variáveis de ambiente.
- `data/`: Diretório persistente para os dados do banco (conforme `DATA_PATH`).
