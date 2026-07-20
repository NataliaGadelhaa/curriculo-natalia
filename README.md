# Natália Lins — Portfólio + Currículo

Projeto de site estático (HTML, CSS e um pouco de JavaScript, sem frameworks e
sem processo de build) com duas páginas:

- **Portfólio** (`index.html`) — página principal, com visual minimalista e
  profissional, pensada para recrutadores e com destaque para a experiência internacional
  no Jugendkurs 2024 do Goethe-Institut. É o que aparece ao abrir o endereço
  publicado.
- **Currículo** (`curriculo.html`) — versão limpa, de uma página, compatível com
  sistemas ATS de recrutamento e pronta para salvar em PDF pela impressão.

As duas páginas se conectam: o portfólio tem botões “Ver currículo” e o currículo
tem “Ver portfólio online”.

## Estrutura de arquivos

```text
curriculo-natalia/
├── index.html            # Portfólio (página principal)
├── styles.css            # Estilos do portfólio
├── curriculo.html        # Currículo (uma página, ATS, imprimível)
├── curriculo.css         # Estilos do currículo (formato A4 e impressão)
├── curriculo-natalia.md  # Versão do currículo em texto (Markdown)
├── README.md             # Este arquivo
├── vercel.json           # Configuração de site estático da Vercel
└── .gitignore            # Arquivos locais ignorados pelo Git
```

## Como abrir

Dê um duplo clique em `index.html` para ver o portfólio no navegador. Não é
necessário instalar nada.

> Observação: o portfólio usa fontes do Google Fonts, que precisam de internet
> para aparecerem no visual completo. Sem internet, o site continua funcionando
> com fontes de sistema (Georgia e similares) — nada quebra.

## Como alterar os dados

- **Textos do portfólio:** edite `index.html`. Cada bloco tem um comentário
  (HERO, PROGRAMAÇÃO, O QUE FAÇO, APRENDENDO AGORA, FORMAÇÃO, CONTATO).
- **Cores e fontes do portfólio:** edite o início do `styles.css`, no bloco
  `:root` (por exemplo, `--vinho` é a cor de destaque; `--papel` é o fundo).
- **Textos do currículo:** edite `curriculo.html` (blocos comentados por seção).
- **Telefone e e-mail:** aparecem no `index.html` (seção CONTATO e rodapé) e no
  `curriculo.html` (barra de botões e cabeçalho). Atualize em todos. No link do
  telefone, mantenha o formato internacional: `tel:+5561982410103`.

### Seção “Em desenvolvimento”

Essa seção do portfólio lista habilidades **em desenvolvimento** (Excel, Word,
rotinas administrativas, liderança/oratória). Ela foi escrita de forma honesta,
sem afirmar domínio avançado. Ajuste os itens e os rótulos (“Praticando”,
“Aprofundando”, “Fortalecendo”) conforme a realidade da Natália — é só editar o
texto dentro do `index.html`, na seção “Em desenvolvimento”.

## Como imprimir o currículo ou salvar como PDF

1. Abra `curriculo.html` no navegador.
2. Clique em **“Imprimir ou salvar em PDF”** (ou pressione `Ctrl + P` / `Cmd + P`).
3. Em **Destino**, escolha **“Salvar como PDF”**.
4. Confirme **tamanho A4** e **margens padrão**.
5. No Chrome, desmarque **“Cabeçalhos e rodapés”** para não imprimir data e URL.
6. Clique em **Salvar**.

Os botões de ação não aparecem no PDF — apenas o currículo.

## Como verificar se o currículo cabe em uma página

No diálogo de impressão (`Ctrl + P`), o contador deve indicar **1 página**. Se,
após editar, passar para duas páginas, reduza um pouco os espaçamentos de
impressão no `curriculo.css`, dentro do bloco `@media print` (valores de
`margin-bottom` em `.secao` e `.item`), ou encurte algum texto. Evite fonte
abaixo de 9pt.

## Publicação na Vercel

O projeto é um site estático: **não** exige Node.js, npm, framework, build,
banco de dados, variáveis de ambiente ou APIs externas (as fontes do Google são
carregadas direto pelo navegador). Ao acessar o endereço publicado, o portfólio
aparece imediatamente.

### Método 1 — GitHub (recomendado)

1. Crie um repositório no GitHub.
2. Envie todos os arquivos do projeto.
3. Acesse a Vercel (https://vercel.com) e faça login com o GitHub.
4. Clique em **“Add New Project”**.
5. **Importe** o repositório.
6. Em **“Framework Preset”**, selecione **“Other”**.
7. Mantenha o **diretório raiz** como `./`.
8. **Não** configure comando de build.
9. **Não** configure diretório de saída.
10. Clique em **“Deploy”**.

### Método 2 — Vercel CLI (opcional)

Apenas como documentação. **Não é necessário** quando o deploy é feito pelo
painel integrado ao GitHub.

```bash
npm install -g vercel
vercel login
vercel
vercel --prod
```

### Endereço e privacidade

Ao publicar, o projeto recebe um endereço parecido com:

```text
nome-do-projeto.vercel.app
```

Esse endereço é público. Por isso o projeto **não** inclui endereço residencial
completo, CPF, RG, data de nascimento, estado civil, nomes de familiares nem
documentos pessoais — em nenhuma página, metadado, comentário ou configuração.

## Publicar em um repositório Git

Dentro da pasta do projeto:

```bash
git init
git add .
git commit -m "feat: portfólio e currículo (site estático)"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/curriculo-natalia.git
git push -u origin main
```

Depois, siga o **Método 1 — GitHub** para publicar na Vercel.
