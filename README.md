<div align="center">

<img src="./assets/banner.svg" width="100%" alt="JEN Tech Solutions · João Evangelista, Founder & Owner"/>

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&duration=3200&pause=900&color=3FD1A0&center=true&vCenter=true&width=680&lines=Da+fonte+bruta+ao+painel+que+decide.;BI+%C2%B7+Engenharia+de+Dados+%C2%B7+Automa%C3%A7%C3%A3o+%C2%B7+Produtos+de+Dados;Dados+que+funcionam%2C+se+sustentam+e+geram+valor." alt="Da fonte bruta ao painel que decide."/></a>

<p>
  <a href="mailto:joaoevangelista@jentech.com.br"><img src="https://img.shields.io/badge/contato-joaoevangelista%40jentech.com.br-23866B?style=flat-square&logo=maildotru&logoColor=white" alt="E-mail"/></a>
  <a href="https://www.linkedin.com/in/jo%C3%A3o-evangelista-8a6409392"><img src="https://img.shields.io/badge/LinkedIn-João_Evangelista-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <img src="https://img.shields.io/badge/atendimento-remoto_em_todo_o_Brasil-1B2E45?style=flat-square" alt="Atendimento remoto em todo o Brasil"/>
  <img src="https://img.shields.io/badge/contratação-PJ_via_JEN_Tech-1B2E45?style=flat-square" alt="Contratação PJ via JEN Tech"/>
</p>

</div>

<br/>

## Olá, eu sou o João

Sou **consultor de dados e founder da JEN Tech Solutions**. Trabalho de ponta a ponta: entendo a dor do negócio, defino o indicador junto com a área, integro e modelo as fontes e entrego o painel **funcionando, documentado e governado**.

Já atuei em **ambientes corporativos de grande porte**, cuidando de governança e performance de Power BI, Microsoft Fabric e Databricks em escala, e em **projetos para o Judiciário e o setor público**, do Data Warehouse ao portal de painéis usado pela gestão. Pela JEN Tech, levo essa experiência para clientes públicos e privados e desenvolvo **produtos de dados próprios**.

<table>
<tr>
<td width="25%" valign="top"><sub>HOJE</sub><br/><b>Founder & Owner</b><br/><sub>JEN Tech Solutions</sub></td>
<td width="25%" valign="top"><sub>FOCO</sub><br/><b>BI · Engenharia de Dados</b><br/><sub>Data Warehouse e governança</sub></td>
<td width="25%" valign="top"><sub>EXPERIÊNCIA</sub><br/><b>Dados desde 2021</b><br/><sub>corporativo, Judiciário e setor público</sub></td>
<td width="25%" valign="top"><sub>IDIOMAS</sub><br/><b>PT · EN C1 · ES B2</b><br/><sub>atendimento remoto</sub></td>
</tr>
</table>

---

## Arquiteturas que eu construo

```mermaid
flowchart LR
    subgraph S["Fontes"]
      S1["ERPs e bancos<br/>relacionais"]
      S2["APIs e sistemas<br/>governamentais"]
      S3["Planilhas e<br/>dados abertos"]
    end
    subgraph I["Ingestão"]
      I1["Apache Hop<br/>ETL / ELT"]
      I2["Python · RPA"]
      I3["PySpark<br/>Databricks"]
    end
    subgraph C["Camada analítica"]
      C1["Data Lake<br/>bruto → tratado"]
      C2["Data Warehouse<br/>modelo dimensional"]
      C3["Modelo semântico<br/>Power BI / Fabric"]
    end
    subgraph D["Consumo"]
      D1["Power BI · Qlik"]
      D2["Metabase · Superset"]
    end
    S --> I --> C --> D
    G["Governança e observabilidade<br/>RLS · padrões · documentação · Grafana"] -.-> I
    G -.-> C
    G -.-> D
    style G fill:#1B2E45,stroke:#3FD1A0,color:#fff
```

| Arquitetura | Como fica na prática | Stack principal |
|:--|:--|:--|
| **Lakehouse corporativo** | Data Lake em camadas, processamento distribuído e modelos semânticos governados, com monitoramento de capacidade. | Databricks · PySpark · Microsoft Fabric · Power BI |
| **Data Warehouse clássico** | Pipelines com regras de negócio documentadas alimentando um modelo dimensional para indicadores consistentes. | Apache Hop · PostgreSQL · SQL · Power BI · Qlik Sense |
| **Analytics open source em containers** | Ambiente analítico completo e reproduzível, com banco, ferramenta de BI e diagnóstico de performance. | Docker · PostgreSQL · Metabase · Superset |
| **Automação de coleta (RPA)** | Robôs que extraem dados de sistemas sem API e entregam cargas rastreáveis para o ETL. | Python · RPA · Apache Hop |
| **Microsserviços para produtos de dados** | Gateway, autenticação, mensageria, armazenamento de objetos e observabilidade completa. | Angular · RabbitMQ · MinIO · Prometheus · Grafana · Loki |
| **Portal de BI com controle de acesso** | Painéis centralizados com autenticação, perfis e permissões por área. | Power BI · RLS · Data Warehouse |

---

## Setores em que atuo

<table>
<tr>
<td width="25%" valign="top" align="center"><h3>🛒</h3><b>Varejo</b><br/><sub>Governança e performance de BI em grande escala, painéis comerciais e diagnóstico de lentidão.</sub></td>
<td width="25%" valign="top" align="center"><h3>⚖️</h3><b>Judiciário</b><br/><sub>Bases processuais, produtividade e movimentação processual para magistrados e gestão.</sub></td>
<td width="25%" valign="top" align="center"><h3>🏛️</h3><b>Setor público</b><br/><sub>Obras, contratos, licitações, finanças, RH, frota, compras e patrimônio.</sub></td>
<td width="25%" valign="top" align="center"><h3>🌾</h3><b>Agronegócio</b><br/><sub>Gestão bovina e de pastagens com dados na palma da mão do produtor.</sub></td>
</tr>
</table>

---

## Projetos selecionados

| Projeto | O que foi feito | Stack |
|:--|:--|:--|
| **Pecuária Inteligente** <br/><sub>produto JEN Tech · com a Biviz</sub> | Plataforma de gestão bovina e de pastagens em microsserviços, com observabilidade completa. | Angular · PostgreSQL · RabbitMQ · MinIO · Prometheus · Grafana · Loki · Docker |
| **Portal de BI do setor público** <br/><sub>liderança técnica de dados</sub> | Portal centralizado de painéis Power BI com permissões por área, sobre um Data Warehouse de obras, contratos e licitações. | Power BI · Apache Hop · SQL · Modelagem dimensional |
| **RPA para sistemas governamentais** | Coleta automatizada de dados de sistemas sem API, alimentando os pipelines de ETL. | Python · RPA · Apache Hop · PostgreSQL |
| **BI do Judiciário** <br/><sub>Tribunal de Justiça</sub> | Modelagem de bases processuais, pipelines e dashboards de produtividade e movimentação processual. | Apache Hop · PostgreSQL · Power BI · Qlik Sense · Docker |
| **Governança de BI corporativo** | Padrões de publicação, RLS, atualização incremental, performance de modelos de grande volume e monitoramento de capacidade. | Power BI · Microsoft Fabric · Databricks |
| **Inteligência eleitoral** | Dados eleitorais abertos transformados em estratégia para candidaturas, com painéis sobre um Data Lake. | Metabase · Data Lake · SQL |
| **Analytics para distribuidora** | Painel comercial e ambiente de diagnóstico para investigar lentidão em consultas e gráficos. | Superset · PostgreSQL · Docker |

---

## Stack por camada

| Camada | Tecnologias |
|:--|:--|
| **BI e visualização** | <img src="https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power BI"/> <img src="https://img.shields.io/badge/DAX-F2C811?style=flat-square" alt="DAX"/> <img src="https://img.shields.io/badge/Power_Query-217346?style=flat-square" alt="Power Query"/> <img src="https://img.shields.io/badge/Qlik_Sense-009848?style=flat-square&logo=qlik&logoColor=white" alt="Qlik Sense"/> <img src="https://img.shields.io/badge/Metabase-509EE3?style=flat-square&logo=metabase&logoColor=white" alt="Metabase"/> <img src="https://img.shields.io/badge/Superset-20A6C9?style=flat-square&logo=apache&logoColor=white" alt="Superset"/> |
| **Plataformas de dados** | <img src="https://img.shields.io/badge/Microsoft_Fabric-742774?style=flat-square" alt="Microsoft Fabric"/> <img src="https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white" alt="Databricks"/> <img src="https://img.shields.io/badge/Apache_Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white" alt="Apache Spark"/> |
| **Integração e ETL** | <img src="https://img.shields.io/badge/Apache_Hop-0066CC?style=flat-square" alt="Apache Hop"/> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/> <img src="https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white" alt="PySpark"/> <img src="https://img.shields.io/badge/RPA-23866B?style=flat-square" alt="RPA"/> <img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white" alt="RabbitMQ"/> |
| **Bancos e armazenamento** | <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/> <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white" alt="SQL Server"/> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"/> <img src="https://img.shields.io/badge/MinIO-C72E49?style=flat-square&logo=minio&logoColor=white" alt="MinIO"/> |
| **Infraestrutura** | <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/> <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes"/> <img src="https://img.shields.io/badge/OpenShift-EE0000?style=flat-square&logo=redhatopenshift&logoColor=white" alt="OpenShift"/> <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux"/> <img src="https://img.shields.io/badge/GitLab-FC6D26?style=flat-square&logo=gitlab&logoColor=white" alt="GitLab"/> |
| **Observabilidade** | <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus"/> <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Grafana"/> <img src="https://img.shields.io/badge/Loki-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Loki"/> |
| **Desenvolvimento e design** | <img src="https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white" alt="Angular"/> <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP"/> <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"/> <img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C#"/> <img src="https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white" alt="Figma"/> |

---

## Trajetória

| Período | Atuação |
|:--|:--|
| **2023 – hoje** | **Founder & Owner · JEN Tech Solutions**<br/><sub>BI, engenharia de dados, automação e produtos de dados para clientes públicos e privados. Inclui atuação em ambiente corporativo de grande porte com Power BI, Fabric e Databricks.</sub> |
| **2025 – 2026** | **Líder de Dados · KTECH (Kambô Tecnologia)**<br/><sub>Liderança técnica em projetos de BI para órgãos públicos: portal de painéis, Data Warehouse e RPA.</sub> |
| **2023 – 2025** | **Analista de Dados · SONDA, alocado no Tribunal de Justiça**<br/><sub>Modelagem processual, ETL/ELT em Apache Hop e PostgreSQL, dashboards em Power BI e Qlik Sense.</sub> |
| **2021 – 2023** | **Estagiário de TI · Tribunal de Justiça**<br/><sub>Suporte N2, apoio ao desenvolvimento, documentação e os primeiros dashboards institucionais.</sub> |

<table>
<tr>
<td width="50%" valign="top">

**Formação**<br/>
Bacharelado em Sistemas de Informação<br/>
<sub>Centro Universitário Uninorte · 2023 – 2027 (em andamento)</sub>

</td>
<td width="50%" valign="top">

**Certificações**<br/>
<sub>Red Hat OpenShift Developer II (DO288) · 2024<br/>
Kubernetes: Orquestração de Ambientes Escaláveis (CKA) · 2023<br/>
Docker: Administração de Containers (DCA) · 2023</sub>

</td>
</tr>
</table>

---

## Trabalhe comigo pela JEN Tech

A **JEN Tech Solutions** é a minha consultoria de dados e tecnologia. Junto com meu sócio **Denisson**, mantenho um laboratório de dados e automação de onde saem os nossos projetos e produtos.

| Modelo | Indicado para |
|:--|:--|
| **Alocação** | Times que precisam de um especialista de dados dentro da operação. |
| **Projeto fechado** | Escopo definido: um portal de BI, um Data Warehouse, uma migração. |
| **Sustentação** | Ambientes em produção que precisam de evolução, monitoramento e suporte contínuo. |

**Como eu trabalho:** ouço a dor e quem vai usar a informação → alinho regras e fontes com a área antes da ferramenta → entrego por etapas curtas, com acompanhamento direto.

<div align="center">

<br/>

<a href="mailto:joaoevangelista@jentech.com.br"><img src="https://img.shields.io/badge/Falar_com_o_João-0E1B2C?style=for-the-badge&logo=maildotru&logoColor=3FD1A0" alt="Falar com o João"/></a>
<a href="https://www.linkedin.com/in/jo%C3%A3o-evangelista-8a6409392"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>

<br/><br/>

<img src="./assets/footer.svg" width="100%" alt="JEN Tech Solutions · dados que funcionam, se sustentam e geram valor"/>

</div>
