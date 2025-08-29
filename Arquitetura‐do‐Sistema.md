# Arquitetura do Sistema

## 1. Visão Geral

Este projeto foi construído utilizando uma **Arquitetura de Microsserviços**, projetada para garantir separação de responsabilidades, escalabilidade e manutenibilidade. O sistema é composto por três componentes principais que operam de forma independente, mas se comunicam através de uma rede definida: um **API Gateway**, um **Serviço de Domínio de Filmes** e um **Banco de Dados**.

A comunicação entre os serviços é realizada via **gRPC**, um protocolo de alta performance ideal para comunicação interna, enquanto a comunicação com o mundo exterior é feita através de uma **API REST** convencional.

## 2. Diagrama da Arquitetura

O fluxo de uma requisição através do sistema segue o padrão abaixo:

```mermaid
graph TD
    A[Cliente Externo] -- 1. Requisição HTTP/JSON --> B(API Gateway);
    B -- 2. Chamada gRPC --> C(Movies Service);
    C -- 3. Query/Comando --> D[(MongoDB)];
    D -- 4. Retorno dos Dados --> C;
    C -- 5. Resposta gRPC --> B;
    B -- 6. Resposta HTTP/JSON --> A;
```
## 3. Componentes do Sistema

#### 3.1. API Gateway (`api-gateway`)

* Responsabilidade: É a única porta de entrada para o sistema. Ele expõe uma API RESTful para os clientes externos, lida com a tradução de protocolos (HTTP <-> gRPC) e delega as operações para os serviços internos.

* Tecnologias: Go, `net/http`, `gorilla/mux`, Cliente gRPC.

#### 3.2. Serviço de Filmes (`movies-service`)
* **Responsabilidade:** Contém toda a lógica de negócio relacionada ao domínio de "Filmes". É o único componente com permissão para acessar o banco de dados. Este serviço não é exposto diretamente à internet.

* **Tecnologias:** Go, Servidor gRPC, `mongo-driver`.

#### 3.3. Banco de Dados (MongoDB)
* **Responsabilidade:** Persistência dos dados. Armazena a coleção de documentos de filmes.

* **Tecnologia:** Imagem Docker oficial do `mongo`.

#### 4. Arquitetura do Código (`movies-service`)
O núcleo de negócio (`movies-service`) foi modelado utilizando a Arquitetura Hexagonal (Portas e Adaptadores). Esta abordagem garante que a lógica de negócio permaneça completamente isolada de detalhes de infraestrutura.

* **Núcleo de Domínio (`/service`):** Contém a lógica de negócio pura e as definições das "Portas" (interfaces `MovieService` e `MovieRepository`).

* **Adaptadores (`/database`, `/grpc_adapter`):**

  * **Adaptador de gRPC (`grpc_adapter`):** Adaptador de entrada que traduz as chamadas gRPC para o núcleo de negócio.

  * **Adaptador de MongoDB (`database`):** Adaptador de saída que implementa a interface `MovieRepository` e se comunica com o banco de dados.

## 5. Containerização e Orquestração
* **Docker:** Cada microsserviço possui seu próprio `Dockerfile` que utiliza um build multi-estágio para criar imagens de produção otimizadas, pequenas e seguras.

* **Docker Compose:** O arquivo `docker-compose.yml` na raiz do projeto orquestra todo o ambiente, gerenciando os containers, a rede virtual e a persistência de dados com volumes.
