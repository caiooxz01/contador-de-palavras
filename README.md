# Contador de palavras

## 📌 Sobre
Projeto em Node.js, feito para rodar no terminal, que lê um arquivo de texto e encontra as palavras repetidas em cada parágrafo. O resultado é salvo em um arquivo de destino. A interface de linha de comando foi feita com a biblioteca `commander`.

## 🚀 Como usar
1. Instale as dependências:

```bash
npm install
```

2. Execute o `cli.js` informando o arquivo de texto e onde salvar o resultado:

```bash
node cli.js --texto ./arquivo.txt --destino ./resultado.txt
```

Para ver as opções disponíveis, o `commander` gera a ajuda automaticamente:

```bash
node cli.js --help
```

## ⚙️ Opções
| Opção | Obrigatória | O que faz |
|---|---|---|
| `--texto` | Sim | Caminho do arquivo de texto que será lido |
| `--destino` | Sim | Caminho do arquivo onde o resultado será salvo |

## 🛠 Tecnologias
<div>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black">
</div>

- [commander](https://www.npmjs.com/package/commander) para criar os comandos e opções do terminal
