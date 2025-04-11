# Especificação das regras de negócio.
* RN01 – O usuário final só poderá criar um plano personalizado após ter realizado o login.
* RN02 – O planejamento personalizado deve ser revisado por um profissional da saúde.
* RN03 – O histórico dos planos personalizados deve ficar armazenado por até 6 meses para serem utilizados como base para o Chat GPT.
* RN04 – O nível de dificuldade dos treinos deve ser ajustado de acordo com a experiência do usuário.
* RN05 - O plano de treino e dieta deve ser personalizado com base nos objetivos informados pelo usuário (ex: perda de peso, ganho de massa muscular, manutenção).
* RN06 - O histórico dos planos personalizados gerados devem ficar disponíveis para a visualização do usuário final durante 6 meses.
* RN07 - O plano personalizado deve conter as seguintes páginas com seus respectivos atributos:
  * Dados Pessoais : Nome, Idade, Sexo, Altura (cm), Peso atual (kg), Peso ideal (kg), IMC, Objetivo (ex: Emagrecer, ganhar massa), Nível de atividade física (ex: moderado, intenso), Tempo disponível por dia, Frequência semanal de treino, Preferência de horário, Restrição alimentar, Condições de saúde.
  * Plano Alimentar: tabela com as seguintes colunas: Refeição, Horário, Alimento, Quantidade.
  * Plano de Exercícios: tabela com as seguintes colunas: Dia, Grupo Muscular, Exercício, Série, Repetições, Carga (kg), Descanso (s), Duração (min).
  * Progresso: tabela com as seguintes colunas: Data, Peso (kg), Medida Cintura (cm), Medida Braço (cm)

* RN08 - O chat de interação iniciará a conversa para geração do plano personalizado informando quais os dados que o mesmo precisa e ficará disponível para um bate-papo em linguagem natural sobre os planos.

# Especificação de Requisitos não funcionais 
* RNF01 - O aplicativo deve garantir que os dados do usuário sejam tratados de forma segura e conforme normas de proteção de dados.
* RNF02 - O tempo de resposta da IA para gerar um plano personalizado não deve exceder 10 segundos.
* RNF03 - Toda comunicação entre o app e os servidores deve ser criptografada.
* RNF04 - O app deve estar disponível nos idiomas português, inglês e espanhol.
* RNF05 - O aplicativo deve ser compatível com Android e iOS.
* RNF06 - O aplicativo deve suportar pelo menos 1.000 usuários simultâneos sem degradação no desempenho.