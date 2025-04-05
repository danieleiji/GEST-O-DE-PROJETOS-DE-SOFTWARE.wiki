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