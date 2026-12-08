<h1 align="center">API 5º Semestre — RecruitDash</h1>
<p align="center"><strong>Período:</strong> 2024-2</p>

![banner-api-5](../assets/pro4tech-overview.png)


### Empresa Parceira: [Pro4Tech](https://pro4tech.com.br/)

### Problema:
A empresa tinha dificuldade para acompanhar e analisar os dados do processo de recrutamento e seleção. Sem uma plataforma centralizada, informações como número de candidatos, tempo médio de contratação e custos ficavam dispersas, dificultando decisões rápidas e a identificação de padrões que poderiam tornar o processo mais eficiente.

### Solução Entregue pela Equipe:
A equipe Localhost:305 desenvolveu um dashboard interativo que centraliza os dados de recrutamento e seleção. Um processo de ETL em Python carrega os dados das planilhas da empresa no banco; a API em Spring Boot disponibiliza os indicadores; e o front-end em React apresenta métricas como tempo médio de contratação, contratações e retenção, com filtros, importação de planilhas, exportação em PDF e Excel e controle de acesso por cargos e permissões.

[Repositório do Projeto](https://github.com/Localhost-305/LocalHost305) · [Back-end](https://github.com/Localhost-305/localhost-backend) · [Front-end](https://github.com/Localhost-305/localhost-frontend) · [Banco de dados](https://github.com/Localhost-305/localhost-database)

<div> Mockup do projeto </div>
<details>

[Screencast from 2024-09-29 22-07-52.webm](https://github.com/user-attachments/assets/030b4637-d812-46d1-9c0b-a8343941f8b8)

</details>

#### Tecnologias Utilizadas
> - **Java e Spring Boot**: API REST com os indicadores do dashboard.
> - **Spring Security e JWT**: Autenticação e autorização por cargos e permissões.
> - **MySQL e Flyway**: Banco de dados relacional e versionamento das migrations.
> - **React, TypeScript e Vite**: Front-end da aplicação.
> - **Ant Design, Styled Components e Redux**: Componentes visuais, estilização e estado global.
> - **Python**: Processo de ETL das planilhas da empresa.
> - **Docker e GitHub Actions**: Containers e pipeline de CI/CD da equipe.
> - **Git, GitHub e Jira**: Versionamento e gestão do backlog.

#### Contribuições Pessoais

<details>
  <summary>Atuei como Product Owner</summary>
  <br>
Além de entender as demandas do cliente e transformá-las em User Stories no Jira, usei a experiência de desenvolvimento dos semestres anteriores para detalhar as tarefas tecnicamente, com critérios de aceitação claros e a estrutura de retorno das APIs. Isso permitiu que o time de front-end simulasse os dados e avançasse sem depender da conclusão do back-end. Também mantive o README do projeto atualizado a cada sprint.
</details>

<details>
  <summary>Base de desenvolvimento para a equipe</summary>
  <br>
Antes da primeira sprint, criei a organização dos repositórios (com submódulos para back-end, front-end e banco) e uma base técnica para cada um:
<ul>
  <li><b>Back-end</b>: projeto Spring Boot com exemplos das camadas (entity, DTO, repository, service e controller), Spring Security com JWT, BCrypt, CORS e Swagger.</li>
  <li><b>Front-end</b>: projeto React + TypeScript + Vite organizado em módulos, com componentes reutilizáveis (inputs com máscara de CPF, CNPJ, telefone e CEP, tabela, menu, header), hooks de requisição e notificação e store Redux.</li>
  <li><b>Banco de dados</b>: script SQL inicial do modelo.</li>
</ul>
Com essa base, cada integrante pôde seguir o mesmo padrão desde o início.
</details>

<details>
  <summary>Funcionalidades do dashboard</summary>
  <br>
Desenvolvi no front-end o card de tempo médio de contratação, o filtro dos gráficos, o filtro da tabela e a importação de planilhas <code>.xlsx</code>. Na reta final, refatorei a tela do dashboard e integrei os botões de exportação em PDF e Excel aos endpoints da API.
</details>

<details>
  <summary>Gestão de cargos e permissões</summary>
  <br>
Implementei a alteração de cargo dos usuários, com a migration Flyway que cria os cargos e, no front-end, o mapeamento das permissões do sistema (adicionar cargo, editar usuário, importar dados, visualizar dados e visualizar dados financeiros), usadas para exibir apenas o que cada perfil pode acessar.
</details>

##### Diagrama MER
<details>

![image](https://github.com/user-attachments/assets/1c3f0ad0-8954-49be-b26e-a065e78e5f01)

</details>

#### Hard Skills

- **Gestão de backlog e User Stories (Jira)**: Sei fazer com autonomia
- **Java e Spring Boot**: Sei fazer com autonomia
- **React com TypeScript**: Sei fazer com autonomia
- **Arquitetura de projetos (estrutura base front-end e back-end)**: Sei fazer com autonomia
- **Docker**: Sei fazer com ajuda

#### Soft Skills

**Liderança colaborativa**: Como Product Owner, distribuí as tarefas de acordo com as aptidões e o interesse de cada integrante. Com parte do grupo vindo do semestre anterior, atuei na transmissão de conhecimento para os novos membros.

**Comunicação**: Detalhar as User Stories com o contrato das APIs reduziu as dependências entre front-end e back-end e os bloqueios durante as sprints.

**Foco no cliente**: Durante as validações, o cliente pediu mudanças na interface para visualizar melhor o dashboard, além da exportação de relatórios em Excel e PDF. Repriorizei o backlog para incluir essas demandas, criei as tarefas com a equipe e participei da refatoração da tela e da integração das exportações, entregando o que o cliente precisava ainda dentro do semestre.

---

## Navegação entre Projetos

<p align="center"><a href="./API-4-semestre.md">← 4º Semestre</a> · <a href="../README.md">🏠 Início</a> · <a href="./API-6-semestre.md">6º Semestre →</a></p>
