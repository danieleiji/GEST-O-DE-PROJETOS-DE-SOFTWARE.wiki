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

**2. Priorização Inicial do Backlog:**

| ID | Funcionalidade Principal          | Prioridade  |
| :-- | :-------------------------------- | :---------- |
| H1 | Cadastro de Usuário             | **Muito Alta** |
| H2 | Login de Usuário                | **Muito Alta** |
| H3 | Inserir/Atualizar Dados Pessoais | **Muito Alta** |
| H4 | Gerar Plano Personalizado (IA)  | **Muito Alta** |
| H6 | Visualizar Plano Aprovado       | **Muito Alta** |
| H5 | Validar Plano Personalizado     | **Alta**      |
| H6 | Visualizar Plano Personalizado     | **Alta**      |

**3. Critérios de Aceite Essenciais (Exemplos):**
*  **H1 (Cadastro):** 
<br> **Cenário: Cadastro com dados válidos**
<br> Dado que sou um novo usuário
<br> Quando preencho o formulário com nome, email e senha válidos
<br> E envio o formulário
<br> Então minha conta deve ser criada com sucesso
<br> E devo receber uma confirmação de cadastro
<br> **Cenário: Cadastro com dados inválidos**
<br> Dado que sou um novo usuário
<br> Quando preencho o formulário com dados inválidos ou incompletos
<br> E envio o formulário
<br> Então devo receber uma mensagem de erro específica

*   **H2 (Login):** 
<br> **Cenário: Login com credenciais válidas**
<br> Dado que sou um usuário cadastrado
<br> Quando informo meu email e senha corretamente
<br> E envio o formulário de login
<br> Então devo ser autenticado com sucesso
<br> E redirecionado para meu perfil
<br> **Cenário: Login com credenciais inválidas**
<br> Dado que sou um usuário cadastrado
<br> Quando informo email ou senha incorretos
<br> E envio o formulário de login
<br> Então devo receber uma mensagem de erro indicando falha na autenticação


*   **H3 (Dados Pessoais):**
<br> **Cenário: Inserir ou atualizar dados pessoais**
<br> Dado que estou logado no sistema
<br> Quando acesso a de bate-papo com o Chat
<br> E insiro ou atualizo informações como peso, altura, objetivos e preferências
<br> E envio as informações
<br> Então os dados devem ser processados pela IA para a geração do planejamento personalizado

*   **H4 (Gerar Plano IA):**
<br> **Cenário: Geração de plano personalizado**
<br> Dado que estou com meus dados pessoais atualizados
<br> Quando solicito a geração de plano
<br> Então o sistema deve enviar meus dados à IA
<br> E deve receber e exibir um plano sugerido
<br> E o status do plano deve ser "Pendente de Validação"
<br> E o tempo de resposta deve ser inferior a 10 segundos

*   **H5 (Validar Plano):**
<br> **Cenário: Profissional valida plano gerado**
<br> Dado que sou um profissional da saúde
<br> Quando acesso um plano gerado pela IA
<br> E reviso seu conteúdo
<br> Então devo poder aprovar o plano, liberando-o para o usuário
<br> Ou rejeitar o plano, fornecendo um feedback específico

*   **H6 (Visualizar Plano):**
<br> **Cenário: Visualizar plano aprovado**
<br> Dado que sou um usuário com plano aprovado
<br> Quando acesso a área de plano personalizado
<br> Então devo visualizar claramente as recomendações de dieta e treino aprovadas

