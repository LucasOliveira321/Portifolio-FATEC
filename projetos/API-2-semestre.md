<h1 align="center">API 2º Semestre — Controle de Jornada — Horas Extras e Sobreavisos (Desktop)</h1>
<p align="center"><strong>Período:</strong> 2023-1</p>

### Empresa Parceira: [2RP](https://2rpnet.com.br/)

### Problema:
A empresa enfrentava dificuldades na gestão das horas extras e dos sobreavisos dos colaboradores. O registro e a aprovação eram manuais, lentos e sujeitos a erros, o que atrasava o pagamento e não oferecia uma visão centralizada para os gestores.

### Solução Entregue pela Equipe:
A equipe Dragon desenvolveu um software desktop em Java para controle de jornada. O colaborador registra suas horas extras e sobreavisos, informando equipe, cliente e justificativa; o gestor visualiza e aprova ou reprova os lançamentos da sua equipe; e o administrador cadastra usuários, equipes, clientes e os relacionamentos entre eles. O sistema também oferece consultas, um dashboard e a exportação dos apontamentos em CSV.

[Repositório do Projeto](https://github.com/dragonfatec/projeto2023)

<div> Mockup do projeto </div>
<details>

https://user-images.githubusercontent.com/111617449/229277325-9ba27ca7-5a0c-4368-9787-75d5b2127dc4.mp4

</details>

#### Tecnologias Utilizadas
> - **Java**: Linguagem do sistema, com as regras de negócio e a camada de acesso a dados.
> - **JavaFX**: Framework de interfaces gráficas usado para construir as telas (FXML e controllers).
> - **CSS**: Estilização das telas JavaFX.
> - **PostgreSQL**: Banco de dados relacional da aplicação.
> - **JDBC**: API de conexão entre Java e o PostgreSQL.
> - **Git e GitHub**: Versionamento do código e colaboração da equipe.

#### Contribuições Pessoais

<details>
  <summary>Camada de acesso a dados com JDBC (ConnectionFactory)</summary>
  <br>
Fui o principal responsável pela classe <code>ConnectionFactory</code>, que centraliza a conexão com o PostgreSQL e todas as operações SQL do sistema. Nela implementei os métodos de cadastro (usuário, equipe, cliente), o apontamento de horas, os relacionamentos N:N entre equipe e usuário e entre equipe e cliente, a atualização de status de aprovação, a validação do login e as consultas usadas pelas telas:

```java
public void apontarHoras(String matricula, String data_inicial, String data_final, String equipe,
                         String tipo_hora, String justificativa, String cliente){
    runAtualizar(String.format("INSERT INTO hora (matricula, data_hora_inicial, data_hora_final, justificativa, " +
        "id_equipe, tipo_hora, id_cliente, status) VALUES ('%s','%s','%s','%s',%s,'%s',%s,'Em andamento');", ...));
}
```

Ao longo do semestre, fui refatorando essa classe e ajustando as telas que dependiam dela, para que todo o acesso ao banco passasse por um único ponto.
</details>

<details>
  <summary>Telas de registro e aprovação de horas</summary>
  <br>
Conectei as telas JavaFX ao banco de dados. Na tela de <b>Registrar Hora</b>, os <code>ChoiceBox</code> de equipe e cliente são preenchidos a partir do banco, e o botão confirmar grava o apontamento. Na tela de <b>Aprovar Hora</b>, implementei a busca das horas da equipe de acordo com o cargo do usuário logado, garantindo que o gestor não aprove as próprias horas.
</details>

<details>
  <summary>Tela de administração, dashboard e exportação CSV</summary>
  <br>
Desenvolvi as funcionalidades da tela de Admin: cadastro de equipes e clientes, vínculo de usuários e clientes às equipes e ordenação dos usuários por equipe. Também escrevi as consultas SQL do dashboard e o método <code>getInfoCSV</code>, que reúne os apontamentos de um colaborador para exportação em CSV.
</details>

<details>
  <summary>Script do banco de dados</summary>
  <br>
Mantive atualizados os scripts DDL e DML do banco <code>controle-de-ponto</code> conforme a modelagem evoluía durante as sprints.
</details>

##### Diagrama MER
<details>

![image](https://user-images.githubusercontent.com/111617449/229276548-1e06eba6-4375-4105-a716-d6ac273abda0.png)

</details>

#### Hard Skills

- **Java (POO)**: Sei fazer com autonomia
- **JavaFX**: Sei fazer com ajuda
- **JDBC e SQL (DDL, DML, DQL)**: Sei fazer com autonomia
- **PostgreSQL**: Sei fazer com ajuda

#### Soft Skills

**Responsabilidade**: Como a camada de banco era usada por todas as telas, assumi a tarefa de mantê-la estável e de ajustar as classes dos colegas a cada mudança, para que a equipe não ficasse bloqueada.

**Comunicação**: Para criar o script SQL, eu precisava de um modelo de dados definido. No início do semestre, conduzi o alinhamento da equipe na construção do MER e, com ele aprovado, entreguei o script do banco, o que destravou as entregas dos colegas que dependiam das tabelas.

**Aprendizado contínuo**: Montar as consultas concatenando strings funcionou para a entrega, mas mostrou na prática a importância de consultas parametrizadas e de frameworks de persistência, que passei a usar no semestre seguinte com JPA.

---

## Navegação entre Projetos

<p align="center"><a href="./API-1-semestre.md">← 1º Semestre</a> · <a href="../README.md">🏠 Início</a> · <a href="./API-3-semestre.md">3º Semestre →</a></p>
