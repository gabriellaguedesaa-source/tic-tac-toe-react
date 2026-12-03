# 🎮 Jogo da Velha — Tic-Tac-Toe

Aplicação interativa de Jogo da Velha desenvolvida com React e JavaScript como atividade avaliativa da disciplina de Frontend Frameworks.

O projeto permite que dois jogadores disputem uma partida, alternando entre os símbolos X e O, com identificação automática de vitória e empate.

## 🚀 Tecnologias utilizadas

- React
- JavaScript
- JSX
- CSS
- Vite

## ✨ Funcionalidades

- Tabuleiro com nove casas organizadas em três linhas e três colunas (3x3).
- Dois jogadores: X e O.
- Alternância automática entre os jogadores.
- Indicação do próximo jogador.
- Identificação automática do vencedor.
- Identificação de empate.
- Bloqueio de jogadas em casas já preenchidas.
- Bloqueio de novas jogadas após o término da partida.
- Botão para iniciar um novo jogo.

## 📁 Estrutura do projeto

```text
tic-tac-toe-react/
│
├── src/
│   ├── assets/
│   │
│   ├── components/
│   │   ├── Board/
│   │   │   ├── Board.jsx
│   │   │   └── Board.css
│   │   │
│   │   └── Square/
│   │       ├── Square.jsx
│   │       └── Square.css
│   │
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
│
├── .gitignore
├── index.html
├── package.json
├── package-lock.json
└── README.md
```

## ⚙️ Pré-requisitos

Para executar o projeto, é necessário ter instalado:

- [Node.js](https://nodejs.org/)
- npm (gerenciador de pacotes do Node.js).

## 💻 Como executar o projeto

1. Clone o repositório:

```bash
git clone https://github.com/gabriellaguedesaa-source/tic-tac-toe-react.git
```

2. Acesse a pasta do projeto:

```bash
cd tic-tac-toe-react
```

3. Instale as dependências:

```bash
npm install
```

4. Inicie o servidor de desenvolvimento:

```bash
npm run dev
```

5. Abra no navegador o endereço local apresentado no terminal, geralmente:

```text
http://localhost:5173/
```

## 🧩 Organização dos componentes

**Board:** responsável pelo gerenciamento do estado do tabuleiro, alternância dos jogadores, regras da partida e identificação de vitória ou empate.

**Square:** representa cada casa do tabuleiro e recebe por meio de props o valor a ser exibido e a função responsável pelo clique.

## 👩‍💻 Desenvolvedora

**Gabriella Guedes de Almeida Alves**

Disciplina: Frontend Frameworks

Projeto acadêmico desenvolvido como atividade avaliativa individual.
