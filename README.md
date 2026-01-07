# 🌐 Desafio de Projeto: Recriando a Página da Wikipédia (HTML5)

Este projeto foi desenvolvido como parte do curso de **HTML Web Developer** da **DIO.me**. O objetivo foi recriar a estrutura básica da página principal da Wikipédia utilizando **apenas HTML5**, com foco total em semântica e boas práticas de estruturação.

## 🎯 Objetivo

O foco deste desafio não foi o design visual (CSS), mas sim entender a hierarquia das tags e como montar o "esqueleto" de um site acessível e organizado para os motores de busca.

## 🚀 Tecnologias Utilizadas

- **HTML5 Semântico**

## 🧠 Aprendizados e Estrutura

Durante o desenvolvimento, apliquei os conceitos de containers semânticos para organizar o layout:

- **`<header>`**: Cabeçalho com Logo e busca.
- **`<form>`**: Estruturação correta da área de pesquisa (Input + Button).
- **`<datalist>`**: Implementação de sugestões de autocompletar na busca.
- **`<nav>`**: Menu de navegação lateral.
- **`<main>`**: Conteúdo principal isolado (Artigo em destaque).
- **`<aside>`**: Conteúdo periférico (Links de âncoras).
- **`<figure>` & `<figcaption>`**: Associação semântica entre imagem e legenda.
- **`<footer>`**: Rodapé da página.

## 🚧 Dificuldades e Superações

Como estudante, este projeto foi essencial para destravar alguns conceitos que eu tinha dificuldade:

1.  **Hierarquia de Tags:** Entender que o `<main>` não pode abraçar o site todo, mas apenas o conteúdo principal, e como posicionar o `<aside>` corretamente.
2.  **Formulários:** Compreender que inputs e botões precisam estar dentro de uma tag `<form>` para funcionarem logicamente, e não soltos em uma `div`.
3.  **Tags de Mídia:** Apanhei um pouco no início com a sintaxe do `<figure>`, aprendendo que ele precisa "abraçar" a `img` e o `figcaption` juntos.

## 🔮 Próximos Passos

Este projeto é um _work in progress_. Futuramente pretendo:

- [ ] Adicionar **CSS** para deixar o layout idêntico ao da Wikipédia original.
- [ ] Criar as outras páginas linkadas (atualmente tenho a Home e a página de Game of Thrones).
- [ ] Melhorar a acessibilidade com atributos ARIA.

---

Desenvolvido por Edivaldo Balieiro no bootcamp da **DIO**.
