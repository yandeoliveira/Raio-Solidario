# Raio Solidário - Plataforma de Doações

Este projeto é uma aplicação web desenvolvida em Python com o framework **Flask** para conectar doadores a organizações carentes, facilitando a doação de recursos de forma segura e eficiente.

O projeto foi refatorado e modernizado para atender aos padrões profissionais, incluindo um novo design responsivo com **Bootstrap 5** e uma arquitetura de código modular.

## 🚀 Tecnologias Utilizadas

*   **Backend:** Python, Flask
*   **Banco de Dados:** SQLAlchemy (SQLite)
*   **Autenticação:** Flask-Login
*   **Frontend:** HTML5, CSS3, JavaScript, Bootstrap 5

## 📦 Estrutura do Projeto

O código foi organizado em *Blueprints* para modularização das rotas:

```
raio-solidario/
├── src/
│   ├── app.py                # Ponto de entrada da aplicação (Factory Pattern)
│   ├── models.py             # Definições dos modelos de dados (SQLAlchemy)
│   ├── config/               # Configurações de ambiente (Desenvolvimento/Produção)
│   ├── auth/                 # Lógica de autenticação (Flask-Login)
│   ├── blueprints/           # Módulos de rotas (main, doador, organizacao)
│   │   ├── main.py
│   │   ├── doador.py
│   │   └── organizacao.py
│   ├── static/               # Arquivos estáticos (CSS, JS, Imagens)
│   │   ├── style.css         # Estilos customizados (Bootstrap-based)
│   │   └── script.js         # Scripts JavaScript
│   └── templates/            # Templates HTML (Jinja2)
│       ├── base.html         # Template base (Bootstrap 5)
│       ├── index.html        # Página inicial
│       ├── login.html        # Seleção de login
│       ├── doador/           # Templates específicos para doador
│       └── organizacao/      # Templates específicos para organização
├── requirements.txt          # Dependências do projeto
└── README.md                 # Documentação do projeto
```

## 🛠️ Instalação e Execução

Siga os passos abaixo para configurar e rodar o projeto localmente.

### 1. Pré-requisitos

Certifique-se de ter o Python 3.x instalado.

### 2. Configuração do Ambiente

Instale as dependências do projeto:

```bash
pip install -r requirements.txt
```

### 3. Execução

Execute o arquivo principal da aplicação:

```bash
python src/app.py
```

A aplicação estará disponível em `http://127.0.0.1:5000`.

## ✨ Funcionalidades Principais

*   **Cadastro e Login** para Doadores e Organizações.
*   **Gerenciamento de Necessidades** pelas Organizações.
*   **Visualização de Necessidades** pelos Doadores.
*   **Registro de Doações** pelos Doadores.
*   **Dashboard** de Organização com estatísticas.
*   **Design Responsivo** com Bootstrap 5.

---

**Desenvolvido como Projeto de Extensão - Raio Solidário**

