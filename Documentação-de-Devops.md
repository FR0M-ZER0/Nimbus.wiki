# ☁️ Nimbus - Sistema de Coleta de Dados de Estações Meteorológicas

# 🚀 Documentação de DevOps

# 1 - Ciclo de DevOps da Equipe
<img width="1143" height="629" alt="image" src="https://github.com/user-attachments/assets/f4526e2b-5a51-4382-a3a3-b69b56b6e703" />

---

# 2 - Ferramentas Utilizadas

## 2.1 Tabela de Ferramentas
Área de DevOps | Ferramenta
--- | ---
Teste de Integração | Supertest.js
Teste de Integração | Docker Compose
---

# 3 - Processo de cada membro da equipe

## 3.1 - Integração Contínua  
Responsável atual: João Suzuki  
*(Descrição do processo realizado pelo responsável)*

---

## 3.2 - Testes de Integração  
### Introdução
O objetivo desde documento é e descrever o processo de implementação dos testes de integração no projeto Nimbus, assim como em futuros projetos da equipe FR0M-ZER0 caso necessário, desde o porquê testes de integração, qual a estrutura a ser utilizada, e como as práticas serão aplicadas. Os testes de integração tem como objetivo assegurar o funcionamento correto do sistema como um todo, garantindo que diferentes componentes, sejam eles módulos internos ou serviços externos, interajam entre si de maneira consistente e adaptadas a cenários reais e complexos.
### Porquê Testes de Integração
Devido a complexidade crescente do sistema, e a necessidade de garantir que as funcionalidades implementadas funcionem corretamente em conjunto, foi adotada a estratégia de testes de integração para complementar os testes unitários. Diferente dos testes unitários, que validam funções isoladamente, os testes de integração buscam validar o fluxo completo de execução, detectar falhas de comunicação entre componentes internos e/ou externos, e garantir a compatibilidade e o comportamento esperado entre camadas e serviços. Além disso, os testes de integração são essenciais para evitar falhas e erros críticos ao realizar merges para as branches dev e main.
### Processo de Planejamento/Execução
Etapas
1. Planejamento:
* Reunião para identificar quais tasks precisarão de testes de integração
2. Criação das subtasks:
* Para cada task que exige integração, cria-se uma subtask com cenários de teste, provisionamento do ambiente isolado e scripts de execução.
* A subtask é de prioridade elevada e deve ser concluída antes do PR da feature.
3. Desenvolvimento & Pull Request
* Ao submeter o PR, a pipeline executa automaticamente os scripts de integração.
* É permitido rodar os scripts manualmente em ambiente isolado antes do PR, se necessário.
4. Validação e correção
* Se os testes passarem, o PR segue para revisão/merge conforme a política do repositório.
* Se falharem, o PR fica bloqueado até correção.
* O dono da branch corrige o problema e submete novo PR.
* A pipeline reexecuta os testes automaticamente no novo PR.
### Estrutura da Implementação
A estrutura dos testes de integração é organizada dentro do diretório tests/, em arquivos específicos para integração, separados dos testes unitários.
* Será criado um Ambiente Isolado de Testes, permitindo que os testes interajam com serviços externos sem comprometer os dados reais.
* Após a execução de cada teste, os dados criados nesse ambiente são automaticamente
excluídos, garantindo um ambiente limpo para a próxima execução.
### Implementação dos Testes
Os testes de integração são desenvolvidos com foco em simular a execução real do sistema.
* Configuração Inicial: Criação do ambiente isolado e de dados mockados.
* Execução: Chamada da função ou endpoint real.
* Validação: Assertiva sobre o valor retornado. Verificação de persistência.
* Limpeza: Os dados criados são automaticamente excluídos.
### Execução dos Testes
Os testes podem ser executados automaticamente pela pipeline de CI/CD ou manualmente pelo desenvolvedor/testador.
Para rodar os testes manualmente, use o scrpt integration-tests.
### Cuidados e Boas Práticas
* Isolamento: Cada teste cria e limpa seus dados, garantindo independência.
* Automação Total: A pipeline executa todos os testes automaticamente em PRs.
* Cobertura Real: Os testes simulam interações reais entre serviços e banco.
* Validação de Fluxos: Verificações abrangem dados retornados e efeitos colaterais.
* Feedback Ágil: Em caso de falha, a desenvolvedor é notificado para correção imediata.
### Considerações Finais
A implementação de testes de integração no projeto Nimbus é essencial para validar o funcionamento completo das funcionalidades implementadas, principalmente em sistemas que dependem de comunicação entre múltiplos serviços e camadas. Essa abordagem garante maior confiança no produto entregue e previne falhas graves em ambientes de produção, promovendo um ciclo de desenvolvimento mais seguro, robusto e confiável. A estrutura adotada, baseada em automação, uso de ambientes isolados, e divisão clara de responsabilidades, proporciona uma base sólida para a escalabilidade da suíte de testes conforme o projeto evolui.

---

## 3.3 - Requirements Tracking  
Responsável atual: João Suzuki  

Utilizamos a ferramenta de gerenciamento de equipes ágil Jira juntamente com a integração do Github para realizar o rastreamento dos requisitos, das tasks, dos commits e das branches, de forma horizontal, sendo possível o rastreamento para trás ou para frente.

O fluxo de visualização ocorre por ver a User Story e nela estará o requisito que deu origem à ela e as tasks que foram originidas a partir dessa User Story. Ao visualizar a task, é possível ver os commits, as branches e o pull request que estão relacionados à esta task.

---

## 3.4 - Monitoramento  
Responsável atual:  
*(Descrição do processo realizado pelo responsável)*

---

## 3.5 - Testes Unitários  
Responsável atual: Avya Alex Cândido da Cunha  
*(Descrição do processo realizado pelo responsável)*

---

## 3.6 - Continuous Delivery (CD)  
Responsável atual: Davi Miguel Bento Marinho  
*(Descrição do processo realizado pelo responsável)*
