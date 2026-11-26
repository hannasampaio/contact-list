# 📇 Lista de Contatos

Aplicação web para **gerir uma lista de contactos**: adicionar, editar, remover, pesquisar e filtrar contactos por categoria (Família, Amigos, Trabalho). O estado global da aplicação é gerido com **Redux Toolkit**.

🔗 **Demo:** [contact-list-woad.vercel.app](https://contact-list-woad.vercel.app)

![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Redux](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=flat&logo=redux&logoColor=white)
![Styled Components](https://img.shields.io/badge/Styled_Components-DB7093?style=flat&logo=styledcomponents&logoColor=white)

![Lista de contactos](screenshots/lista.jpg)

---

## 📸 Ecrãs

| Filtro por categoria | Novo contacto |
|---|---|
| ![Filtro por categoria](screenshots/filtro.jpg) | ![Formulário de novo contacto](screenshots/novo-contato.jpg) |

## ✨ Funcionalidades

- Listagem de contactos com nome, e-mail, telefone e categoria
- **Adicionar** contactos numa página própria (`/novo`)
- **Editar** e **remover** contactos diretamente no cartão
- **Pesquisa** por nome
- **Filtros** por categoria, com o número de contactos de cada uma
- Mensagem dinâmica com o total de resultados encontrados

## 🛠️ Tecnologias

| Área | Tecnologia |
|---|---|
| Base | React 18 + TypeScript |
| Estado global | Redux Toolkit (slices `contatos` e `filtro`) |
| Rotas | React Router (`createBrowserRouter`) |
| Estilos | Styled Components, com variáveis de cor |
| Ícones | React Icons |
| Deploy | Vercel |

## 📁 Estrutura

```
src/
├── Components/   # ContactCard, FiltroCard, AdicionarContato
├── Containers/   # ContactList, ContactSidebar, Formulario
├── models/       # Classe Contato
├── pages/        # Home e Cadastro
├── store/        # Store Redux e reducers (contatos, filtro)
├── styles/       # Estilos globais e variáveis
└── utils/enums/  # Enum de categorias
```

## ▶️ Como executar

```bash
git clone https://github.com/hannasampaio/contact-list.git
cd contact-list
npm install
npm start
```

## 📚 Contexto

Projeto desenvolvido no âmbito da formação **Full Stack Java da EBAC**.

---

Desenvolvido por **Hanna Sampaio** · [LinkedIn](https://www.linkedin.com/in/hannasampaio7/) · [GitHub](https://github.com/hannasampaio)
