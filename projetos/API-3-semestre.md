<h1 align="center">API 3º Semestre — Controle de Jornada — Horas Extras e Sobreavisos (Web)</h1>
<p align="center"><strong>Período:</strong> 2023-2</p>

### Empresa Parceira: [2RP](https://2rpnet.com.br/)

### Problema:
O problema era o mesmo do semestre anterior, com uma nova necessidade: o sistema precisava ser acessado pela web, com autenticação segura e controle de acesso por perfil (colaborador, gestor e administrador), além de gerar os dados para o pagamento das horas.

### Solução Entregue pela Equipe:
A equipe reconstruiu o sistema como uma aplicação web, com uma API REST em Java Spring Boot e um front-end em HTML, CSS e JavaScript. O colaborador aponta suas horas extras e sobreavisos; o gestor aprova ou reprova os lançamentos dos centros de resultado (CR) sob sua responsabilidade; e o administrador cadastra usuários, clientes e CRs e os vincula entre si. O sistema também exporta os apontamentos para Excel, já com as verbas de pagamento calculadas.

[Repositório do Projeto](https://github.com/dragonfatec/Projeto-web)

<div> Mockup do projeto </div>
<details>

 ![2023-10-03-22-48-40](https://github.com/dragonfatec/Projeto-web/assets/94874696/78bfbdb7-6a59-4ebf-8093-bcbd70001a35)

</details>

#### Tecnologias Utilizadas
> - **Java e Spring Boot**: API REST com arquitetura em camadas (controller, service, repository).
> - **Spring Data JPA / Hibernate**: Mapeamento objeto-relacional e consultas ao banco.
> - **MySQL**: Banco de dados relacional da aplicação.
> - **Spring Security, JWT e BCrypt**: Autenticação stateless por token e criptografia de senhas.
> - **Swagger (springdoc-openapi)**: Documentação dos endpoints.
> - **Aspose Cells**: Geração das planilhas Excel.
> - **HTML, CSS e JavaScript**: Front-end que consome a API com a Fetch API.
> - **Docker Compose**: Containers do front-end (Nginx) e do MySQL.
> - **Git, GitHub e Jira**: Versionamento e gestão das tarefas.

#### Contribuições Pessoais

<details>
  <summary>Estrutura inicial do projeto Spring Boot</summary>
  <br>
Criei o projeto Spring Boot, a estrutura de pastas e a configuração do <code>application.properties</code>, além das primeiras entidades (Usuário, Cliente, Centro de Resultado e apontamento de horas), DTOs com <code>record</code> e os controllers e services de usuário, cliente e CR. Essa base serviu de modelo para o restante da equipe.
</details>

<details>
  <summary>Segurança com Spring Security, JWT e BCrypt</summary>
  <br>
Implementei a camada de segurança da API. O login gera um token JWT, as senhas são armazenadas com BCrypt e a sessão é <i>stateless</i>. Criei o filtro que lê o token do header <code>Authorization</code> em cada requisição e autentica o usuário no contexto do Spring:

```java
@Override
protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
                                FilterChain filterChain) throws ServletException, IOException {
    var tokenJWT = recoverTocken(request);
    if(tokenJWT != null){
        var subject = tokenService.getSubject(tokenJWT);
        var user = userRepository.findByEmail(subject);
        var authentication = new UsernamePasswordAuthenticationToken(user, null, user.getAuthorities());
        SecurityContextHolder.getContext().setAuthentication(authentication);
    }
    filterChain.doFilter(request, response);
}
```

No front-end, passei o token como <i>Bearer</i> em todas as requisições e guardei o cargo do usuário para exibir apenas as funcionalidades permitidas, com a validação dos cargos também feita na API.
</details>

<details>
  <summary>Separação entre front-end e back-end com Docker Compose</summary>
  <br>
O front-end começou como templates Thymeleaf dentro da API. Fiz a refatoração que separou o front-end em um projeto próprio (HTML, CSS e JavaScript) consumindo a API REST, e criei um <code>docker-compose.yml</code> com um container Nginx para servir o front e um container MySQL com volume persistente, o que resolveu os problemas de CORS no navegador.
</details>

<details>
  <summary>Telas e regras de negócio de apontamento e aprovação</summary>
  <br>
Desenvolvi as telas de apontamento de horas, de consulta dos apontamentos e de aprovação, consumindo a API. No back-end, apliquei as regras de negócio nas consultas de horas e implementei a edição de usuários, clientes e CRs e a exclusão dos relacionamentos entre eles.
</details>

<details>
  <summary>Exportação para Excel com cálculo de verbas</summary>
  <br>
Implementei a exportação dos apontamentos para Excel com a biblioteca Aspose Cells. A planilha traz data inicial e final, tipo de hora, CR, colaborador, cliente, justificativa, status e as colunas das verbas de pagamento usadas pela 2RP (1601, 1602, 809, 3000 e 3001), com cabeçalho formatado e estilos por status.
</details>

##### Diagrama MER
<details>

![image](https://github.com/dragonfatec/Projeto-web/assets/107444159/63630370-4875-4d81-932c-e9126994a1b0)

</details>

#### Hard Skills

- **Java e Spring Boot**: Sei fazer com autonomia
- **Spring Data JPA**: Sei fazer com autonomia
- **Spring Security, JWT e BCrypt**: Sei fazer com autonomia
- **JavaScript (Fetch API) e HTML/CSS**: Sei fazer com autonomia
- **MySQL**: Sei fazer com autonomia
- **Docker Compose**: Sei fazer com ajuda

#### Soft Skills

**Proatividade**: Iniciei a estrutura do projeto antes da primeira sprint para que a equipe tivesse um padrão a seguir desde o começo.

**Iniciativa**: Propus separar o front-end do back-end por ser a prática mais adotada no mercado para APIs RESTful, e usei Docker para padronizar o ambiente. Como a equipe tinha pouca experiência com Docker, a mudança assustou no começo; apoiei os colegas na configuração e, com o tempo, todos se acostumaram e passaram a trabalhar com o mesmo ambiente, sem os problemas de CORS que tínhamos antes.

---

## Navegação entre Projetos

<p align="center"><a href="./API-2-semestre.md">← 2º Semestre</a> · <a href="../README.md">🏠 Início</a> · <a href="./API-4-semestre.md">4º Semestre →</a></p>
