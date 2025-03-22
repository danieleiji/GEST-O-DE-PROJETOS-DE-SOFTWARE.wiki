| Caso de Uso | Tipo de interação | Regras de negócio | Entidades | Tipos de manipulação | Total PNAs | Coeficiente | PA | DA | PUC | Esforço | Prazo | Custo |
|-------------|-------------------|-------------------|-----------|---------------------|------------|-------------|----|----|-----|---------|-------|-------|
| UC-01: Cadastrar Login | 5 | 2 | 2 | 2 | 11 | 1 | 11 | 18 | 5,50 | 110h | 5d | R$ 7.700,00 |
| UC-02: Realizar Login | 5 | 1 | 2 | 1 | 9 | 1 | 9 | 18 | 4,50 | 90h | 4d | R$ 6.300,00 |
| UC-03: Enviar dados pessoais | 5 | 1 | 2 | 1 | 9 | 1 | 9 | 18 | 4,50 | 90h | 4d | R$ 6.300,00 |
| UC-04: Criação do planejamento personalizado | 3 | 1 | 2 | 2 | 8 | 1 | 8 | 18 | 4,00 | 80h | 4d | R$ 5.600,00 |
| UC-05: Validação do planejamento personalizado | 5 | 1 | 2 | 3 | 11 | 1 | 11 | 18 | 5,50 | 110h | 5d | R$ 7.700,00 |
| **TOTAIS** | - | - | - | - | **48** | - | - | - | **24,00** | **480h** | **20d** | **R$ 33.600,00** |


| Caso de Uso | Tipo de interação | Regras de Negócio | Entidades | Tipo de manipulação |
|-------------|-------------------|-------------------|-----------|---------------------|
| **UC-01:** Cadastrar Login | Complexa e média (interação do usuário final com interface gráfica e banco de dados) | 1. Usuário Final deve fornecer dados pessoais válidos | Usuário Final | Criação do registro de usuário no sistema |
| **UC-02:** Realizar Login | Simples e rápida (interação do usuário com interface gráfica e autenticação) | 1. Usuário Final deve estar previamente cadastrado na base de dados | Usuário Final | Autenticação e acesso ao sistema |
| **UC-03:** Enviar dados pessoais | Complexa e média (interação do usuário final com interface gráfica e banco de dados) | 1. Usuário Final deve estar autenticado no sistema<br>2. Usuário Final deve enviar todos os dados necessarios. | Usuário Final | Criação/atualização de informações do usuário no sistema |
| **UC-04:** Criação do planejamento personalizado | Complexa e demorada (interação do profissional da saúde com algoritmos de planejamento e banco de dados) | 1. Chat GPT deve processar os dados do usuário | Chat GPT | Criação de plano personalizado baseado nos dados do usuário |
| **UC-05:** Validação do planejamento personalizado | Complexa e média (interação do profissional da saúde com interface gráfica e plano gerado) | 1. Profissional da Saúde deve analisar o plano personalizado<br>2. Profissional da Saúde deve registrar sua avaliação no sistema | Profissional da Saúde | Avaliação e aprovação/rejeição do plano personalizado |