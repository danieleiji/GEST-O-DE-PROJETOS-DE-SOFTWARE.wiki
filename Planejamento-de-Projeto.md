## Backlog de Produto 
---

**1. Histórias de Usuário Principais:**

| ID | Descrição da História                                                                                                              | Funcionalidade Principal          | Ator Principal     |
| :-- | :--------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------- | :----------------- |
| H1 | Como *novo usuário*, quero *me cadastrar* com meus dados básicos para *criar minha conta*.                                            | Cadastro de Usuário             | Usuário            |
| H2 | Como *usuário cadastrado*, quero *fazer login* para *acessar meu perfil e funcionalidades*.                                          | Login de Usuário                | Usuário            |
| H3 | Como *usuário*, quero *inserir/atualizar meus dados* (pessoais, saúde, objetivos, preferências) para *gerar um plano adequado*.      | Inserir/Atualizar Dados Pessoais | Usuário            |
| H4 | Como *usuário*, quero *solicitar a geração de um plano* de dieta e exercícios pela IA com base *nos meus dados*.                     | Gerar Plano Personalizado (IA)  | Usuário            |
| H5 | Como *profissional da saúde*, quero *revisar os planos gerados pela IA* para *garantir segurança e adequação*.                      | Validar Plano Personalizado     | Profissional Saúde |
| H6 | Como *usuário*, quero *visualizar meu plano personalizado e validado* de forma clara para *poder segui-lo*.                           | Visualizar Plano Aprovado       | Usuário            |
| H7 | Como *usuário*, quero *registrar meu progresso* para *acompanhar minha evolução e permitir ajustes*.                                | Registrar Progresso             | Usuário            |
| H8 | Como *usuário*, quero que *meu plano seja ajustado* com base no *meu progresso* para *otimizar meus resultados*.                     | Ajustar Plano (IA)              | Usuário            |

**2. Priorização Inicial do Backlog:**

| ID | Funcionalidade Principal          | Prioridade  |
| :-- | :-------------------------------- | :---------- |
| H1 | Cadastro de Usuário             | **Muito Alta** |
| H2 | Login de Usuário                | **Muito Alta** |
| H3 | Inserir/Atualizar Dados Pessoais | **Muito Alta** |
| H4 | Gerar Plano Personalizado (IA)  | **Muito Alta** |
| H6 | Visualizar Plano Aprovado       | **Muito Alta** |
| H5 | Validar Plano Personalizado     | **Alta**      |
| H7 | Registrar Progresso             | **Alta**      |
| H8 | Ajustar Plano (IA)              | **Média**     |

**3. Critérios de Aceite Essenciais (Exemplos):**

*   **H1 (Cadastro):** Usuário consegue criar conta com dados válidos (nome, email, senha segura); recebe confirmação ou erro específico.
*   **H2 (Login):** Usuário entra no app com credenciais corretas; recebe erro se inválidas.
*   **H3 (Dados Pessoais):** Usuário insere/atualiza dados (peso, altura, objetivos, etc.); dados são salvos no perfil.
*   **H4 (Gerar Plano IA):** Sistema envia dados do usuário à IA e recebe sugestão de plano; plano fica "Pendente de Validação". Resposta rápida (ideal <10s).
*   **H5 (Validar Plano):** Profissional da saúde revisa plano, podendo Aprovar (libera ao usuário) ou Rejeitar (com feedback).
*   **H6 (Visualizar Plano):** Usuário visualiza claramente o plano de dieta e treino aprovado no app.

---

---
## Complexidade de Casos de Uso
**1. Ponderação dos Atores (UAW - Unadjusted Actor Weight)**

| Tipo      | Ator                  | Complexidade | Peso | Qtd | Subtotal |
| :-------- | :-------------------- | :----------- | :--- | :-- | :------- |
| Simples   | Chat GPT (API)        | Simples      | 1    | 1   | 1        |
| Médio     | -                     | Médio        | 2    | 0   | 0        |
| Complexo  | Usuário Final (GUI)   | Complexo     | 3    | 1   | 3        |
| Complexo  | Profissional Saúde (GUI)| Complexo     | 3    | 1   | 3        |
|           |                       |              |      | **Total UAW:** | **7**    |

**2. Ponderação dos Casos de Uso (UUCW - Unadjusted Use Case Weight)**

| ID    | Caso de Uso                           | Complexidade Estimada | Peso | Qtd | Subtotal |
| :---- | :------------------------------------ | :-------------------- | :--- | :-- | :------- |
| UC-02 | Realizar Login                        | Simples               | 5    | 1   | 5        |
| UC-01 | Cadastrar Login                       | Médio                 | 10   | 1   | 10       |
| UC-03 | Enviar dados pessoais                 | Médio                 | 10   | 1   | 10       |
| UC-04 | Criação do planejamento personalizado | Médio                 | 10   | 1   | 10       |
| UC-05 | Validação do planejamento personalizado | Médio                 | 10   | 1   | 10       |
|       | -                                     | Complexo              | 15   | 0   | 0        |
|       |                                       |                       |      | **Total UUCW:** | **45**   |

**3. Cálculo dos Pontos por Casos de Uso Não Ajustados (UUCP)**

| Componente | Valor |
| :--------- | :---- |
| UAW        | 7     |
| UUCW       | 45    |
| **UUCP (UAW + UUCW)** | **52** |

**Resultado:**

A complexidade funcional não ajustada estimada para o projeto FitAI é **52 UUCP**.


---
---
## Prazo e Custos do Projeto
**Estimativa de Esforço, Prazo e Custos - FitAI (Baseado em UCP)**

| Item                 | Detalhe / Fórmula         | Valor            | Unidade         |
| :------------------- | :------------------------ | :--------------- | :-------------- |
| UUCP                 | (Calculado Anteriormente) | 52               | Pontos          |
| Fator de Ajuste (C)  | (Fornecido)               | 1                | -               |
| **AUCP**             | UUCP * C                  | **52**           | **Pontos**      |
| Taxa Esforço (PUC)   | (Fornecido)               | 20               | horas/AUCP      |
| **Esforço Total**    | AUCP * PUC                | **1040**         | **horas**       |
| Jornada Diária       | (Fornecido)               | 8                | horas/dia       |
| **Prazo Estimado**   | Esforço / Jornada         | **130**          | **dias úteis**  |
| Custo por Hora       | (Fornecido)               | R$ 70,00         | R$/hora         |
| **Custo Estimado**   | Esforço * Custo por Hora  | **R$ 72.800,00** | **R$**          |

**Resumo:**

*   **Esforço Estimado:** 1040 horas
*   **Prazo Estimado:** 130 dias úteis
*   **Custo Estimado:** R$ 72.800,00



**Quadro Kanban:**


| Sprint Backlog / A Fazer (To Do)                      | Em Andamento (In Progress)                     | Revisão / Teste (Review/QA)              | Concluído (Done)                  |
| :---------------------------------------------------- | :--------------------------------------------- | :--------------------------------------- | :-------------------------------- |
| `[H3-T2]` Frontend - Meus Dados                       | `[H3-T4]` Backend - Persistir Dados            | `[H3-T1]` UI - Meus Dados                | `[SYS-T2]` DB - Estrutura Plano   |
| `[H3-T6]` Integração - Meus Dados                     | `[H4-T2]` Frontend - Acionar Geração           | `[H3-T3]` API - Salvar Dados Perfil    | `[H4-T1]` UI - Botão Gerar Plano  |
| `[H4-T4]` **[RISCO T1/P2]** Backend - Enviar Dados IA   | `[H4-T3]` **[RISCO T1/P2]** Backend - Conexão IA | `[H4-T7]` Frontend - Feedback Visual     |                                   |
| `[H4-T5]` Backend - Tratar Resposta IA (inicial)      |                                                | `[H3-T5]` Testes - Dados Perfil          |                                   |
| `[H4-T6]` API - Disparar Geração                      |                                                |                                          |                                   |
| `[H4-T8]` Backend - Logging IA                        |                                                |                                          |                                   |
|                                                       |                                                |                                          |                                   |
|                                                       | *(WIP Limit: 3)*                               | *(WIP Limit: 4)*                         |                                   |