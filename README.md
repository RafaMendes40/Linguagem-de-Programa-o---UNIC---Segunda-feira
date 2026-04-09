# Sistema Escolar - Trabalho de Programação 📚

Este é um sistema web acadêmico desenvolvido em Python utilizando o microframework **Flask** para o back-end e **PostgreSQL** como banco de dados. O sistema permite gerenciar o cadastro de alunos, professores e o lançamento de notas.

## 🚀 Funcionalidades

* **Autenticação de Usuários:** Login para Administradores e Usuários comuns.
* **Dashboard Administrativo:** Listagem de alunos cadastrados.
* **Gestão de Alunos:** Cadastro de novos alunos com informações pessoais (Nome, Mãe, CPF, RG, Data de Nascimento e Senha).
* **Gestão de Professores:** Cadastro de professores e turmas associadas.
* **Gestão de Notas:** Lançamento de notas (N1, N2, N3) e cálculo automático de média.
* **Operações CRUD:** Funções prontas para consultar, inserir, atualizar e deletar registros no banco de dados.

## 📋 Pré-requisitos

Para rodar este projeto na sua máquina, você precisará ter instalado:

* [Python 3.x](https://www.python.org/downloads/)
* [PostgreSQL](https://www.postgresql.org/download/)
* [Git](https://git-scm.com/downloads) (opcional, para clonar o repositório)

## 🛠️ Configuração do Banco de Dados

O sistema utiliza o PostgreSQL. Siga os passos abaixo para preparar o banco de dados antes de executar a aplicação.

1. Abra o `pgAdmin` ou o terminal do PostgreSQL (psql).
2. Crie um banco de dados chamado `escola`:
   ```sql
   CREATE DATABASE escola;

3. Conecte-se ao banco "ESCOLA" e execute o script abaixo para criar as tabelas necessárias:
   -- Tabela de Alunos
CREATE TABLE alunos (
    id_aluno SERIAL PRIMARY KEY,
    nome_aluno VARCHAR(100) NOT NULL,
    nome_mae VARCHAR(100),
    cpf VARCHAR(14) UNIQUE,
    rg VARCHAR(20),
    data_nasc DATE,
    senha VARCHAR(50) NOT NULL
);

-- Tabela de Professores
CREATE TABLE professores (
    id_professor SERIAL PRIMARY KEY,
    nome_professor VARCHAR(100) NOT NULL,
    cpf VARCHAR(14) UNIQUE,
    turma_associada VARCHAR(50),
    senha VARCHAR(50) NOT NULL
);

-- Tabela de Notas
CREATE TABLE notas (
    id_nota SERIAL PRIMARY KEY,
    id_aluno INT REFERENCES alunos(id_aluno) ON DELETE CASCADE,
    n1 NUMERIC(5,2),
    n2 NUMERIC(5,2),
    n3 NUMERIC(5,2),
    media NUMERIC(5,2)
);

4. Atenção às Credenciais: Por padrão, o arquivo conexao.py está configurado para acessar o banco local com a senha 35460 e o usuário postgres.
Caso a senha do seu PostgreSQL seja diferente, abra o arquivo conexao.py e altere a variável password para a sua senha real.

# Instalação e Execução 

1. Clone o repositorio:
  git clone [https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git](https://github.com/RafaMendes40/Linguagem-de-Programa-o---UNIC---Segunda-feira))
  cd SEU_REPOSITORIO

2. Crie um ambiente virtual para rodar as bibliotecas do python:
   python -m venv venv
3. Ative o ambiente virtual
   Windows: venv\Scripts\activate
   MAC: source venv/bin/activate

4. Instale as dependecias necessárias
   pip install Flask psycopg2

5. Inicie o servidor:
  python app.py

6. Acesse no Navegador:
  Abra o seu navegador e acesse: http://127.0.0.1:5000/


# Objetivo do programa

Este projeto é um sistema de gestão escolar construído com a linguagem Python e o microframework Flask para interface web, utilizando PostgreSQL para o armazenamento de dados.

🎯 Objetivos do Sistema
O objetivo principal é digitalizar o controle de uma escola, permitindo:

Controle de Acesso: Garantir que apenas pessoas autorizadas (com usuário e senha) acessem os dados.

Gestão de Cadastros: Facilitar o registro de novos alunos e novos professores com seus dados essenciais.

Visualização de Registros: Disponibilizar um painel (Dashboard) para consultar rapidamente os alunos matriculados.

Processamento de Notas: Possuir a capacidade lógica de receber notas de avaliações e calcular a média do aluno automaticamente.
