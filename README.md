Projeto Login
Aplicação web de cadastro e autenticação de usuários, desenvolvida com frontend em HTML, CSS e JavaScript e backend em Python com Flask. O projeto inclui gerenciamento básico de perfil e recuperação de senha por e-mail.
Aplicação
- Acessar: https://lorenzotitoo.github.io/projeto-login/
- Repositório: https://github.com/lorenzotitoo/projeto-login
Funcionalidades
- Cadastro de usuários e autenticação por e-mail e senha.
- Área autenticada para consulta e atualização do perfil.
- Encerramento da sessão (logout).
- Solicitação de recuperação e redefinição de senha por e-mail.
Tecnologias
- Frontend: HTML, CSS e JavaScript.
- Backend: Python e Flask (API REST).
- Banco de dados: PostgreSQL.
- Autenticação: JWT.
- Publicação: GitHub Pages (frontend) e Render (backend).
Como executar localmente
Pré-requisitos: Python, PostgreSQL e um navegador. Recomenda-se utilizar um ambiente virtual Python.

1. Clone o repositório:
   git clone https://github.com/lorenzotitoo/projeto-login.git
   cd projeto-login

2. Instale as dependências do backend:
   cd backend
   python -m venv .venv
   Ative o ambiente virtual e execute:
   pip install -r requirements.txt

3. Configure as variáveis de ambiente necessárias para a conexão com o PostgreSQL, autenticação, comunicação entre frontend e backend e envio de e-mails. Utilize credenciais próprias para o ambiente local e não compartilhe nem publique arquivos com segredos, como .env.

4. Inicie o backend:
   python app.py

5. Abra o index.html da raiz do projeto com uma extensão de servidor local, como Live Server, para utilizar o frontend.
Estrutura geral
projeto-login/
├── backend/          # API Flask e integração com o banco de dados
├── frontcadastro/    # Página de cadastro
├── frontpainel/      # Painel e gerenciamento de perfil
├── frontesqueci/     # Solicitação de recuperação de senha
├── frontredefinir/   # Redefinição de senha
├── index.html        # Página de login
├── script.js         # Lógica da página de login
├── style.css         # Estilos da página de login
└── config.js         # Configuração de comunicação com a API

Deploy
O frontend está publicado no GitHub Pages e a API backend está hospedada no Render. A aplicação utiliza um banco PostgreSQL e um serviço de e-mail para o fluxo de recuperação de senha. As configurações de produção são mantidas nas variáveis de ambiente da plataforma de hospedagem, sem incluir credenciais no repositório.
