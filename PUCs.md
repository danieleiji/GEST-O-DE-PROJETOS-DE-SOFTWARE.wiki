# Especificação de Casos de Uso

## UC-01: Cadastrar Login
**Tipo de interação:** Complexa e média (interação do usuário final com interface gráfica e banco de dados)

**Regras de Negócio:**
1. Usuário Final deve fornecer dados pessoais válidos

**Entidades:** Usuário Final

**Tipo de manipulação:** Criação do registro de usuário no sistema

## UC-02: Realizar Login
**Tipo de interação:** Simples e rápida (interação do usuário com interface gráfica e autenticação)

**Regras de Negócio:**
1. Usuário Final deve estar previamente cadastrado na base de dados

**Entidades:** Usuário Final

**Tipo de manipulação:** Autenticação e acesso ao sistema

## UC-03: Enviar dados pessoais
**Tipo de interação:** Complexa e média (interação do usuário final com interface gráfica e banco de dados)

**Regras de Negócio:**
1. Usuário Final deve estar autenticado no sistema
2. Usuário Final deve preencher todos os campos obrigatórios

**Entidades:** Usuário Final

**Tipo de manipulação:** Criação/atualização de informações do usuário no sistema

## UC-04: Criação do planejamento personalizado
**Tipo de interação:** Complexa e demorada (interação do profissional da saúde com algoritmos de planejamento e banco de dados)

**Regras de Negócio:**
1. Chat GPT deve processar os dados do usuário
2. Profissional da Saúde deve revisar as recomendações geradas

**Entidades:** Profissional da Saúde, Chat GPT, Usuário Final

**Tipo de manipulação:** Criação de plano personalizado baseado nos dados do usuário

## UC-05: Validação do planejamento personalizado
**Tipo de interação:** Complexa e média (interação do profissional da saúde com interface gráfica e plano gerado)

**Regras de Negócio:**
1. Profissional da Saúde deve analisar o plano personalizado
2. Profissional da Saúde deve registrar sua avaliação no sistema

**Entidades:** Profissional da Saúde

**Tipo de manipulação:** Avaliação e aprovação/rejeição do plano personalizado