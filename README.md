# 📒 Agenda de Contatos

Sistema de agenda de contatos em linha de comando, feito em **Python** e integrado a um banco de dados **PostgreSQL**. Por meio de um menu interativo no terminal, é possível cadastrar, listar, buscar, atualizar e excluir contatos (CRUD).

## Funcionalidades

| Opção | Ação | Como funciona |
|-------|------|---------------|
| 1 | **Cadastrar contato** | Recebe nome, telefone e e-mail e salva no banco. Avisa se o telefone ou e-mail já estiver cadastrado. |
| 2 | **Listar contatos** | Exibe todos os contatos salvos (ID, nome, telefone e e-mail). |
| 3 | **Buscar contato** | Procura um contato pelo **nome ou telefone**. |
| 4 | **Atualizar contato** | Localiza o contato pelo **ID**, confirma que ele existe e atualiza nome, telefone e e-mail. |
| 5 | **Excluir contato** | Localiza o contato pelo **ID** e pede confirmação (`s/n`) antes de excluir. |
| 6 | **Sair** | Encerra o programa. |

### Validações e tratamento de erros

- O menu aceita apenas números de 1 a 6.
- O ID digitado em atualizar e excluir precisa ser um número inteiro maior que zero.
- `try/except` em todas as operações com o banco, evitando que o programa feche em caso de erro.
- Tratamento específico para telefone ou e-mail duplicados (`UniqueViolation`).
- Mensagens claras quando o contato não é encontrado ou nenhum registro é alterado.
- Consultas SQL parametrizadas (`%s`), que evitam SQL Injection.

## Tecnologias utilizadas

- Python 3
- PostgreSQL
- [`psycopg`](https://www.psycopg.org/psycopg3/) (conexão com o PostgreSQL)
- [`python-dotenv`](https://pypi.org/project/python-dotenv/) e `os` (leitura segura das credenciais do banco)
- VS Code (execução pelo terminal)

## Estrutura do projeto

```
agenda-contatos/
├── menu.py               # Arquivo principal: menu e fluxo do programa
├── main.py               # Cadastro de contatos
├── listar_contatos.py    # Listagem de contatos
├── buscar_contato.py     # Busca por nome ou telefone
├── atualizar_contato.py  # Atualização por ID
├── excluir_contato.py    # Exclusão por ID, com confirmação
├── .gitignore            # Impede o envio do .env ao GitHub
└── .env                  # Credenciais do banco (não incluído no repositório)
```

## Segurança

A senha e os dados de acesso ao banco **não ficam escritos no código**. Eles são guardados em um arquivo `.env`, lido com `python-dotenv` e `os.getenv()`. Esse arquivo não é enviado ao GitHub.

## Como executar o projeto

### 1. Pré-requisitos

- Python 3 instalado
- PostgreSQL instalado e em execução

### 2. Clone o repositório

```bash
git clone https://github.com/leofidelis011/agenda-contatos.git
cd agenda-contatos
```

### 3. Instale as dependências

```bash
pip install "psycopg[binary]" python-dotenv
```

### 4. Crie a tabela no banco de dados

```sql
CREATE TABLE contatos (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    telefone VARCHAR(20) NOT NULL UNIQUE,
    email VARCHAR(150) NOT NULL UNIQUE
);
```

### 5. Configure o arquivo `.env`

Crie um arquivo chamado `.env` na pasta do projeto com os dados do seu banco:

```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=nome_do_banco
DB_USER=seu_usuario
DB_PASSWORD=sua_senha
```

### 6. Execute o programa

```bash
python menu.py
```

## O que aprendi

- Conectar uma aplicação Python a um banco de dados PostgreSQL
- Executar operações de CRUD com SQL a partir do código, usando consultas parametrizadas
- Tratar erros com `try/except`, incluindo erros específicos do banco de dados
- Validar entradas do usuário (menu, IDs e confirmações)
- Proteger informações sensíveis com variáveis de ambiente
- Dividir um programa em vários arquivos, com uma função para cada ação

## Melhorias futuras

- Buscar por parte do nome e mostrar todos os resultados encontrados
- Validar o formato de telefone e e-mail
- Atualizar apenas os campos que o usuário quiser alterar

## Autor

**Leonardo Fidelis**
[LinkedIn](https://www.linkedin.com/in/leonardofidelis008) | [GitHub](https://github.com/leofidelis011)
