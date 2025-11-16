# ☁️ Nimbus - Sistema de Coleta de Dados de Estações Meteorológicas

# 1 - Criação das Tasks

---

# 2 - Criação de Branches

| Branch       | Descrição                                                                                                                                |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **main**     | Contém a versão **estável** do produto, pronta para deploy em produção. Somente merges aprovados e testados são realizados nesta branch. |
| **dev**      | Branch de **desenvolvimento ativo**. É a base para criação de novas features e correções. Pode conter código instável.                   |
| **homolog**  | Branch destinada à **homologação e testes integrados** antes de o código seguir para produção. Recebe merges da `dev`.                   |
| **feature/** | Branches criadas a partir da `dev` para desenvolvimento de novas funcionalidades ou correções específicas.                               |

---

## 2.1 - Responsabilidade do Desenvolvedor

Durante o desenvolvimento, o responsável pela branch deve:

* Garantir que o código esteja funcional e testado localmente antes do push.
* Resolver conflitos e falhas de build ou testes.
* Realizar commits seguindo o padrão definido.
* Abrir um Pull Request para revisão antes do merge.

---

## 2.2 - Criação de Feature Branches

A criação de uma **feature branch** ocorre sempre a partir da branch `dev`.
O nome da branch deve seguir o padrão:

```
feat/NIMB-<número>-<descrição-em-kebab-case>
```

### Exemplo:

```
feat/NIMB-45-ajuste-layout-dashboard
```

Essa convenção garante rastreabilidade direta entre o código e o item correspondente no board de tarefas (ex: Jira, GitHub Issues).

---

## 2.3 - Branches de Correção (Fix)

Para correções, o padrão utilizado é semelhante, alterando o prefixo para `fix`:

```
fix/NIMB-<número>-<descrição-em-kebab-case>
```

### Exemplo:

```
fix/NIMB-12-corrigir-validacao-login
```

Essas branches também são criadas a partir da `dev`, e após os testes, seguem o fluxo normal de merge (dev → homolog → main).

---

## 2.4 - Fluxo de Integração Entre Branches

O fluxo padrão de integração entre as branches segue esta ordem:

```
(feature → dev) → homolog → main
```

### Explicação do fluxo:

1. **Feature → Dev**:
   Ao concluir o desenvolvimento de uma feature ou correção, o desenvolvedor abre um Pull Request para a `dev`.
   Após revisão e aprovação, o código é integrado.

2. **Dev → Homolog**:
   Periodicamente, o código estável da `dev` é enviado para a `homolog`, onde são realizados testes integrados e de aceitação.

3. **Homolog → Main**:
   Após a validação final, o código é promovido para a `main`, tornando-se a versão oficial de produção.

---

# 3 - Criação de Commits

Os padrões de commits a seguir devem ser aplicados durante o desenvolvimento ou correção de partes do sistema, **sempre fazendo referência à task ou demanda** do projeto.

O commit deve indicar claramente **o tipo de alteração**, **as tasks relacionadas** e **a descrição da entrega**, seguindo o formato abaixo.

---

## 3.1 - Padrão de Commits

```
<tipo> (<id_demanda1>, <id_demanda2>, ... <id_demandaN>): <descrição da entrega feita no commit>
```

**Exemplo:**

```
feat (AB-1243, AB-56): Implementação dos repositórios usados nas operações com as tabelas de variações climáticas
```

---

## 3.2 - Tipos de Commit

| Tipo         | Quando utilizar                                                                                                       | Exemplo                                                                                                             |
| ------------ | --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **feat**     | Quando há adição de um novo recurso ou funcionalidade no código                                                       | `feat (AB-1243, AB-56): Implementação dos repositórios usados nas operações com as tabelas de variações climáticas` |
| **fix**      | Quando há correção de um bug no código                                                                                | `fix (#45): Correção do componente de seleção de município`                                                         |
| **docs**     | Quando há atualização na documentação do projeto                                                                      | `docs (#45): Inclusão de diagrama de modelo de BD para a aplicação`                                                 |
| **style**    | Quando há mudanças de formatação que não afetam a lógica do código (indentção, espaçamento, nomes de variáveis, etc.) | `style (AB-1243, AB-56): Ajuste de nomes de variáveis para o padrão camelCase`                                      |
| **refactor** | Quando o código é refatorado sem alterar a funcionalidade                                                             | `refactor (#32): Reorganização das classes de serviço para melhorar a legibilidade`                                 |
| **test**     | Quando há adição ou modificação de testes automatizados                                                               | `test (AB-120): Adição de testes unitários para o módulo de autenticação`                                           |
| **chore**    | Quando há mudanças menores, rotineiras ou de configuração, que não impactam diretamente o código de produção          | `chore (#50): Atualização das dependências do projeto`                                                              |

---

# 4 - Criação de Pull Request

O Pull Request (PR) é uma etapa essencial do fluxo de desenvolvimento colaborativo, permitindo que o código desenvolvido em uma branch seja revisado e integrado ao repositório principal.
Este processo garante **qualidade**, **padronização** e **controle de alterações** dentro do projeto.

---

## 4.1 - Padrão de Título do Pull Request

O título do Pull Request deve seguir o formato:

```
<tipo>/<id_task> <Descrição>
```

**Exemplo:**

```
feat/AB-123: Criação do componente de gráfico de temperatura
```

> O campo `<tipo>` deve corresponder ao tipo do commit (*feat*, *fix*, *docs*, *refactor*, *test*, *chore*, etc.).
> O `<id_task>` faz referência à task no gerenciador de demandas.
> A `<descrição>` deve ser breve, clara e indicar a entrega principal realizada.

---

## 4.2 - Estrutura do Corpo do Pull Request

O corpo do PR deve seguir o modelo padronizado abaixo:

```markdown
### FROMZERO Task
**Link:** ---

### What was done?
-

### Why was it done?
-

### How to validate?
1.  

---

### Checklist
- [x] My branch is synchronized with the latest `main` branch via merge.
- [x] My code follows the standards defined in `README.md`.
- [x] I have run tests locally and they have passed.
- [x] I have confirmed that these changes do not introduce any unexpected breaking changes.
```

---

# 5 - Testes

---

# 6 - Processo de Finalização de Task

O processo de finalização de uma task garante que todas as etapas de desenvolvimento, revisão e validação sejam executadas de forma organizada e padronizada.

Seguir este fluxo assegura qualidade no código, rastreabilidade no Jira e integração fluida entre desenvolvedores e a equipe de qualidade (Q/A).

1. ****Finalização do Desenvolvimento:****

   Assim que o desenvolvedor concluir o desenvolvimento da task, ele deve realizar os commits finais seguindo o padrão definido e criar o ****Pull Request (PR)**** conforme as instruções do tópico 4.

2. ****Abertura do Pull Request:****

   O PR deve estar devidamente preenchido com o ****título****, ****descrição detalhada**** e ****checklist**** completo, garantindo que o código esteja atualizado com a branch `main` e que todos os testes tenham sido executados localmente.

3. ****Atualização no Jira:****

   Após abrir o PR, o desenvolvedor deve ****acessar o Jira**** e ****mover a task para o status de “Análise”****, indicando que a entrega está pronta para revisão.

4. ****Validação pela Equipe de Q/A:****

   O responsável pela ****Qualidade (Q/A)**** analisará o Pull Request e executará os testes necessários para garantir que a entrega atende aos requisitos definidos.

5. ****Aprovação e Finalização:****

   Caso tudo esteja conforme o esperado, o ****Q/A aprovará o PR no repositório**** e ****alterará o status da task para “Finalizado” no Jira****.

   Se houver inconsistências, a task retornará para o desenvolvedor com observações de correção.

---

# 7 - Ambiente de desenvolvimento

---

# 8 - Rotas
## 8.1 - Documentação da API

Toda a documentação oficial das rotas da API está disponível através do Swagger, acessível localmente durante o desenvolvimento.

### Como acessar o Swagger

Com o backend rodando, abra o navegador e acesse:

```
http://localhost:3001/docs/
```

Essa interface permite:

* Visualizar todas as rotas disponíveis da API
* Ver os métodos suportados (GET, POST, PUT, DELETE, etc.)
* Conferir os parâmetros de entrada e saída
* Enviar requisições de teste diretamente pelo navegador
* Ver exemplos automáticos de payloads
* Consultar descrições detalhadas de cada endpoint

---

## 8.2 - Atualização da Documentação

Sempre que uma nova rota for criada ou modificada, certifique-se de atualizar a documentação do Swagger no backend, garantindo que:

* Os modelos estejam corretos
* Os parâmetros estejam documentados
* Os retornos incluam todos os campos esperados
* As descrições estejam claras e completas

Manter essa documentação atualizada é essencial para que o frontend, o Q/A e outros desenvolvedores possam trabalhar de forma eficiente.

---

# 9- backlog

## 9.1 - Lista Prioritária de User Stories

A tabela abaixo apresenta o backlog inicial do projeto, organizado por ranking, prioridade, descrição da user story, estimativa em pontos e sprint prevista.

| Ranking | Prioridade | User Story                                                                                                                                                                                         | Estimativa | Sprint |
| :-----: | :--------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------: | :----: |
|    1    | 🔴 Alta    | Como Desenvolvedor, quero projetar e implementar um banco de dados (relacional/não-relacional) otimizado para receber e armazenar grandes volumes de IoT.                                          |      5     |    1   |
|    2    | 🔴 Alta    | Como Administrador, quero cadastrar e gerenciar as estações meteorológicas, definindo sua localização (ex. Fatec) e sensores associados.                                                           |      8     |    1   |
|    3    | 🔴 Alta    | Como Administrador, quero criar regras de alerta baseadas em limites dos parâmetros (ex: velocidade do vento > 60km/h) para identificar condições de risco.                                        |      8     |    1   |
|    4    | 🔴 Alta    | Como Administrador, quero um sistema de controle de acesso com pelo menos dois níveis (administrador e público) para gerenciar as funcionalidades.                                                 |      5     |    1   |
|    5    | 🔴 Alta    | Como Desenvolvedor, quero documentar a API de recepção de dados para facilitar a integração de futuras estações ou sistemas.                                                                       |      8     |    1   |
|    6    | 🔴 Alta    | Como Sistema, quero ter um serviço para recepcionar, processar e armazenar os dados de sensores (vento, chuva, umidade, temperatura, pressão) enviados pelas estações.                             |     13     |    2   |
|    7    | 🔴 Alta    | Como Desenvolvedor, quero configurar um pipeline de Integração Contínua (CI) para automatizar a compilação (build) e a execução dos testes a cada nova alteração no código.                        |      8     |    2   |
|    8    | 🔴 Alta    | Como Desenvolvedor, quero configurar um pipeline de Entrega Contínua (CD) para automatizar o deploy da aplicação em um ambiente (ex: desenvolvimento) após a Integração Contínua ser bem-sucedida. |      8     |    2   |
|    9    | 🔴 Alta    | Como Usuário, quero acessar um dashboard principal que exiba em tempo real as medições mais recentes de cada estação meteorológica.                                                                |      8     |    2   |
|    10   | 🔴 Alta    | Como Usuário, quero visualizar um painel interativo (dashboard) com gráficos e estatísticas históricas dos dados coletados, permitindo filtrar por período e estação.                              |      8     |    2   |
|    11   | 🔴 Alta    | Como Desenvolvedor, quero desenvolver o Datalogger para coletar os dados dos sensores e transmiti-los para o servidor.                                                                             |     13     |    3   |
|    12   | 🔴 Alta    | Como Sistema, quero gerar notificações automáticas quando os dados recebidos de uma estação ultrapassarem os limites de alerta definidos.                                                          |      5     |    3   |
|    13   | 🟠 Média   | Como Usuário, quero a capacidade de gerar pelo menos 3 relatórios distintos (ex: consolidados diários, picos de chuva) para análises aprofundadas.                                                 |      8     |    3   |
|    14   | 🟠 Média   | Como Usuário, quero uma área educativa no portal que explique de forma simples o que cada parâmetro meteorológico significa.                                                                       |      5     |    3   |
|    15   | 🟡 Baixa   | Como Usuário, quero que o sistema tenha uma interface responsiva (UX), que se adapte bem a diferentes tamanhos de tela, como celulares e computadores.                                             |      5     |    3   |

