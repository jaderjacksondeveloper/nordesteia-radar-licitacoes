# NordesteIA — Radar de Risco e Oportunidades em Licitações Públicas

Plataforma para ingestão, análise e visualização estratégica de licitações e contratos públicos, com foco em identificar oportunidades de negócio e sinais de risco em publicações oficiais.

## Visão geral

O **NordesteIA** foi concebido para apoiar a leitura estratégica de editais e contratações públicas, organizando dados, aplicando regras de negócio e apresentando indicadores que ajudem na tomada de decisão.

A proposta do projeto é transformar um grande volume de publicações em informação estruturada, priorizada e visualmente acessível, permitindo identificar com mais rapidez quais oportunidades merecem atenção e quais cenários apresentam maior risco.

## Problema que o projeto resolve

Empresas e profissionais frequentemente enfrentam dificuldade para acompanhar o alto volume de publicações e interpretar, em tempo hábil, quais editais e contratações têm maior potencial de oportunidade ou exigem maior cautela.

O Radar de Licitações busca reduzir esse esforço por meio de tecnologia, regras de negócio e análise orientada à decisão.

## Stack utilizada

- **Backend:** Java 21, Spring Boot
- **Frontend:** Angular
- **Banco de dados:** PostgreSQL
- **Versionamento de banco:** Flyway
- **Documentação de APIs:** Swagger / OpenAPI
- **Infraestrutura:** Docker

## Principais funcionalidades

- Ingestão de publicações
- Processamento de dados com regras de negócio
- Geração de score de risco
- Geração de score de oportunidade
- Dashboard administrativo
- Filtros por origem, cidade, nível e termos de busca
- APIs REST documentadas
- Visualização de dados para apoio à tomada de decisão

## Arquitetura resumida

A solução foi estruturada em camadas para separar responsabilidades e facilitar evolução:

- **Frontend Angular** para visualização de dashboards, filtros e interação do usuário
- **Backend Spring Boot** para regras de negócio, persistência, autenticação e APIs
- **PostgreSQL** para armazenamento estruturado das informações
- **Flyway** para migrations e versionamento do banco

## Diferenciais do projeto

- Combina análise técnica com visão de negócio
- Organiza dados públicos em informação estratégica
- Utiliza regras de pontuação para priorização de oportunidades
- Possui abordagem orientada a produto, com foco em clareza e utilidade prática

## Status do projeto

**MVP em evolução contínua**

## Roadmap

- Evolução dos dashboards
- Ampliação das fontes de ingestão
- Refinamento dos critérios de pontuação
- Melhoria contínua da experiência do usuário
- Expansão das consultas e filtros estratégicos

## Objetivo

Apoiar a análise estratégica de licitações públicas por meio de dados estruturados, regras de negócio e visualização inteligente.

## Autor

**Jader Jackson**  
Engenheiro de Software | Java | Spring Boot | Angular | PostgreSQL | APIs REST
