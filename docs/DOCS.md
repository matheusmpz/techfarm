# Arquivo de Documentação

Nesse arquivo vamos colocar configurações e informações relevantes para o projeto, como descrição de cada funcionalidade e porque decidimos fazer daquela forma. Tudo que for util no quesito tecnico pode entrar nesse arquivo, é de responsabilidade de todos manter esse arquivo organizado e atualizado.

Vamos testar implementar uma ferramenta de IA para documentação do projeto, mas caso não de certo, vamos atualizando a documentação na mão.

## Diagrama de classes

## Infraestrutura do Projeto

O projeto será construido em uma arquitetura MVC basica contando com a seguinte estrutura:
```
/techfarm
│── /app
│   ├── /Controllers
│   │    └── HomeController.php
│   │    └── UserController.php
│   │    └── ...
│   ├── /Models
│   │    └── User.php
│   │    └── Product.php
│   │    └── ...
│   ├── /Views
│   │    ├── /layouts
│   │    │    └── header.php
│   │    │    └── footer.php
│   │    ├── home
│   │    │    └── index.php
│   │    ├── user
│   │    │    └── login.php
│   │    │    └── register.php
│   │    └── ...
│   ├── /Core
│   │    └── Database.php      # conexão PDO
│   │    └── Controller.php    # classe base p/ Controllers
│   │    └── Model.php         # classe base p/ Models
│   │    └── Router.php        # simples roteador
│   └── /Util
│        └── Util.php     # funções utilitárias
│
│── /docs                      # documentação tecnica do projeto
│
│── /public
│   ├── /css
│   │    └── style.css
│   ├── /js
│   │    └── script.js
│   └── index.php              # ponto de entrada (front controller)
│
│── /config
│   └── config.php             # variáveis de ambiente (DB, paths, etc)
│
│── /vendor                    # gerenciado pelo Composer
│
│── composer.json
│── .gitignore
│── README.md
```