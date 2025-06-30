O back-end do aplicativo Petúnia Boards foi desenvolvido com foco em escalabilidade, segurança, e boa integração com o front-end mobile. Ele segue os princípios da arquitetura RESTful, oferecendo endpoints bem definidos, seguros e eficientes para todas as operações da aplicação, como autenticação, gerenciamento de usuários, produtos, pedidos e carrinho de compras.

***
### Microservices
O sistema foi construído com Spring Boot, um dos frameworks Java mais populares e robustos para aplicações web. Ele permite desenvolvimento rápido com mínima configuração inicial, além de oferecer suporte a padrões modernos de desenvolvimento como: Inversão de Controle (IoC), Injeção de Dependência, Arquitetura em camadas (Controller, Service, Repository)

> ![image](https://github.com/user-attachments/assets/7f364f57-2458-4d7f-b7c7-7c93d49d312a)


***
### Segurança do Aplicativo
A segurança da aplicação foi implementada com diversas camadas e boas práticas:

* Autenticação via JWT (JSON Web Token): Após o login, o usuário recebe um token JWT, que deve ser enviado em todas as requisições autenticadas. Isso garante sessões seguras e sem a necessidade de armazenar estado no servidor.

* Bean Validation: Utilizada para validar dados recebidos em endpoints, como cadastro e login. Isso evita falhas causadas por entradas inválidas.

* Filtros e interceptadores: Inspecionam cada requisição recebida, verificando se o token JWT é válido antes de permitir acesso a rotas protegidas.

* Controle de acesso por perfil: Determina quais ações estão disponíveis para diferentes tipos de usuários, como administradores ou clientes, promovendo uma aplicação mais segura e controlada.

***
### Tecnologias e Ferramentas

* Spring Boot – Framework principal para construção da API REST.

* Spring Data JPA – Facilita o acesso e a persistência de dados com menos código.

* PostgreSQL – Banco de dados relacional robusto.

* Flyway – Versionamento e migração automatizada do banco.

* JWT – Autenticação segura baseada em token.

* Lombok – Reduz boilerplate com anotações para geração automática de getters, setters, construtores etc.

* Maven – Gerenciamento de dependências e build da aplicação.

***
