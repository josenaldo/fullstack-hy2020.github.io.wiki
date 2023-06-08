## Seja bem-vindo ao projeto open source FullStack Open!

> “Leve é a tarefa quando muitos dividem o trabalho.” Homero

Pré requisitos:
- Node 14
- Python 2

Passo 0 - Prepare o servidor local
- Ubuntu no WSL
- Docker
- Virtual Machine (com Virtual Box)
- Instale as depenências

Passo 1 - Clone do projeto
Passo 2 - Mude para a branch ptbr-translation
Passo 3 - execute o projeto
npm start

Se estiver usando o docker, ele já estará rodando
Passo 3 - Crie o arquivo de tradução

Na pasta scr/content, temos cada um dos capítulos. Em cada capítulo, temos uma pasta pra cata idioma.
Copie o arquivo em inglês, da pasta /src/content/[chapter]/en para a pasta /src/content/[chapter]/ptbr

Passo 4 - Traduza o arquivo

- No frontmatter (topo do arquivo) markdown, altere o idioma do arquivo, de `en`para `ptbr`

antes:

```markdown
---
mainImage: ../../../images/part-6.svg
part: 6
letter: c
lang: ptbr
---
```


Passo 5 - Se necessário, 




Para iniciar o processo, faça um fork do seguinte repositório: https://github.com/mayconblopes/fullstack-hy2020.github.io

Após isso você terá uma cópia do repositório do projeto, podendo fazer quantas alterações desejar sem que isso afete diretamente o projeto original. É importante comentar que o processo de tradução deve ser feito através da branch _ptbr-translation_, tanto para as modificações quanto para os pull requests.

A partir daqui você pode optar por traduzir através do próprio Github, ou baixar o projeto localmente para sua máquina usando o comando `git clone`.

Caso tenha tido dúvidas em alguma das etapas acima dê uma olhada nestes links: 

Português:
https://www.webdevdrops.com/como-criar-um-pull-request-no-github-passo-a-passo/

Inglês:
https://www.dataschool.io/how-to-contribute-on-github/ 


### Entendendo a estrutura do projeto

#### Quando você fizer o fork do projeto, vai se deparar com a seguinte estrutura:
![Image](https://user-images.githubusercontent.com/68721483/227733819-29d83290-eb7c-45f8-b91e-1d20d91a12ff.png)

#### Os conteúdos a serem traduzidos estão na pasta _content_, que está dentro da pasta _src_.
![Image](https://user-images.githubusercontent.com/68721483/227734006-c9ce058d-c5a0-4405-96e9-852458ea7c7e.png)

***Nota importante:*** todos os títulos das partes estão contidos no arquivo _partnavigation.js_.
![Image](https://user-images.githubusercontent.com/68721483/227734033-3cbc3129-5f05-472d-89be-8c222fdbb365.png)

_Se houver quaisquer problemas ou dúvidas que não foram sanadas acima, fique a vontade para pedir ajuda a algum membro. Todos estão aqui em espírito de cooperação e prontos para te ajudar._

> FullStack Open Project :rocket: