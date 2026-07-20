# Currículo — Natália de Lima Pinheiro Lins Gadelha

Currículo profissional de uma página, em site estático (HTML + CSS puros), sem
frameworks, sem processo de build e sem dependências externas. Pronto para abrir
no navegador, salvar em PDF e publicar gratuitamente na Vercel.

## Estrutura de arquivos

```text
curriculo-natalia/
├── index.html            # Currículo (página principal)
├── styles.css            # Estilos, formato A4 e regras de impressão
├── curriculo-natalia.md  # Versão do currículo em texto (Markdown)
├── README.md             # Este arquivo
├── vercel.json           # Configuração de site estático da Vercel
└── .gitignore            # Arquivos locais ignorados pelo Git
```

## Como abrir o currículo

1. Baixe ou clone a pasta do projeto.
2. Dê um duplo clique em `index.html` para abrir no navegador padrão
   (Google Chrome, Edge ou Firefox).

Não é necessário instalar nada. Todo o currículo está em `index.html` e `styles.css`.

## Como alterar os dados

- **Textos, seções e informações:** edite o arquivo `index.html`. Cada bloco tem
  um comentário indicando a seção (cabeçalho, resumo, formação, projetos,
  competências, idiomas, cursos, informações adicionais).
- **Cores, fontes e espaçamentos:** edite o arquivo `styles.css`. As cores
  principais ficam no início, em `:root` (por exemplo, `--cor-destaque` define o
  azul-marinho do nome e dos títulos).
- **Telefone e e-mail:** aparecem em dois lugares no `index.html` — na barra de
  botões (topo) e no cabeçalho. Atualize os dois. Mantenha o telefone no formato
  internacional no link: `tel:+5561982410103`.

Depois de salvar, basta atualizar (F5) a página no navegador para ver as mudanças.

## Como imprimir ou salvar como PDF

1. Abra `index.html` no navegador.
2. Clique no botão **“Imprimir ou salvar em PDF”** (ou pressione `Ctrl + P` /
   `Cmd + P`).
3. Em **Destino**, escolha **“Salvar como PDF”**.
4. Confirme que o **tamanho do papel** está em **A4** e as **margens** em
   **Padrão**.
5. Em algumas versões do Chrome, desmarque a opção **“Cabeçalhos e rodapés”**
   para não imprimir data e endereço da página.
6. Clique em **Salvar**.

Os botões de ação e a barra de navegação **não aparecem** no PDF nem na
impressão — apenas o currículo.

## Como verificar se o conteúdo cabe em uma página

- No diálogo de impressão (`Ctrl + P`), observe o contador de páginas. Deve
  indicar **1 página**.
- Se, após editar o texto, o conteúdo passar para uma segunda página, reduza um
  pouco os espaçamentos de impressão no `styles.css`, dentro do bloco
  `@media print` (por exemplo, os valores de `margin-bottom` em `.secao` e
  `.item`), ou encurte algum texto. Evite diminuir a fonte abaixo de 9pt para
  manter a legibilidade.

## Publicação na Vercel

O projeto é um site estático: **não** exige Node.js, npm, framework, build,
banco de dados, variáveis de ambiente ou APIs externas. Ao acessar o endereço
publicado, o currículo aparece imediatamente.

### Método 1 — GitHub (recomendado)

1. Crie um repositório no GitHub.
2. Envie todos os arquivos do projeto para o repositório.
3. Acesse a Vercel (https://vercel.com) e faça login com a conta do GitHub.
4. Clique em **“Add New Project”**.
5. **Importe** o repositório do currículo.
6. Em **“Framework Preset”**, selecione **“Other”**.
7. Mantenha o **diretório raiz** como `./`.
8. **Não** configure comando de build.
9. **Não** configure diretório de saída.
10. Clique em **“Deploy”**.

Em poucos segundos a Vercel gera o site.

### Método 2 — Vercel CLI (opcional)

Apenas como documentação. **Não é necessário** quando o deploy é feito pelo
painel integrado ao GitHub (Método 1).

```bash
npm install -g vercel
vercel login
vercel
vercel --prod
```

### Endereço e privacidade

Ao publicar, o projeto recebe inicialmente um endereço parecido com:

```text
nome-do-projeto.vercel.app
```

Esse endereço é público. Por isso, o projeto **não** inclui endereço residencial
completo, CPF, RG, data de nascimento, estado civil, nomes de familiares nem
documentos pessoais — em nenhuma página, metadado, comentário ou configuração.

## Publicar em um novo repositório Git

A partir da pasta do projeto, no terminal:

```bash
git init
git add .
git commit -m "chore: currículo profissional (site estático)"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/curriculo-natalia.git
git push -u origin main
```

Depois, siga o **Método 1 — GitHub** acima para publicar na Vercel.
