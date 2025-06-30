O front-end do **Petúnia Boards** foi desenvolvido utilizando **React Native**, com o objetivo de criar um aplicativo multiplataforma, funcional tanto em **Android quanto em iOS**, oferecendo uma experiência fluida e moderna aos usuários. A escolha dessa tecnologia se baseia na sua capacidade de reutilização de código, velocidade de desenvolvimento e ampla comunidade de suporte.

---

### Estrutura de Pastas

A organização do código foi pensada para manter o projeto limpo, escalável e de fácil manutenção. As principais pastas incluem:

- `components/`: Contém **componentes reutilizáveis** como botões, cabeçalhos, cartões de produto e campos de formulário.
- `context/`: Gerencia **estados globais da aplicação**, como autenticação de usuários e dados persistentes no app. Utiliza React Context API para fornecer dados compartilhados entre componentes sem a necessidade de prop drilling.
- `pages/`: Armazena as **principais telas** do aplicativo, como Login, Cadastro, Página Inicial, Produtos, Carrinho e Pedidos.
- `routes/`: Configura a **navegação entre telas**, utilizando o React Navigation para garantir uma experiência fluida e intuitiva.
- `services/`: Responsável pela **comunicação com a API**, incluindo autenticação, busca de produtos e gerenciamento de pedidos.

> ![image](https://github.com/user-attachments/assets/c176e7f5-74eb-435b-9a2d-4b41e3a3caca)


---

### Bibliotecas Usadas

Durante o desenvolvimento, foram utilizadas bibliotecas modernas e amplamente adotadas pela comunidade, que oferecem funcionalidades robustas e flexíveis:

- **React Navigation**: Gerencia a navegação entre telas com suporte a stack navigation, bottom tabs e drawer.
- **Axios**: Realiza chamadas HTTP para a API de maneira simples e eficiente.
- **AsyncStorage**: Permite o **armazenamento local** de dados persistentes, como tokens de autenticação.
- **React Native Vector Icons**: Biblioteca de ícones que oferece uma grande variedade de estilos visuais.
- **React Native Paper** (opcional): Fornece **componentes prontos com design Material Design**, agilizando o desenvolvimento de interfaces modernas.