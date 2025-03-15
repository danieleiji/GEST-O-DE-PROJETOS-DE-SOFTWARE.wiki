# 1 História do usuário
**História de Usuário 1:**

   Como um novo usuário, quero criar uma conta no FitAI fornecendo minhas informações (nome completo, CPF e e-mail), para que eu possa acessar os serviços personalizados de dieta e exercícios do aplicativo.

**Critérios de Aceitação:**

H1.  **Solicitação de Cadastro:**
    *   O aplicativo deve apresentar uma opção clara e visível para iniciar o processo de criação de conta (ex: botão "Cadastre-se").

H2.  **Formulário de Cadastro:**
    *   O aplicativo deve exibir um formulário solicitando as seguintes informações:
        *   Nome completo (campo de texto).
        *   CPF (campo de texto com validação de formato).
        *   E-mail (campo de texto com validação de formato).


H3.  **Validação dos Dados:**
    *   O aplicativo deve validar se todos os campos obrigatórios foram preenchidos.
    *   O aplicativo deve validar o formato do CPF (ex: 11 dígitos numéricos).
    *   O aplicativo deve validar o formato do e-mail (ex: presença de "@" e ".").

H4.  **Verificação de Login Existente:**
    *   Após o envio dos dados, o aplicativo deve verificar se já existe uma conta com o mesmo CPF ou e-mail.

H5.  **Criação da Conta:**
    *   Se não houver conta existente com os mesmos dados, o aplicativo deve criar a nova conta.


H6.  **Visualização do Status do Login:**
    *   O aplicativo deve fornecer um indicativo visual do status da criação do login (ex: barra de progresso, mensagem de "Processando...").
    * Após o sucesso, o aplicativo deve dar a opção do usuário prosseguir para a tela de "detalhamento do processo", caso contrario, deve permanecer na tela atual e indicar o erro.

## História de Usuário 2: Entrada de dados de peso, altura e objetivo

**Como um novo usuário**, quero inserir meu peso, altura e objetivo (como emagrecimento, ganho de massa muscular ou manutenção), para que o aplicativo possa fornecer recomendações personalizadas de dieta e treino com base nas minhas informações físicas e metas.

### Critérios de Aceitação:

- **H1. Tela de Inserção de Dados:** 
  - O aplicativo deve apresentar uma tela clara para que o usuário insira seus dados de peso, altura e objetivo.
  
- **H2. Campos de Dados:** 
  - O formulário deve ter os seguintes campos:
    - Peso (campo numérico).
    - Altura (campo numérico).
    - Objetivo (campo de seleção, com opções como "Emagrecimento", "Ganho de Massa Muscular", "Manutenção").
  
- **H3. Validação de Dados:** 
  - O aplicativo deve validar se os campos de peso e altura são preenchidos com números válidos (peso em quilos e altura em metros).
  - O aplicativo deve validar se o objetivo foi selecionado.

- **H4. Armazenamento dos Dados:** 
  - Após o preenchimento correto e a validação dos dados, o aplicativo deve armazenar as informações inseridas no perfil do usuário.

- **H5. Feedback ao Usuário:** 
  - O aplicativo deve exibir uma mensagem de sucesso, informando que os dados foram salvos com sucesso e que as recomendações de dieta e treino serão ajustadas com base nas informações fornecidas.

---

## História de Usuário 3: Geração dos planos de dieta

**Como um usuário registrado**, quero que o aplicativo gere um plano de dieta baseado nos dados inseridos (peso, altura, objetivo), para que eu tenha um acompanhamento personalizado para atingir minha meta.

### Critérios de Aceitação:

- **H1. Geração Automática de Plano:** 
  - O aplicativo deve gerar automaticamente um plano de dieta com base nas informações de peso, altura e objetivo fornecidas pelo usuário.

- **H2. Exibição do Plano:** 
  - O aplicativo deve apresentar o plano de dieta detalhado com as seguintes informações:
    - Quantidade de calorias diárias recomendadas.
    - Divisão entre os macronutrientes (proteínas, carboidratos e gorduras).
    - Exemplos de refeições para cada dia.

- **H3. Personalização do Plano:** 
  - O plano de dieta gerado deve ser ajustado com base no objetivo do usuário (ex: dieta de emagrecimento terá uma redução calórica, dieta de ganho de massa terá um aumento de calorias).

- **H4. Alteração Manual:** 
  - O usuário deve ter a opção de ajustar manualmente o plano de dieta, como trocar alimentos ou ajustar as porções, com base em preferências pessoais.

- **H5. Notificação de Conclusão:** 
  - O aplicativo deve notificar o usuário quando o plano de dieta estiver pronto e disponibilizar a opção de visualização.

---

## História de Usuário 4: Verificação de resultados pelo profissional de saúde

**Como um profissional de saúde**, quero acessar os dados do usuário, incluindo peso, altura, objetivo e progresso nas dietas e treinos, para monitorar e ajustar o plano de saúde do paciente conforme necessário.

### Critérios de Aceitação:

- **H1. Acesso ao Perfil do Paciente:** 
  - O aplicativo deve permitir que o profissional de saúde acesse os perfis dos usuários que estão sob seu acompanhamento.

- **H2. Visualização dos Dados:** 
  - O profissional de saúde deve visualizar os seguintes dados no perfil do paciente:
    - Peso, altura e objetivo do paciente.
    - Histórico de progresso de peso e medidas (caso o usuário tenha registrado regularmente).
    - Planos de dieta e exercícios gerados pelo aplicativo.
    - Ajustes feitos pelo paciente no plano de dieta ou treino.

- **H3. Análise de Resultados:** 
  - O profissional de saúde deve ser capaz de ver gráficos e comparações de dados para avaliar o progresso do paciente (ex: gráfico de evolução de peso, calorias ingeridas versus queimadas).

- **H4. Ajuste de Plano:** 
  - O profissional deve poder sugerir alterações no plano de dieta ou treino diretamente pelo aplicativo, que poderão ser visualizadas e aceitas pelo paciente.

- **H5. Notificação de Alterações:** 
  - O aplicativo deve notificar o paciente sempre que uma alteração no plano for sugerida ou realizada pelo profissional de saúde.





# 1.1 Modelo de Processo As Is
![{AE590B9B-AE38-4B3E-A3EC-39506E13DE89}](https://github.com/user-attachments/assets/4487b1bf-ac31-433e-8317-fb4d91475356)
![{1E7ABC85-EE87-41B8-9050-29DA3D157A1E}](https://github.com/user-attachments/assets/cc59dc2f-832d-4c8a-bdd1-d60919ab6ba5)


# 1.2 Modelo de Processo To Be
![{F2F9D8BA-8735-4693-B254-D20ED5BDF220}](https://github.com/user-attachments/assets/0ade8229-2e35-4654-abb2-2339153f52eb)

# 1.3 Diagrama de Casos de uso
![Diagramacaso drawio](https://github.com/user-attachments/assets/cf05a1d0-a4c6-4741-ac8e-ba219a38dd39)
