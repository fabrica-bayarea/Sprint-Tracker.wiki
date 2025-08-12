# Novo Trello: Visão Geral do Sistema

### 1. Introdução

Este documento fornece uma visão geral do **Novo Trello**, uma plataforma colaborativa de gerenciamento de tarefas baseada na metodologia Kanban. O sistema permite que usuários criem quadros, organizem tarefas em listas e movam cartões através de diferentes estágios do fluxo de trabalho.

O objetivo deste documento é apresentar a arquitetura, as funcionalidades e os principais componentes do sistema para orientar desenvolvedores e outras partes interessadas.

### 2. Funcionalidades Principais

O sistema oferece as seguintes capacidades:

#### 2.1. Gestão de Contas e Segurança
* **Autenticação por E-mail:** Usuários podem se registrar e fazer login com e-mail e senha. A sessão é gerenciada via `JWT` (JSON Web Tokens) armazenados em cookies `HTTP-only` para maior segurança.
* **Autorização via OAuth 2.0:** Login integrado com provedores externos, como **Google** e **Microsoft**.
* **Recuperação de Conta:** Usuários que esqueceram a senha podem solicitar um código de verificação, que é enviado por e-mail, para redefini-la.
* **Gerenciamento de Perfil:** Usuários podem editar suas informações de perfil e apagar a própria conta.

#### 2.2. Gestão de Projetos (Kanban)
* **Gerenciamento de Quadros:** Usuários podem criar quadros para organizar seus projetos.
* **Gerenciamento de Listas:** Dentro de um quadro, usuários podem criar, editar, mover e apagar listas para representar os estágios do fluxo de trabalho (ex: "A Fazer", "Em Andamento", "Concluído").
* **Gerenciamento de Tarefas:** Usuários podem criar, editar, mover e apagar tarefas (cartões) entre as listas.

#### 2.3. Documentação de API
* **Swagger:** A documentação da API RESTful está disponível e pode ser acessada para consulta de endpoints, modelos de dados e testes.

### 3. Arquitetura do Sistema

O aplicativo segue uma arquitetura de microsserviços em contêineres, orquestrada para rodar de forma coesa.

#### Componentes

- Proxy Reverso (NGINX): Atua como porta de entrada da aplicação. Requisições que começam com o prefixo /api/ são direcionadas para o Backend, enquanto as demais são enviadas para o Frontend. Isso permite que ambos rodem sob o mesmo domínio.

- Frontend (Next.js): A interface com a qual o usuário interage diretamente. Responsável por toda a parte visual e pela experiência do usuário.

- API Backend (NestJS): Responsável por processar todas as funcionalidades, regras de negócio e pela comunicação com o banco de dados e serviços externos.

- Banco de Dados (PostgreSQL): Armazena de forma persistente todas as informações da aplicação, como dados de usuários, quadros, listas e tarefas.

- APIs Externas (Google/Microsoft): Utilizadas para o fluxo de autorização OAuth 2.0, permitindo que os usuários façam login através de suas contas existentes nesses provedores. 

A estrutura de alto nível é representada pelo diagrama abaixo

```mermaid
graph TD
    subgraph "Usuário"
        Cliente["Navegador Web"]
    end

    subgraph "Infraestrutura"
        Proxy["Proxy Reverso <br/>(Nginx)"]
    end

    subgraph "Aplicação"
        Frontend["Frontend <br/>(Next.js)"]
        Backend["Backend <br/>(NestJS)"]
    end

    subgraph "Dados & Serviços"
        BD["Banco de Dados <br/>(PostgreSQL)"]
        ServicosExternos["APIs Externas <br/>(Google, Microsoft)"]
    end

    Cliente --> Proxy
    Proxy -->|Requisições da interface| Frontend
    Proxy -->|"Requisições da API (/api)"| Backend
    Frontend -->|Chamadas de API| Backend
    Backend --> BD
    Backend --> ServicosExternos
```
