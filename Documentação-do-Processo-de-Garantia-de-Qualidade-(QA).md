# 🛡️ Processo de Garantia de Qualidade (QA)

Este documento descreve o fluxo de **Integração Contínua e Inspeção de Código** implementado no projeto **Nimbus**. Utilizamos ferramentas automatizadas para garantir que apenas código seguro, limpo e manutenível chegue à produção.

---

## 🛠️ Ferramentas Utilizadas

* **GitHub Actions:** Orquestrador de CI (Continuous Integration).
* **SonarQube Cloud:** Ferramenta de Análise Estática (SAST) para qualidade e segurança.

---

## 🔄 O Fluxo de Trabalho (Workflow)

O processo de verificação é **totalmente automatizado**. Abaixo, o ciclo de vida de uma atualização de código:

1.  **Desenvolvimento:** O desenvolvedor realiza alterações locais (VS Code).
2.  **Push:** O código é enviado para o repositório remoto (`git push origin main`).
3.  **Gatilho (Trigger):** O GitHub Actions detecta a mudança e inicia o pipeline.
4.  **Análise:** O SonarQube Cloud escaneia o código em busca de:
    * 🐛 **Bugs:** Erros de lógica que podem quebrar a aplicação.
    * 🔓 **Vulnerabilidades:** Falhas de segurança.
    * 💩 **Code Smells:** Código confuso ou difícil de manter.
5.  **Quality Gate:** O sistema aprova ("Passed") ou reprova a entrega baseando-se em métricas pré-definidas.

---

## 🚀 Como Executar a Análise (Tutorial)

Como o processo é integrado ao Git, não é necessário rodar comandos manuais de análise. Siga os passos:

### Passo 1: Codar e Comitar

Faça suas alterações no código e realize o commit normalmente.

```bash
git add .
git commit -m "feat: nova funcionalidade de login"
```

### Passo 2: Enviar para a Branch Principal

Ao fazer o push para a branch monitorada (ex: `main`), a análise começa automaticamente.

```bash
git push origin main
```

### Passo 3: Acompanhar o Resultado

Você pode verificar o status da análise de duas formas:

1.  **No GitHub:** Vá na aba **Actions** do repositório. Se a bolinha estiver verde (✅), o pipeline rodou com sucesso.
2.  **No SonarQube:** Acesse o dashboard do projeto para ver detalhes profundos (cobertura, duplicidade, etc).

---

## 📊 Entendendo as Métricas

O SonarQube utiliza um **Quality Gate** (Portão de Qualidade). Para o código ser aceito, ele deve atender aos critérios abaixo:

| Métrica | Significado | Objetivo |
| :--- | :--- | :--- |
| **Reliability** | Confiabilidade do sistema (Bugs). | **A** (0 Bugs Críticos) |
| **Security** | Segurança contra ataques. | **A** (0 Vulnerabilidades) |
| **Maintainability** | Facilidade de manutenção (Dívida Técnica). | **A** (Baixo % de Code Smells) |
| **Duplications** | Trechos de código repetidos. | Manter abaixo de 3% |

---

## 📉 Evolução e Impacto no Projeto

A implementação deste processo trouxe ganhos imediatos na saúde do código do Nimbus.

> **Conquista Recente:**
> Através da análise estática, identificamos e removemos **~28.000 linhas de código desnecessário** e resolvemos mais de **9.000 issues** que estavam ocultas no repositório. Isso reduziu drasticamente nossa Dívida Técnica.

---