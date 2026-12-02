## Mapeamento do Ecossistema Industrial e de Serviços da Região de São José dos Campos
 ### Projeto Integrador (API) | FATEC São José dos Campos

Projeto desenvolvido no âmbito da disciplina de Aprendizagem por Projetos Integrados (API), do curso de Tecnologia em Logística da FATEC São José dos Campos.

O projeto tem como objetivo desenvolver uma solução de análise e visualização de dados capaz de identificar, organizar e apresentar informações relacionadas aos principais setores industriais e de serviços de São José dos Campos.


## Índice

- [Sobre o Projeto API](#sobre-o-projeto-api)
- [Equipe](#equipe)
- [Objetivo do Projeto](#objetivo-do-projeto)
- [Base de dados](#base-de-dados)
- [Tecnologias utilizadas](#tecnologias-utilizadas)
- [Desenvolvimento e entregas](#desenvolvimento-e-entregas)
- [Product Backlog](#product-backlog)
  - [Sprint 1 — Levantamento das Fontes de Dados](#sprint-1--levantamento-das-fontes-de-dados)
  - [Sprint 2 — Análise e Desenvolvimento](#sprint-2--análise-e-desenvolvimento)
  - [Sprint 3 — Finalização e Entrega](#sprint-3--finalização-e-entrega)
- [Resultados alcançados](#resultados-alcançados)
- [Minha experiência e aprendizados](#minha-experiência-e-aprendizados)
  

---

## Sobre o projeto API

Este projeto foi desenvolvido no âmbito do Projeto Integrador da Faculdade de Tecnologia de São José dos Campos (FATEC), com o objetivo de mapear e analisar o ecossistema industrial e de serviços do município de São José dos Campos, identificando características econômicas, produtivas e geográficas da região.

A proposta consiste em transformar dados públicos em informações estruturadas e visualmente acessíveis, contribuindo para a compreensão da dinâmica econômica regional e apoiando análises relacionadas ao mercado de trabalho, à geração de empregos e às oportunidades de desenvolvimento profissional.


## Equipe

| Função | Nome | LinkedIn & GitHub |
| :---: | :--- | :---: |
| **Product Owner** | Jéssica Vitória Magalhães Reis | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jéssica-reis-161550232) [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/jessicarmagalhaes21-png) |
| **Scrum Master** | Patrícia do Carmo Lourenço | [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/patricialourenco483-ai) |
| **Developer** | Ana Beatriz Viana Chagas | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ana-beatriz-viana-60a84128b) [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/vianachagasaanabeatriz/Informatica-aplicada-a-logistica-) |
| **Developer** | Letícia Rafaela Ribeiro | [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/leticiaa2007) |
| **Developer** | Talitha de Barros Ferreira Santos | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/talitha-de-barros-ferreira-213740309) [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/talithadebarros-ux) |
| **Developer** | Pedro de Vasconcelos | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pedro-de-vasconcelos-rodrigues-3183a731b) |

## Objetivo do Projeto

Desenvolver uma solução de análise e visualização de dados capaz de:

- Mapear o ecossistema industrial e de serviços da região de São José dos Campos;
- Identificar os principais setores produtivos;
- Organizar os dados econômicos e industriais;
- Desenvolver uma solução de análise e visualização de dados;
- Utilizar dados públicos e institucionais;
- Identificar e classificar as atividades econômicas predominantes;
- Representar geograficamente a distribuição das empresas ou setores produtivos;
- Apresentar indicadores econômicos e produtivos relevantes;
- Criar gráficos sobre a participação dos diferentes setores na economia regional.

## Base de dados

O desenvolvimento utilizou informações da RAIS (Relação Anual de Informações Sociais), base pública que reúne dados sobre estabelecimentos e vínculos empregatícios no Brasil.

Inicialmente, a equipe recebeu uma base de abrangência nacional. Posteriormente, foi realizado um processo de filtragem para selecionar exclusivamente os registros referentes ao município de São José dos Campos, utilizando Python.

Após essa etapa, os dados passaram por procedimentos de organização, tratamento e verificação, visando melhorar sua consistência e facilitar as análises.

---
## Tecnologias utilizadas

As principais ferramentas utilizadas ou previstas para o desenvolvimento do projeto são:

- Python
- Google Colab
- Power BI
- GitHub
- Microsoft Excel
- Microsoft Word

## Desenvolvimento e entregas

Ao longo das Sprints, o projeto evoluiu desde o tratamento da base de dados até a construção e o aprimoramento das visualizações.

Entre as principais entregas estão:

- Base de dados tratada e organizada.
- Identificação de estabelecimentos por porte.
- Análise de vínculos empregatícios por setor e subsetor.
- Distribuição geográfica dos vínculos.
- Análise por natureza jurídica.
- Visualização das atividades econômicas por CNAE.
- Aprimoramento dos dashboards para ampliar as possibilidades de análise.


---
#  Product Backlog

O Product Backlog apresenta as necessidades, funcionalidades e atividades previstas para o desenvolvimento do projeto.

## Sprint 1 — Levantamento das Fontes de Dados

Objetivo: Obter, organizar e preparar os dados da RAIS para as etapas de análise e visualização.


### Product Backlog — Sprint 1


| Rank | Prioridade | User Story | Sprint |
| :---: | :---: | :--- | :---: |
| 1 | Alta | Como tomador de decisão de políticas públicas, quero ter acesso aos dados disponíveis na RAIS relacionados às empresas e atividades econômicas, para ter as informações que poderão ser necessárias ao desenvolvimento do projeto. | 1 |
| 2 | Alta | Como tomador de decisão de políticas públicas, quero visualizar a base de dados da RAIS organizada em uma estrutura clara e padronizada, para facilitar o consumo e a interpretação das informações. | 1 |
| 3 | Alta | Como tomador de decisão de políticas públicas, quero acessar dados sem duplicidades e inconsistências, para ter confiabilidade nos dados e tomar decisões baseadas em informações precisas. | 1 |
| 4 | Alta | Como tomador de decisão de políticas públicas, quero consultar os conjuntos de dados e campos específicos da RAIS (empresas e atividades), para selecionar apenas os indicadores necessários ao acompanhamento dos projetos. | 1 |


## Sprint 2 — Análise e Desenvolvimento

Objetivo: Analisar os dados tratados e iniciar a construção das visualizações e do dashboard no Power BI.



### Product Backlog — Sprint 2

| Rank | Prioridade | User Story | Sprint |
| :---: | :---: | :--- | :---: |
| 1 | Alta | Como tomador de decisão de políticas públicas, quero que as empresas sejam classificadas por setor e atividade econômica, para possibilitar a análise dos diferentes segmentos existentes na região e garantir uma visão estruturada dos dados. | 2 |
| 2 | Alta | Como formulador de políticas públicas, quero identificar a distribuição geográfica das empresas e setores produtivos, para compreender como as atividades econômicas estão distribuídas na região e ter uma visão clara do cenário local. | 2 |
| 3 | Alta | Como gestor público, quero que sejam definidos os indicadores econômicos e produtivos que serão apresentados, para destacar as informações mais relevantes na análise dos dados e garantir que o painel traga clareza e objetividade. | 2 |
| 4 | Alta | Como usuário do painel, quero visualizar gráficos sobre a participação dos diferentes setores na economia regional, para compreender de forma rápida a distribuição das atividades econômicas. | 2 |
| 5 | Alta | Como tomador de decisão de políticas públicas, quero receber as respostas às questões de análise do projeto (setores predominantes, macroprocessos produtivos, relação com desenvolvimento tecnológico e inovação e oportunidades para o engenheiro de produção), para compreender o ecossistema industrial e de serviços de São José dos Campos. | 2 |
| 6 | Alta | Como formulador de políticas públicas, quero receber um relatório técnico que documente todas as etapas realizadas, os métodos utilizados e os resultados obtidos, para que eu tenha clareza sobre o desenvolvimento do projeto. | 3 |



## Sprint 3 — Finalização e Entrega

Objetivo: Finalizar o dashboard, validar os resultados, organizar a documentação e preparar a entrega do projeto.


### Product Backlog — Sprint 3


| Rank | Prioridade | User Story | Sprint |
| :---: | :---: | :--- | :---: |
| 1 | Alta | Como tomador de decisão de políticas públicas, quero ter acesso aos filtros e mecanismos de navegação no Dashboard, para consultar informações específicas de empresas, setores e localidades, garantindo que eu consiga acessar os dados de forma prática e direcionada. | 3 |
| 2 | Alta | Como tomador de decisão de políticas públicas, quero receber uma análise comparativa entre diferentes segmentos industriais e de serviços, que identifique as diferenças e características de cada setor analisado, para que eu possa compreender melhor o panorama apresentado. | 3 |
| 3 | Alta | Como tomador de decisões de políticas governamentais, quero receber a apresentação final, na qual sejam mostrados o desenvolvimento do projeto, os resultados alcançados e as conclusões obtidas. | 3 |
| 4 | Média | Como gestor público, quero visualizar um vídeo sobre o projeto publicado e divulgado no YouTube. | 3 |
| 5 | Alta | Como gestor público, quero observar uma apresentação do trabalho clara explicando todo o processo do trabalho em um evento acadêmico. | 3 |

---



## Resultados alcançados

O projeto possibilitou transformar uma extensa base de dados pública em informações mais organizadas e acessíveis, permitindo visualizar características importantes do cenário industrial e de serviços de São José dos Campos.

Os dashboards desenvolvidos proporcionam uma visão mais ampla da distribuição das atividades econômicas, dos estabelecimentos e dos vínculos empregatícios, contribuindo para a interpretação do perfil produtivo regional.

---

## Minha experiência e aprendizados

Participar deste projeto foi uma oportunidade de aproximar os conhecimentos acadêmicos de uma aplicação prática envolvendo análise de dados e tecnologia.

Durante o desenvolvimento, tive meu primeiro contato com ferramentas como Python e Power BI, além de compreender melhor a importância da qualidade dos dados, da organização das informações e da construção de indicadores para apoiar a tomada de decisões.

A experiência também contribuiu para o desenvolvimento de habilidades como trabalho em equipe, resolução de problemas, pensamento analítico e aprendizado de novas tecnologias.

Além dos conhecimentos técnicos, o projeto ampliou minha compreensão sobre como a análise de dados pode contribuir para estudos econômicos, planejamento e desenvolvimento regional.

---

## Contexto acadêmico

**Instituição: Faculdade de Tecnologia de São José dos Campos — FATEC**

Curso: Tecnologia em Logística

Projeto: Projeto Integrador (API)

Equipe: **SMARTCHAIN**

Repositório pessoal de portfólio, originado por fork do projeto desenvolvido em equipe pela SMARTCHAIN.

[Repositório original da equipe](https://github.com/Smartchain-fatec/API---1-Semestre-SMARTCHAIN)
