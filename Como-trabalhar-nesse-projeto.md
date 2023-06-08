# Como trabalhar neste projeto

Seja bem-vindo ao projeto de tradução do [FullStack Open Course](https://fullstackopen.com/en) para o português do Brasil.

> “Leve é a tarefa quando muitos dividem o trabalho.” Homero

## Pré requisitos

Para participar do projeto, você precisa ter conhecimento básico de Git e Github, além de ter instalado em sua máquina:

- Node 14
- Python 2

## Configurando o Ambiente de Desenvolvimento

### Prepare o servidor

O projeto usa o Gatsby, que é um gerador de sites estáticos. Para rodar o projeto, você precisa ter o Node instalado em sua máquina.

Caso esteja usando o Windows, é recomendável que use um Ubuntu no WSL (Windows Subsystem for Linux) ou uma máquina virtual com o Ubuntu.

Em breve iremos disponibilizar o ambiente no Docker.

Após ter seu servidor pronto, instale o Node 14 e o Python 2.

## Faça um Fork do Projeto

Para iniciar o processo, faça um fork, no Guithub, do seguinte repositório: <https://github.com/mayconblopes/fullstack-hy2020.github.io>

Após isso, você terá uma cópia do repositório do projeto, podendo fazer quantas alterações desejar sem que isso afete diretamente o projeto original.

Para mais informações sobre como fazer um fork, acesse: <https://docs.github.com/pt/github/getting-started-with-github/fork-a-repo>.

## Clone do projeto

A partir daqui você pode optar por traduzir através do próprio Github, ou baixar o projeto localmente para sua máquina usando o comando `git clone`.

```bash
git clone https://github.com/mayconblopes/fullstack-hy2020.github.io.git
```

### Entendendo a estrutura do projeto

Ao clonar o projeto, você terá a seguinte estrutura de pastas:

![Image](/images/estrutura-de-pastas.png)

Os conteúdos a serem traduzidos estão na pasta _content_, que está dentro da pasta _src_

![Image](/images/pasta-src.png)

___Nota importante:___ todos os títulos das partes estão contidos no arquivo _partnavigation.js_.

![Image](/images/partnavigation-file.png)

## Mude para a branch ptbr-translation

O processo de tradução deve ser feito através da branch _ptbr-translation_, tanto para as modificações quanto para os pull requests.

Mude para a branch ptbr-translation, usando o comando `git checkout ptbr-translation`.

```bash
git checkout ptbr-translation
```

## Instalação das dependências

Na pasta do projeto, no terminal, instale o Gatsby CLI, usando o comando `npm install -g gatsby-cli`.

```bash
npm install -g gatsby-cli
```

Após isso,instale as dependências do projeto, execute o comando `npm install` na pasta raiz do projeto.

```bash
npm install
```

## Iniciando o projeto

Após instalar as dependências, você pode iniciar o projeto. Para isso,
execute o comando `npm start` para iniciar o projeto.

```bash
npm start
```

Você verá uma mensagem como esta:

```bash
You can now view fullstack-hy2020.github.io in the browser.

  http://localhost:8000/

```

## Traduzindo o projeto

Agora você pode traduzir o projeto. Para isso, abra o projeto em seu editor de código favorito e faça as alterações necessárias.

### Crie o arquivo de tradução

Na pasta `src/content`, temos cada um dos capítulos. Em cada capítulo, temos uma pasta pra cada idioma.

```bash
root
├── src
│   ├── content
│   │   ├── 6
│   │   │   ├── en
│   │   │   │   ├── part6c.md
```

Copie o arquivo em inglês, da pasta /src/content/[chapter_number]/en para a pasta /src/content/[chapter_number]/ptbr

```bash
root
├── src
│   ├── content
│   │   ├── 6
│   │   │   ├── en
│   │   │   │   ├── part6c.md
│   │   │   ├── ptbr
│   │   │   │   ├── part6c.md
```

### Alterando o Frontmatter

No frontmatter (topo do arquivo) markdown, altere o idioma do arquivo, de `en`para `ptbr`

antes:

```markdown
---
mainImage: ../../../images/part-6.svg
part: 6
letter: c
lang: en
---
```

Depois

```markdown
---
mainImage: ../../../images/part-6.svg
part: 6
letter: c
lang: ptbr
---
```

### Se necessário, altere o arquivo de navegação

A esta altura, seu arquivo já deve estar disponível para ser acessado pelo navegador. Para acessá-lo, basta acessar o endereço:

```url
http://localhost:8000/ptbr/part[chapter_number]/ptbr/[slug_em_ptbr]
```

Por exemplo, para acessar o arquivo `part6c.md`, você deve acessar o endereço:

```url
http://localhost:8000/ptbr/part6/comunicacao_com_o_servidor_em_uma_aplicacao_redux
```

Caso o navegador não encontre o arquivo (erro 404), você deve verificar o arquivo `src/utils/partnavigation.js`.

Neste arquivo, é informado qual o último capítulo traduzido para cada idioma. Se você estiver alterando o capítulo 6 e o último capítulo traduzido para o português for o 5, você deve alterar o arquivo para que o sistema saiba que o capítulo 6 já foi traduzido.

Antes:

```json
{
  "en": 13,
  "es": 10,
  "fi": 13,
  "fr": 3,
  "ptbr": 5,
  "zh": 13
}
```

Depois:

```json
{
  "en": 13,
  "es": 10,
  "fi": 13,
  "fr": 3,
  "ptbr": 6,
  "zh": 13
}
```

### Traduzindo o conteúdo

Agora você pode traduzir o conteúdo do arquivo. Para isso, basta alterar o conteúdo do arquivo markdown.

Os blocos de código devem ser deixados como estão.

Durante a tradução, observe as seguintes regras:

- [Termos que devem ser mantidos em inglês](Termos-que-devem-ser-mantidos-em-inglês.md).
- [Glossário](Glossario.md).

Uma ferramenta útil na tradução é o uso de uma ferramenta de diff. Com ela, você pode comparar o arquivo em inglês com o arquivo em português, e verificar quais foram as alterações feitas.

Por exemplo, se estiver usando o VS Code:

1- Selecione o arquivo em português e marque-o como 'Select for compare'

![Image](/images/diff01.png)

2- Selecione o arquivo em inglês e marque-o como 'Compare with selected'

![Image](/images/diff02.png)

3- Veja, no editor, o arquivo em PTBR no lado esquerdo e o arquivo em EN no lado direito. As alterações feitas no arquivo em PTBR estarão marcadas em vermelho. No lado direito, as alterações estarão marcadas em verde.

![Image](/images/diff03.png)

### Fazendo o commit das alterações

Após terminar a tradução, você deve fazer o commit das alterações. Para isso, execute os seguintes comandos:

```bash
git add .

git commit -m "docs: ptbr text translation for part[chapter_number][chapter_part]"
```

Exemplo de mensagem:

```bash
docs: ptbr text translation for part6c
```

Quando tiver feito o commit, você pode fazer o push para o repositório remoto.

```bash
git push
```

### Criando o pull request

Após fazer o push, você pode criar o pull request. Para isso, acesse o repositório no github e clique no botão `Compare & pull request`.

![Image](/images/pr01.png)

Na tela seguinte, você pode verificar se o pull request está correto. Se estiver, clique no botão `Create pull request`.

![Image](/images/pr02.png)

Ptesre bastante atenção no base repository e no base branch. Eles devem estar apontando para o repositório e branch corretos. No caso, o repositório é o `fullstack-hy2020.github.io` e a branch é a `ptbr-translation`.

![Image](/images/pr03.png)

Após criar o pull request, você pode verificar se o pull request foi criado corretamente.

A aprovação do pull request é feita por um dos membros do time. Após a aprovação, o pull request é mergeado e o conteúdo é publicado no site.

Para mais detalhes sobre como fazer um pull request, veja os links abaixo:

- Português: <https://www.webdevdrops.com/como-criar-um-pull-request-no-github-passo-a-passo/>
- Inglês: <https://www.dataschool.io/how-to-contribute-on-github/>

## Resumo

Resumindo:

- Configure o Ambiente de Desenvolvimento
  - Prepare o servidor
  - Instale as dependências
- Faça o fork do projeto
- Clone do Projeto
- Entenda a estrutura do projeto
  - Analise a estrutura de pastas e arquivos do projeto.
  - Os conteúdos a serem traduzidos estão na pasta `src/content`.
- Mude para a branch `ptbr-translation`:
- Instale as dependências do projeto:
  - `npm install -g gatsby-cli`.
  - `npm install`
- Execute o Projeto:
  - `npm start`
- Traduza sua parte:
  - Crie o arquivo de tradução:
    - Copie o arquivo em inglês para a pasta correspondente em português.
  - Altere o idioma no frontmatter do arquivo de markdown.
  - Se necessário, altere o arquivo de navegação (`src/utils/partnavigation.js`)
  - Traduzindo o conteúdo:
    - Mantenha os blocos de código.
    - Consulte o glossário e os termos que devem ser mantidos em inglês.
    - Use uma ferramenta de diff, como o VS Code.
  - Faça o commit das alterações
    - `git add .`.
    - `git commit -m "docs: ptbr text translation for part[chapter_number][chapter_part]"`.
  - Sincronize com seu respotório remoto:
    - `git push`
  - Crie o pull request:

_Se houver quaisquer problemas ou dúvidas que não foram sanadas acima, fique a vontade para pedir ajuda a algum membro. Todos estão aqui em espírito de cooperação e prontos para te ajudar._

> FullStack Open Project :rocket:
