## Backlog de Produto 
---

**1. Histórias de Usuário Principais:**

| ID | Descrição da História                                                                                                              | Funcionalidade Principal          | Ator Principal     |
| :-- | :--------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------- | :----------------- |
| H1 | Como *novo usuário*, quero *me cadastrar* com meus dados básicos para *criar minha conta*.                                            | Cadastro de Usuário             | Usuário Final           |
| H2 | Como *usuário cadastrado*, quero *fazer login* para *acessar meu perfil e funcionalidades*.                                          | Login de Usuário                | Usuário Final            |
| H3 | Como *usuário*, quero *inserir/atualizar meus dados* (pessoais, saúde, objetivos, preferências) para *gerar um plano adequado*.      | Inserir/Atualizar Dados Pessoais | Usuário Final            |
| H4 | Como *usuário*, quero *solicitar a geração de um plano* de dieta e exercícios pela IA com base *nos meus dados*.                     | Gerar Plano Personalizado (IA)  | Usuário Final            |
| H5 | Como *profissional da saúde*, quero *revisar os planos gerados pela IA* para *garantir segurança e adequação*.                      | Validar Plano Personalizado     | Profissional Saúde |
| H6 | Como *usuário*, quero *visualizar meu plano personalizado e validado* de forma clara para *poder segui-lo*.                           | Visualizar Plano Aprovado       | Usuário Final            |
| H7 | Como *usuário*, quero *registrar meu progresso* para *acompanhar minha evolução e permitir ajustes*.                                | Registrar Progresso             | Usuário Final            |
| H8 | Como *usuário*, quero que *meu plano seja ajustado* com base no *meu progresso* para *otimizar meus resultados*.                     | Ajustar Plano (IA)              | Usuário Final            |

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

## Analise de risco
**Riscos Identificados:**

*   **Pessoas:** <br>
P1: Indisponibilidade dos profissionais da saúde para validação. <br>
P2: Falta de experiência da equipe com a API do ChatGPT ou desenvolvimento de API similar. <br>
P3: Baixa adesão/retenção de usuários ao aplicativo. <br>
*   **Projeto:** <br>
J1: Recursos financeiros insuficientes para completar o desenvolvimento/lançamento. <br>
J2: Alteração nas legislações/regulamentações sobre uso de IA na área da saúde. <br>
J3: Aumento não controlado do escopo (Scope Creep) durante o desenvolvimento. <br>
*   **Tecnologia:** <br>
T1: Indisponibilidade ou instabilidade da API do ChatGPT. <br>
T2: Incompatibilidade com ampla gama de dispositivos móveis (Android/iOS antigos ou específicos). <br>
T3: Sobrecarga do servidor devido a alto número de usuários ou requisições à IA. <br>



| Risco                                                              | Probabilidade | Impacto | Importância|
| :----------------------------------------------------------------- | :------------ | :------ | :------------------------- |
| Indisponibilidade dos profissionais da saúde para validação.        | Média         | Alta    | **Alta**                   |
| Falta de experiência da equipe com API ChatGPT ou similar.          | Média         | Média   | **Média**                  |
| Baixa adesão/retenção de usuários ao aplicativo.                   | Alta          | Alta    | **Alta**         |
| Recursos financeiros insuficientes para completar desenvolvimento. | Baixa         | Alta    | **Média**                   |
| Alteração nas legislações sobre uso de IA na saúde.               | Baixa         | Alta    | **Média**                  |
| Aumento não controlado do escopo (Scope Creep).                    | Alta          | Média   | **Alta**                   |
| Indisponibilidade ou instabilidade da API do ChatGPT.              | Média         | Alta    | **Alta**                   |
| Incompatibilidade com dispositivos móveis diversos/antigos.        | Média         | Média   | **Média**                  |
| Sobrecarga do servidor (alto tráfego ou requisições IA).           | Média         | Alta    | **Alta**                   |


### Ações de Mitigação e Contingência

### **Pessoas**

### **P1: Indisponibilidade dos profissionais da saúde para validação.**
- **Ação de mitigação**: Planejar com antecedência e contratar consultores ou profissionais externos para garantir a validação.
- **Ação de contingência**: Implementar validação automatizada dos planos de dieta até que os profissionais possam validar manualmente.

### **P2: Falta de experiência da equipe com a API do ChatGPT ou desenvolvimento de API similar.**
- **Ação de mitigação**: Oferecer treinamentos internos sobre a API do ChatGPT.
- **Ação de contingência**: Contratar consultoria especializada para auxiliar na integração da API.

### **P3: Baixa adesão/retenção de usuários ao aplicativo.**
- **Ação de mitigação**: Realizar pesquisas de usuário para entender necessidades e ajustar a interface e funcionalidades do app.
- **Ação de contingência**: Oferecer promoções ou incentivos para atrair e reter usuários.

---

### **Projeto**

### **J1: Recursos financeiros insuficientes para completar o desenvolvimento/lançamento.**
- **Ação de mitigação**: Revisar o orçamento e buscar parcerias ou investimentos externos.
- **Ação de contingência**: Reduzir o escopo inicial para lançar uma versão mais simples do aplicativo, mantendo as funcionalidades essenciais.

### **J2: Alteração nas legislações/regulamentações sobre uso de IA na área da saúde.**
- **Ação de mitigação**: Monitorar constantemente as regulamentações para garantir que o app esteja em conformidade.
- **Ação de contingência**: Ajustar rapidamente a funcionalidade do app para se adaptar às novas regulamentações.

### **J3: Aumento não controlado do escopo (Scope Creep) durante o desenvolvimento.**
- **Ação de mitigação**: Definir e documentar claramente o escopo do projeto desde o início.
- **Ação de contingência**: Reavaliar as novas funcionalidades propostas e ajustar o cronograma para garantir o cumprimento do escopo original.

---

### **Tecnologia**

### **T1: Indisponibilidade ou instabilidade da API do ChatGPT.**
- **Ação de mitigação**: Monitorar a API constantemente e ter uma solução de backup, como uma API alternativa.
- **Ação de contingência**: Utilizar uma solução de IA alternativa ou adaptar o app para funcionar sem a integração até que a API seja restaurada.

### **T2: Incompatibilidade com ampla gama de dispositivos móveis (Android/iOS antigos ou específicos).**
- **Ação de mitigação**: Testar o aplicativo em diversos dispositivos e otimizar o código para garantir compatibilidade.
- **Ação de contingência**: Lançar uma versão "lite" do aplicativo que funcione em dispositivos mais antigos.

### **T3: Sobrecarga do servidor devido a alto número de usuários ou requisições à IA.**
- **Ação de mitigação**: Implementar escalabilidade automática da infraestrutura para suportar picos de tráfego.
- **Ação de contingência**: Limitar o número de requisições por usuário até que o servidor esteja estabilizado.

**Quadro Kanban:**


| Sprint Backlog / A Fazer (To Do)                      | Em Andamento (In Progress)                     | Revisão / Teste (Review/QA)              | Concluído (Done)                  |
| :---------------------------------------------------- | :--------------------------------------------- | :--------------------------------------- | :-------------------------------- |
| Frontend - Meus Dados                       |Backend - Persistir Dados            |UI - Meus Dados                | DB - Estrutura Plano   |
| Integração - Meus Dados                     |Frontend - Acionar Geração           |API - Salvar Dados Perfil    |UI - Botão Gerar Plano  |
| Backend - Enviar Dados IA   | Backend - Conexão IA |Frontend - Feedback Visual     |                                   |
| Backend - Tratar Resposta IA (inicial)      |                                                | Testes - Dados Perfil          |                                   |
| API - Disparar Geração                      |                                                |                                          |                                   |
| Backend - Logging IA                        |                                                |                                          |                                   |
|                                                       |                                                |                                          |                                   |