# Guia de Instalação e Execução

Este guia fornece os passos necessários para configurar o ambiente de desenvolvimento e executar a aplicação completa em uma máquina local.

## 1. Pré-requisitos

Antes de começar, certifique-se de que você tem as seguintes ferramentas instaladas e configuradas no seu sistema:

* **Git:** Para clonar o repositório. ([Download](https://git-scm.com/))
* **Docker:** Para a criação e gerenciamento dos containers. ([Download](https://www.docker.com/products/docker-desktop/))
* **Docker Compose:** Para a orquestração dos serviços. (Geralmente já vem incluído no Docker Desktop).

## 2. Configuração do Projeto

1.  **Clone o Repositório**
    Abra seu terminal e clone o projeto a partir do GitHub:
    ```bash
    git clone [https://github.com/alenrique/Movies-microservices.git](https://github.com/alenrique/Movies-microservices.git)
    ```

2.  **Navegue até a Pasta do Projeto**
    ```bash
    cd Movies-microservices
    ```

## 3. Executando a Aplicação

Com o Docker em execução na sua máquina, utilize um único comando do Docker Compose para construir as imagens dos microsserviços e iniciar todos os containers (API Gateway, Movies Service e MongoDB).

```bash
docker-compose up --build
```

* A flag `--build` garante que as imagens Docker sejam construídas a partir das versões mais recentes do código-fonte nos `Dockerfile`s.

* Aguarde até que os logs de todos os serviços se estabilizem. Você verá mensagens indicando que o banco de dados está pronto para aceitar conexões e que os servidores gRPC e HTTP estão "escutando" em suas respectivas portas.

## 4. Verificação
Após a inicialização completa, o sistema estará pronto para uso:

* **API REST:** A API estará disponível para ser consumida em `http://localhost:8080/movies`.

* **Documentação da API (Swagger):** A documentação interativa pode ser acessada no seu navegador em `http://localhost:8080/swagger/index.html`.

Para parar todos os serviços de forma segura, volte ao terminal onde o docker-compose está rodando e pressione `Ctrl+C`.