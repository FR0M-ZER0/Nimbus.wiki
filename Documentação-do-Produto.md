# ☁️ Nimbus - Sistema de Coleta de Dados de Estações Meteorológicas

## 📌 1. Visão Geral do Produto

O Nimbus é um sistema completo de coleta, tratamento e exibição de dados meteorológicos provenientes de estações físicas equipadas com sensores de vento, chuva, temperatura, umidade, pressão atmosférica, etc... Seu objetivo principal é fornecer monitoramento ambiental em tempo real, permitir análises históricas por meio de dashboards, criação de alertas customizados e promover conscientização sobre desastres naturais.

Além do monitoramento, o projeto também possui caráter educacional: as informações meteorológicas são explicadas matematicamente no portal, auxiliando alunos e interessados a compreenderem como esses dados impactam o meio ambiente.

---

## 🏗️ 2. Arquitetura do Sistema (Simplificada)

![Arquitetura do Sistema](https://github.com/FR0M-ZER0/Nimbus/blob/740678d8d59ec797b1b5445869ab1d431fa753a5/docs/Arquitetura.jpg)

A arquitetura geral conta com os seguintes componentes:

* Módulo de coleta de dados (Datalogger)

* API de recepção e processamento

* Banco de dados para persistência

* Portal Web para visualização

* Serviço de notificações/alertas

*Inserir diagrama quando disponível*

---

## ✅ 3. Requisitos

### Requisitos Funcionais

* Coleta periódica de dados meteorológicos

* Cadastro e gerenciamento de estações meteorológicas

* Exibição de dashboards em tempo real

* Histórico de dados com filtros por período e estação

* Sistema de alertas para valores críticos

* Área educativa com explicações sobre parâmetros

* Relatórios customizáveis

### Requisitos Não Funcionais

* Responsividade (desktop e mobile)

* Segurança de acesso com níveis de permissão

* Disponibilidade e escalabilidade para múltiplas estações

* Integridade e consistência de dados

* Performance adequada para gráficos e consultas

---

## 👤 4. Como o usuário utilizará o sistema

### Administrador

O administrador terá acesso às seguintes funcionalidades:

* Cadastro/edição de estações meteorológicas

* Configuração de sensores

* Definição de limites de alerta

* Acompanhamento de alertas gerados

* Gerenciamento de usuários e permissões

### Visualizador Público

O usuário visualizador poderá:

* Acessar o dashboard principal com dados em tempo real

* Navegar por gráficos e histórico de medições

* Gerar relatórios pré-definidos

* Acessar explicações educativas sobre parâmetros meteorológicos

O acesso será feito por meio do portal web, utilizando interface intuitiva e organizada.

---

## 🧠 5. O que é este serviço/aplicação? Qual problema de negócio ele resolve?

O Nimbus busca solucionar dois principais problemas:

### ✅ Monitoramento Ambiental

Muitos municípios possuem dificuldade em monitorar condições climáticas locais, dificultando a previsão de eventos extremos como:

* Ventos fortes

* Enxurradas

* Tempestades súbitas

* Acúmulo de chuva

Ao monitorar indicadores críticos, gestores podem tomar decisões preventivas.

### 🎓 Educação e Conscientização

O sistema contribui no ensino de alunos do ensino médio e técnico, proporcionando:

* Aprendizagem baseada em problemas

* Visualização de dados reais

* Compreensão de fórmulas meteorológicas

Ele ainda demonstra, na prática, a importância da ciência de dados aplicada ao meio ambiente.