# flask_movie_and_edu_manager

Um sistema integrado de gestão educativa e catálogo de filmes, desenvolvido com **Python** e o framework **Flask**. A aplicação combina funcionalidades de administração de cursos com o consumo de APIs externas de entretenimento.

## Funcionalidades

### Gestão Educacional (CRUD)
- **Administração de Cursos:** Listagem paginada, criação, edição e remoção de cursos (Nome, Descrição e Carga Horária).
- **Diário do Professor:** Interface interativa para registo de alunos e notas, utilizando componentes colapsáveis do Bootstrap.

### Catálogo de Filmes
- **Integração com API:** Galeria dinâmica que exibe filmes populares, categorias infantis, drama e clássicos de 2010.
- **Visualização:** Cards detalhados com poster, sinopse e nota média dos utilizadores.

## Tecnologias
- **Backend:** Flask, Flask-SQLAlchemy (SQLite)
- **Frontend:** Jinja2, Bootstrap 5
- **Integração:** Consumo de JSON via urllib

## Como Instalar

1. Clone o repositório:
   ```bash
   git clone [https://github.com/seu-utilizador/flask_movie_and_edu_manager.git](https://github.com/seu-utilizador/flask_movie_and_edu_manager.git)
2. Crie e ative o seu ambiente virtual:
    ```bash
    python -m venv venv
    # Linux: source venv/bin/activate  
    # Windows: venv\Scripts\activate
3. Instale as dependências:
    ```bash
    pip install flask flask-sqlalchemy
4. Execute a aplicação:
    ```bash
    python app.py
###### Projeto desenvolvido para fins de aprendizagem em desenvolvimento web e integração de APIs.
###### Referência:  [Udemy -Desenvolvimento Web com Flask](https://www.udemy.com/course/desenvolvimento-web-com-flask/?couponCode=CM251223G1)