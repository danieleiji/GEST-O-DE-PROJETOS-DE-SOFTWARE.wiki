| UC | Tipo de interação | Regras de negócio | Entidades | Tipo de manipulação | Total de PNAs | Coeficientes | PA | DA | PUC |
|----|:-----------------:|:-----------------:|:---------:|:-------------------:|:-------------:|:------------:|:--:|:--:|:---:|
| UC-01: Realizar cadastro |3|1|2|3|9|1|9|18|4,5|
| UC-02: Realizar login |3|1|2|1|7|1|7|18|3,5|
| UC-03: Enviar dados pessoais |4|1|2|3|10|1|10|18|5|
| UC-04: Criação do planejamento personalizado |1|2|2|3|8|1|8|18|4|
| UC-05: Validação do planejamento personalizado |4|1|2|4|11|1|11|18|5,5|
| UC-06: Visualização do planejamento personalizado |3|2|2|3|10|1|10|18|5|

**Total PUC = 4,5 + 3,5 + 5 + 4 + 5,5 + 5 = 27,5** <br>
**Esforço (horas) = 27,5 PUC * 20 horas = 550 horas** <br>
**Dias Trabalhados = 550 horas / (4 pessoas * 8 horas/dia) = 17,18 dias ≈ 18 dias** <br>
**Dias Trabalhados + Riscos = 18 dias + 20% = 21,6 dias ≈ 22 dias** <br>

## Custo
Custo total = 22 dias * 8 horas * 4 recursos * R$70,00 = R$49.280,00

## 📌 Detalhamento dos Casos de Uso

* **UC-01: Realizar cadastro**
  * **Tipo de interação:** Complexa (Um usuário interagindo através de interface gráfica)
  * **Regras de negócio:**
    * RN01 – O usuário final só poderá criar um plano personalizado após ter realizado o login.
  * **Entidades:** Usuário Final, formulário de cadastro
  * **Tipo de manipulação:** Ler, Criar

* **UC-02: Realizar login**
  * **Tipo de interação:** Complexa (Um usuário interagindo através de interface gráfica)
  * **Regras de negócio:**
    * RN01 – O usuário final só poderá criar um plano personalizado após ter realizado o login.
  * **Entidades:** Usuário Final, Formulário de Login
  * **Tipo de manipulação:** Ler

* **UC-03: Enviar dados pessoais**
  * **Tipo de interação:** Complexa e Simples (Um usuário interagindo através de interface gráfica e API Chat GPT)
  * **Regras de negócio:**
    * RN06 – O chat de interação iniciará a conversa para geração do plano personalizado informando quais os dados que o mesmo precisa e ficará disponível para um bate-papo em linguagem natural.
  * **Entidades:** Usuário Final, Dados Pessoais
  * **Tipo de manipulação:** Ler, Criar

* **UC-04: Criação do planejamento personalizado**
  * **Tipo de interação:** Simples (API Chat GPT)
  * **Regras de negócio:**
     * RN03 – O histórico dos planos personalizados deve ficar armazenado por até 6 meses para serem utilizados como base para o Chat GPT.
     * RN05 – O plano personalizado deve conter as seguintes páginas com seus respectivos atributos:
       * **Dados Pessoais:** Nome, Idade, Sexo, Altura (cm), Peso atual (kg), Peso ideal (kg), IMC, Objetivo (ex: Emagrecer, ganhar massa), Nível de atividade física (ex: moderado, intenso), Tempo disponível por dia, Frequência semanal de treino, Preferência de horário, Restrição alimentar, Condições de saúde.
       * **Plano Alimentar:** Tabela com as seguintes colunas: Refeição, Horário, Alimento, Quantidade.
       * **Plano de Exercícios:** Tabela com as seguintes colunas: Dia, Grupo Muscular, Exercício, Série, Repetições, Carga (kg), Descanso (s), Duração (min).
  * **Entidades:** Dados Pessoais, Plano Personalizado
  * **Tipo de manipulação:** Ler, Criar

* **UC-05: Validação do planejamento personalizado**
  * **Tipo de interação:** Complexa e Simples (Um usuário interagindo através de interface gráfica e API Chat GPT)
  * **Regras de negócio:**
    * RN02 – O plano personalizado deve ser revisado por um profissional da saúde.
  * **Entidades:** Plano Personalizado, Profissional da Saúde
  * **Tipo de manipulação:** Ler, Atualizar

* **UC-06: Visualização do planejamento personalizado**
  * **Tipo de interação:** Complexa (Um usuário interagindo através de interface gráfica)
  * **Regras de negócio:**
    * RN05 – O plano personalizado deve conter as seguintes páginas com seus respectivos atributos:
      * **Dados Pessoais:** Nome, Idade, Sexo, Altura (cm), Peso atual (kg), Peso ideal (kg), IMC, Objetivo (ex: Emagrecer, ganhar massa), Nível de atividade física (ex: moderado, intenso), Tempo disponível por dia, Frequência semanal de treino, Preferência de horário, Restrição alimentar, Condições de saúde.
      * **Plano Alimentar:** Tabela com as seguintes colunas: Refeição, Horário, Alimento, Quantidade.
      * **Plano de Exercícios:** Tabela com as seguintes colunas: Dia, Grupo Muscular, Exercício, Série, Repetições, Carga (kg), Descanso (s), Duração (min).
    * RN04 – O histórico dos planos personalizados gerados devem ficar disponíveis para a visualização do usuário final durante 6 meses.
  * **Entidades:** Usuário Final, Plano Personalizado
  * **Tipo de manipulação:** Atualizar

