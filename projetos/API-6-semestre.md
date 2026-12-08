<h1 align="center">API 6º Semestre — FloraTrack</h1>
<p align="center"><strong>Período:</strong> 2025-1</p>

![banner-api-6](../assets/kersys_ltda_cover.jpeg)


### Empresa Parceira: [Kersys](https://kersys.com.br/)

### Problema:
Não existia uma solução centralizada para o monitoramento e a gestão de áreas reflorestadas. Sem ferramentas que integrassem dados de saúde das árvores, captura de CO₂, qualidade do solo, biodiversidade e financiamento, as decisões estratégicas ficavam prejudicadas. Era necessário usar Inteligência Artificial para analisar esses dados, prever tendências e indicar as práticas com maior chance de sucesso.

### Solução Entregue pela Equipe:
A equipe Localhost:308 desenvolveu uma plataforma de gestão de áreas reflorestadas. As empresas responsáveis enviam os dados mensais de cada área, que ficam armazenados para acompanhar a evolução ao longo do tempo. A API em Flask combina PostgreSQL (dados cadastrais) e MongoDB (grande volume de registros de acompanhamento), e o front-end em React apresenta dashboards, a importação de arquivos CSV e uma tela de insights com Machine Learning, que prevê a saúde das árvores e aponta as práticas associadas a uma alta taxa de sobrevivência. A plataforma também atende à LGPD, com termos de uso versionados e criptografia dos dados pessoais.

[Repositório do Projeto](https://github.com/Localhost-308/API-BD6) · [Back-end](https://github.com/Localhost-308/server) · [Front-end](https://github.com/Localhost-308/client)

<div> Mockup do projeto </div>
<details>

https://github.com/user-attachments/assets/b31513f2-7300-4c2a-9eef-77439e0d104b

https://github.com/user-attachments/assets/58ae0a9d-3960-439f-8e10-f8648e28d2bb

</details>

#### Tecnologias Utilizadas
> - **Python e Flask**: API REST, com SQLAlchemy (ORM), Marshmallow (serialização) e Flask-JWT-Extended.
> - **PostgreSQL**: Banco relacional dos dados cadastrais.
> - **MongoDB**: Banco não relacional dos registros mensais das áreas.
> - **Pandas, scikit-learn e mlxtend**: Preparação dos dados, modelo preditivo e regras de associação.
> - **React, TypeScript e Vite**: Front-end da aplicação.
> - **Ant Design e ECharts**: Componentes visuais e gráficos interativos.
> - **Docker e Docker Compose**: Containers da API, do PostgreSQL e do MongoDB.
> - **Git, GitHub e Jira**: Versionamento e gestão das tarefas.

#### Contribuições Pessoais

<details>
  <summary>Base do back-end em Flask com Docker</summary>
  <br>
Criei a estrutura inicial da API em Flask: configuração, inicialização da aplicação, models com SQLAlchemy, schemas com Marshmallow, o primeiro controller (usuários) e o <code>Dockerfile</code> e <code>docker-compose.yml</code> com a API e o PostgreSQL. Depois, adicionei o MongoDB ao compose e configurei a conexão, criando a arquitetura híbrida usada pelo restante da equipe.
</details>

<details>
  <summary>Machine Learning: previsão da saúde das árvores e regras de associação</summary>
  <br>
Treinei um modelo de regressão logística (classificação binária) com o scikit-learn, fora do repositório, a partir de uma planilha que a equipe gerou com os dados das áreas plantadas. Para enriquecer a base, foram incorporados dados históricos do INMET (Instituto Nacional de Meteorologia), como índice pluviométrico e radiação solar, relacionados ao mês do plantio. A variável alvo foi definida pela taxa de sobrevivência das árvores (árvores vivas sobre árvores plantadas): áreas com mais de 70% de sobrevivência foram consideradas um ambiente propício (resultado 1) e as demais, não propício (resultado 0).
<br><br>
Implementei também os endpoints de Machine Learning e a tela de insights do front-end. O primeiro endpoint carrega o modelo treinado (<code>model_v2.pkl</code>) e o seu scaler, aplica <i>one-hot encoding</i> nas variáveis categóricas (fontes de água, manejo de pragas, adubação, irrigação, ameaças ambientais, estágio e qualidade da água) e devolve a previsão para a área informada.
<br><br>
O segundo endpoint usa o algoritmo <b>Apriori</b> para encontrar as combinações de práticas mais frequentes nas áreas com taxa de sobrevivência acima de 70%:

```python
df['high_survival'] = df['tree_survival_rate'] > 70
high_survival_practices = df[df['high_survival']][
    ['water_sources', 'pest_management', 'fertilization', 'irrigation', 'environmental_threats']
]
practices_dummies = pd.get_dummies(high_survival_practices)

frequent_itemsets = apriori(practices_dummies, min_support=0.05, use_colnames=True)
rules = association_rules(frequent_itemsets, metric="confidence", min_threshold=0.5)
```

Com isso, o planejador consegue simular um cenário de plantio e ver quais práticas têm maior relação com o sucesso do reflorestamento.
</details>

<details>
  <summary>Termos e Condições versionados (LGPD)</summary>
  <br>
Implementei o versionamento dos Termos e Condições de Uso. O administrador cadastra ou edita o texto, e cada alteração gera uma nova versão (data + sequencial), que pode ser marcada como obrigatória. O aceite do usuário é registrado com a versão, o IP e o <i>user agent</i>, e um endpoint verifica se o usuário já aceitou a versão vigente. Caso não tenha aceitado, o front-end exige a reconfirmação antes de liberar o acesso, garantindo um registro auditável em conformidade com a LGPD.
</details>

<details>
  <summary>Dashboard e importação de CSV</summary>
  <br>
No front-end, desenvolvi o novo layout da aplicação e as funcionalidades do dashboard: filtros, legendas e estilo dos gráficos, notificações e cards com detalhes das áreas. Também implementei a importação de arquivos CSV de ponta a ponta (tela no React e endpoint no Flask) e corrigi validações e endpoints de informações das áreas.
</details>

#### Hard Skills

- **Python e Flask**: Sei fazer com autonomia
- **MongoDB**: Sei fazer com ajuda
- **Machine Learning (scikit-learn, Pandas, Apriori)**: Sei fazer com ajuda
- **React com TypeScript e ECharts**: Sei fazer com autonomia
- **Docker Compose**: Sei fazer com autonomia
- **LGPD aplicada a sistemas**: Sei fazer com autonomia

#### Soft Skills

**Colaboração**: Priorizei as tarefas que serviam de base para os demais integrantes, como a estrutura da API e a conexão com os bancos, para que a equipe pudesse desenvolver em paralelo desde o início.

**Autodidatismo**: Machine Learning era um assunto novo para mim. Estudei por conta própria regressão logística e regras de associação para conseguir entregar a funcionalidade de insights pedida pelo cliente.

---

## Navegação entre Projetos

<p align="center"><a href="./API-5-semestre.md">← 5º Semestre</a> · <a href="../README.md">🏠 Início</a></p>
