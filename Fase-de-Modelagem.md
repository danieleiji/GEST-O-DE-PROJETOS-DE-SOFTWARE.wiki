# 1 História do usuário
**História de Usuário:**

   Como um novo usuário, quero criar uma conta no FitAI fornecendo minhas informações (nome completo, CPF e e-mail), para que eu possa acessar os serviços personalizados de dieta e exercícios do aplicativo.

**Critérios de Aceitação:**

H1.  **Solicitação de Cadastro:**
    *   O aplicativo deve apresentar uma opção clara e visível para iniciar o processo de criação de conta (ex: botão "Cadastre-se").

H2.  **Formulário de Cadastro:**
    *   O aplicativo deve exibir um formulário solicitando as seguintes informações:
        *   Nome completo (campo de texto).
        *   CPF (campo de texto com validação de formato).
        *   E-mail (campo de texto com validação de formato).
   * Todos os campos devem ser marcados com um "*" para indicar que são obrigatórios.
   * O Botão "Criar Login" deve estar visível.

H3.  **Validação dos Dados:**
    *   O aplicativo deve validar se todos os campos obrigatórios foram preenchidos.
    *   O aplicativo deve validar o formato do CPF (ex: 11 dígitos numéricos).
    *   O aplicativo deve validar o formato do e-mail (ex: presença de "@" e ".").

H4.  **Verificação de Login Existente:**
    *   Após o envio dos dados, o aplicativo deve verificar se já existe uma conta com o mesmo CPF ou e-mail.

H5.  **Criação da Conta:**
    *   Se não houver conta existente com os mesmos dados, o aplicativo deve criar a nova conta.


H6.  **Visualização do Status:**
    *   O aplicativo deve fornecer um indicativo visual do status da criação do login (ex: barra de progresso, mensagem de "Processando...").
    * Após o sucesso, o aplicativo deve dar a opção do usuário prosseguir para a tela de "detalhamento do processo", caso contrario, deve permanecer na tela atual e indicar o erro.




# 1.1 Modelo de Processo As Is
![{AE590B9B-AE38-4B3E-A3EC-39506E13DE89}](https://github.com/user-attachments/assets/4487b1bf-ac31-433e-8317-fb4d91475356)
![{1E7ABC85-EE87-41B8-9050-29DA3D157A1E}](https://github.com/user-attachments/assets/cc59dc2f-832d-4c8a-bdd1-d60919ab6ba5)


# 1.2 Modelo de Processo To Be
![{F2F9D8BA-8735-4693-B254-D20ED5BDF220}](https://github.com/user-attachments/assets/0ade8229-2e35-4654-abb2-2339153f52eb)

# 1.3 Diagrama de Casos de uso
![Diagramacaso drawio](https://github.com/user-attachments/assets/cf05a1d0-a4c6-4741-ac8e-ba219a38dd39)
