<h1 align="center">API 4º Semestre — Oracle Partner Tracker</h1>
<p align="center"><strong>Período:</strong> 2024-1</p>

![banner-api-4](../assets/banner-oracle.png)


### Empresa Parceira: [Oracle](https://www.oracle.com/br/)

### Problema:
A Oracle tinha dificuldade para acompanhar e analisar os dados das empresas parceiras no OPN (Oracle PartnerNetwork), como as trilhas (tracks), expertises e certificações de cada parceiro. Sem uma plataforma moderna, era difícil visualizar a evolução dos parceiros e tomar decisões estratégicas.

### Solução Entregue pela Equipe:
A equipe CodeCatss desenvolveu o Oracle Partner Tracker, uma plataforma web para cadastrar e acompanhar as empresas parceiras, suas tracks, expertises, workloads e certificações. O sistema importa dados via CSV, apresenta dashboards com indicadores (parceiros por estado, por track e por expertise, evolução mensal) e exporta relatórios em PDF.

[Repositório do Projeto](https://github.com/codecatss/API-BD4) · [Back-end](https://github.com/codecatss/backend-spring-API4) · [Front-end](https://github.com/codecatss/frontend-vue-API4)

<div> Mockup do projeto </div>
<details>

![dashboard](../assets/oracle-dashboard-mockup.png)

![image](https://github.com/user-attachments/assets/02255cea-b86e-47e7-aae9-e36c271c3ed3)

![image](https://github.com/user-attachments/assets/6f130753-4326-41fb-a3b6-3dcebba0129a)

![image](https://github.com/user-attachments/assets/6a7131fb-e452-425f-85b0-237feb4a68e8)

</details>

#### Tecnologias Utilizadas
> - **Java e Spring Boot**: API REST do sistema.
> - **Spring Data JPA e JPQL**: Persistência e consultas agregadas para os dashboards.
> - **Oracle Database e PL/SQL**: Banco de dados relacional, com permissões por perfil e triggers.
> - **Flyway**: Versionamento do esquema do banco de dados.
> - **OpenCSV**: Importação de dados em CSV.
> - **iText**: Geração de relatórios em PDF.
> - **Spring Security e JWT**: Autenticação e autorização.
> - **Vue.js**: Front-end da aplicação.
> - **Git, GitHub e Jira**: Versionamento e gestão das tarefas.

#### Contribuições Pessoais

<details>
  <summary>Endpoint e consultas do Dashboard com JPQL</summary>
  <br>
Criei o <code>DashboardController</code>, o <code>DashboardService</code> e os DTOs do dashboard, com o endpoint que retorna os KPIs da tela inicial. Para os gráficos, escrevi consultas JPQL que já devolvem DTOs prontos para o front-end usando <i>constructor expressions</i>:

```java
@Query("select new Oracle.Partner.Tracker.dto.StatePerCompany(c.state, COUNT(c.state) as companyCount) " +
       "from Company c GROUP BY c.state")
List<StatePerCompany> getCompaniesByState();

@Query("SELECT new Oracle.Partner.Tracker.dto.TrackPerCompany(o.name, COUNT(DISTINCT c.id)) FROM Company c " +
       "LEFT JOIN c.companyOpnTrack co LEFT JOIN co.opnTrack o GROUP BY o.name")
List<TrackPerCompany> getTrackPerCompany();
```
</details>

<details>
  <summary>Modelagem dos relacionamentos entre as entidades</summary>
  <br>
Implementei os relacionamentos N:N do domínio como entidades de associação (<code>CompanyOpnTrack</code>, <code>OpnTrackExpertise</code>, <code>ExpertiseCertification</code>, <code>WorkloadExpertise</code> e <code>UserCertification</code>), ajustei o <code>ddl.sql</code> e reorganizei os enums do projeto (status, OPN status, roles e operações de ingestão). Também criei o script DML com dados de exemplo e atualizei a documentação do banco em português e inglês.
</details>

<details>
  <summary>Cadastro de empresas e expertises</summary>
  <br>
No back-end, implementei os endpoints POST de empresas e expertises usando <code>record</code> como DTO de entrada. No front-end em Vue, desenvolvi a tela de CRUD de empresas, com a tabela de listagem e o formulário de cadastro, e criei utilitários que preenchem o endereço pelo CEP (ViaCEP) e os dados da empresa pelo CNPJ (ReceitaWS):

```javascript
async function get_address_by_cep(cep){
    const response = await fetch(`https://viacep.com.br/ws/${cep}/json/`);
    const data = await response.json();
    return data;
}
```
</details>

<details>
  <summary>Exportação de relatório em PDF</summary>
  <br>
Implementei a exportação do dashboard em PDF com a biblioteca iText, gerando o documento no back-end e disponibilizando o download no menu lateral do front-end.
</details>

<details>
  <summary>Administração do Banco de Dados</summary>
  <br>
No início do projeto, assumi o papel de Database Administrator (DBA). Criei os usuários do banco e apliquei as permissões e os níveis de acesso de acordo com o perfil de cada usuário do sistema, garantindo mais segurança e organização no gerenciamento dos dados. Essas configurações foram feitas diretamente no servidor de banco de dados, por isso não aparecem no histórico do repositório.
</details>

<details>
  <summary>PL/SQL: triggers para histórico de alterações</summary>
  <br>
Utilizando PL/SQL no Oracle Database, criei triggers que monitoram os eventos de atualização e de carga (upload) em tabelas do sistema e registram automaticamente o histórico das modificações. Assim, o banco mantém a rastreabilidade das mudanças sem depender da aplicação, preservando a integridade dos dados. Assim como a parte de permissões, essas triggers foram criadas diretamente no banco.
</details>
##### Diagrama MER
<details>

![image](../assets/oracle-diagrama-mer.png)

</details>

#### Hard Skills

- **Java e Spring Boot**: Sei fazer com autonomia
- **JPQL e consultas agregadas**: Sei fazer com autonomia
- **Modelagem relacional (N:N, entidades associativas)**: Sei fazer com autonomia
- **Oracle Database e PL/SQL (usuários, permissões e triggers)**: Sei fazer com autonomia
- **Vue.js**: Sei fazer com ajuda
- **Geração de PDF com iText**: Sei fazer com ajuda

#### Soft Skills

**Adaptabilidade**: Neste semestre mudei de grupo e passei a trabalhar com o Laroy e com novos colegas. Como o time era novo, todos estavam abertos a sugestões e opiniões, o que facilitou minha adaptação ao padrão do projeto e a resolução dos conflitos de merge entre as entidades, que estavam travando a equipe.

**Colaboração**: Mantive a documentação do banco atualizada em português e inglês para que todos os integrantes entendessem o modelo de dados.

---

## Navegação entre Projetos

<p align="center"><a href="./API-3-semestre.md">← 3º Semestre</a> · <a href="../README.md">🏠 Início</a> · <a href="./API-5-semestre.md">5º Semestre →</a></p>
