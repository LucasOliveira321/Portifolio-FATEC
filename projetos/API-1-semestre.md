<h1 align="center">API 1º Semestre — Sistema de Avaliação 360°</h1>
<p align="center"><strong>Período:</strong> 2022-2</p>

### Empresa Parceira: FATEC (Projeto Interno)

### Problema:
A empresa fictícia PBLTeX, representada pelos professores da FATEC (P2 como cliente e Scrum Master), precisava de uma forma de realizar uma dinâmica de Avaliação Democratizada baseada na técnica de avaliação 360°, em que os integrantes de cada time avaliam os colegas e a si mesmos, de forma anônima, ao final de cada sprint. Era necessário controlar usuários, turmas, times e sprints, e apresentar os resultados em dashboards.

### Solução Entregue pela Equipe:
A equipe Falcon desenvolveu uma aplicação desktop em Python em que cada integrante realiza a autoavaliação e avalia os colegas a cada sprint. O sistema possui controle de acesso por cargo (administrador, instrutor, líder, integrante e fake client), cadastros de turmas, times, sprints e usuários, e dashboards com os resultados consolidados. A primeira versão foi construída com PySimpleGUI e, ao longo do semestre, a interface foi migrada para HTML, CSS e JavaScript integrados ao Python por meio da biblioteca Eel, com os dados persistidos em arquivos JSON.

[Repositório do Projeto](https://github.com/lucasjonathangomes/Falcon)

#### Tecnologias Utilizadas
> - **Python**: Linguagem do back-end, responsável pelas regras de negócio, pelo cadastro e pela leitura e gravação dos dados.
> - **PySimpleGUI**: Biblioteca usada na primeira versão da interface gráfica (login, cadastro e avaliação).
> - **Eel**: Biblioteca que expõe funções Python para o JavaScript, permitindo usar HTML, CSS e JavaScript como interface de uma aplicação desktop.
> - **HTML, CSS e JavaScript**: Interface da segunda versão, com telas de cadastro, avaliação e gráficos.
> - **Chart.js**: Biblioteca de gráficos usada nos dashboards por sprint.
> - **JSON**: Armazenamento dos usuários, turmas, times e avaliações.
> - **Git e GitHub**: Versionamento do código e colaboração da equipe.

#### Contribuições Pessoais

<details>
  <summary>Primeira versão das telas em PySimpleGUI</summary>
  <br>
Desenvolvi a primeira versão da tela de login, da tela de cadastro de usuários e da tela de avaliação usando PySimpleGUI, incluindo a lógica de cadastro com gravação em JSON. Depois, adaptei a tela de avaliação ao novo layout definido pela equipe, com os botões de confirmar e cancelar e os campos de seleção do integrante avaliado.
</details>

<details>
  <summary>Integração entre JavaScript e Python com Eel</summary>
  <br>
Na migração para a interface web, fiz a ligação entre os botões das telas HTML e as funções Python expostas pelo Eel. Na tela de cadastro, cada formulário (turma, time, sprint e usuário) chama a função <code>Cadastrar</code> do back-end e informa ao usuário se o cadastro foi feito ou se o registro já existia:

```javascript
function cad(){
    let a = document.getElementById("cadastrar-turma").value;
    eel.Cadastrar('turma', {'Turma': a});
    document.getElementById("cadastrar-turma").value = "";
    ...
}
```

Também implementei a navegação entre as telas (botões de voltar, abertura de um formulário por vez na janela de cadastro) e a captura do valor dos campos <code>radio</code> na tela de avaliação.
</details>

<details>
  <summary>Controle de acesso por cargo</summary>
  <br>
Implementei a validação do nível de acesso no front-end: ao clicar em um botão de cadastro, o JavaScript busca no Python as informações do usuário logado e só libera a funcionalidade para os cargos permitidos. No formulário de cadastro de usuário, os campos exibidos mudam de acordo com o cargo selecionado (por exemplo, um "Fake Client" não é vinculado a um time):

```javascript
function ValidaAcesso(id){
    eel.Retorna_info('user')(function(userInfo){
        let usuarioAcesso = userInfo['Cargo'];
        if(id == 'cdTurma' || id == 'cdUsuario' || id == 'cdSprint' && usuarioAcesso == 'Instrutor'){
            EsconderElementos(id);
        }else{
            window.alert('Você não tem acesso!')
        }
    });
}
```
</details>

<details>
  <summary>Backlog, User Stories e dashboards</summary>
  <br>
Elaborei a planilha de Backlog do Produto com as User Stories da equipe e mantive o README do projeto atualizado ao longo das sprints. No fim do semestre, criei a tela de gráficos com Chart.js, que apresenta os resultados das avaliações por sprint.
</details>

#### Hard Skills

- **Python**: Sei fazer com ajuda
- **HTML, CSS e JavaScript**: Sei fazer com autonomia
- **Manipulação de dados com JSON**: Sei fazer com autonomia
- **Git/GitHub**: Sei fazer com ajuda

#### Soft Skills

**Colaboração**: Como eu já tinha estudado JavaScript antes do curso, apoiei os colegas na migração da interface para HTML e JavaScript, principalmente na comunicação entre o front-end e as funções em Python.

**Organização**: Mesmo sem ser o Scrum Master, ajudei a equipe a distribuir as demandas de forma mais direcionada, atribuindo cada tarefa a um desenvolvedor específico. Com responsabilidades claras, evitamos retrabalho e a equipe ganhou produtividade ao longo das sprints.

---

## Navegação entre Projetos

<p align="center"><a href="../README.md">🏠 Início</a> · <a href="./API-2-semestre.md">2º Semestre →</a></p>
