---
### 1. Riscos Identificados

Os riscos foram categorizados em Pessoas, Projeto e Tecnologia, conforme identificados anteriormente e refinados com base no contexto do projeto FitAI.

*   **Pessoas:**
    *   **P1:** Indisponibilidade ou demora dos profissionais da saúde para validação dos planos gerados pela IA.
    *   **P2:** Falta de experiência aprofundada da equipe com a API específica do ChatGPT ou tecnologias de IA generativa similares, impactando a qualidade ou prazo da integração.
    *   **P3:** Baixa adesão, engajamento ou alta taxa de abandono (retenção) dos usuários finais ao aplicativo após o lançamento.
*   **Projeto:**
    *   **J1:** Recursos financeiros insuficientes para completar todas as fases do desenvolvimento, lançamento e operação inicial.
    *   **J2:** Mudanças futuras em legislações ou regulamentações sobre o uso de Inteligência Artificial na área da saúde ou proteção de dados do usuário.
    *   **J3:** Aumento não controlado do escopo, com adição de funcionalidades não planejadas inicialmente, impactando prazo e custo.
*   **Tecnologia:**
    *   **T1:** Indisponibilidade, instabilidade ou mudanças significativas (breaking changes) na API do ChatGPT, da qual o sistema depende.
    *   **T2:** Problemas de incompatibilidade ou performance em uma gama muito ampla de dispositivos móveis (versões de Android/iOS, hardware específico).
    *   **T3:** Sobrecarga da infraestrutura (servidores, banco de dados) devido a um número de usuários simultâneos ou requisições à IA maior que o esperado ou planejado.

### 2. Tabela de Avaliação de Riscos

A tabela avalia a Probabilidade (Baixa, Média, Alta), o Impacto (Baixo, Médio, Alto) caso o risco ocorra, e a Importância resultante (calculada conforme matriz de exemplo: Alto\*Alto=Alta, Alto\*Médio=Alta, Médio\*Médio=Média, etc., ajustada pela criticidade).

| ID    | Risco                                                              | Probabilidade | Impacto | Importância |
| :---- | :----------------------------------------------------------------- | :------------ | :------ | :---------- |
| **P1** | Indisponibilidade/Demora dos profissionais da saúde para validação. | Média         | Alta    | **Alta**    |
| **P2** | Falta de experiência da equipe com API ChatGPT ou similar.          | Média         | Média   | Média       |
| **P3** | Baixa adesão/retenção de usuários ao aplicativo.                    | Baixa          | Alta    | Média      |
| **J1** | Recursos financeiros insuficientes para completar desenvolvimento.  | Baixa         | Alta    | Média       |
| **J2** | Alteração nas legislações sobre uso de IA na saúde.                 | Baixa         | Alta    | Média       |
| **J3** | Aumento não controlado do escopo.                                   | Média         | Média   | Média       |
| **T1** | Indisponibilidade ou instabilidade da API do ChatGPT.               | Média         | Alta    | **Alta**    |
| **T2** | Incompatibilidade com dispositivos móveis diversos/antigos.         | Média         | Média   | Média       |
| **T3** | Sobrecarga do servidor (alto tráfego ou requisições IA).            | Média         | Alta    | **Alta**    |

### 3. Planos de Mitigação (Prevenção/Redução) e Contingência (Alteração)

A seguir, são detalhadas as ações para os riscos de importância **Alta** e **Média**.

---

#### Mitigação da Probabilidade

| Risco    | Descrição | Ação de Mitigação (Probabilidade) |
| :---- | :------------------------------------------------------------ | :------------ |
| **P1** | Indisponibilidade/Demora dos profissionais da saúde para validação. | * Criar um pool diversificado de profissionais validadores para não depender de poucos indivíduos. |
| **P2** | Falta de experiência da equipe com API ChatGPT ou similar. | * Realizar Provas de Conceito (PoCs) focadas na integração para identificar desafios cedo. |
| **P3** | Baixa adesão/retenção de usuários ao aplicativo. | * Realizar pesquisa de mercado com usuários-alvo durante o desenvolvimento. |
| **J1** | Recursos financeiros insuficientes para completar desenvolvimento. | * Monitorar os custos do projeto rigorosamente. |
| **J2** | Alteração nas legislações sobre uso de IA na saúde. | * Consultar especialistas jurídicos em IA e saúde periodicamente. |
| **J3** | Aumento não controlado do escopo. | * Implementar um processo formal de controle de mudanças. |
| **T1** | Indisponibilidade ou instabilidade da API do ChatGPT. | * Monitorar continuamente o status da API do ChatGPT. |
| **T2** | Incompatibilidade com dispositivos móveis diversos/antigos. | * Utilizar frameworks cross-platform maduros (React Native, Flutter). |
| **T3** | Sobrecarga do servidor (alto tráfego ou requisições IA). | * Realizar testes de carga e estresse antes do lançamento. |

#### Mitigação do Impacto

| Risco    | Descrição | Ação de Mitigação (Impacto) |
| :---- | :------------------------------------------------------------ | :------------ |
| **P1** | Indisponibilidade/Demora dos profissionais da saúde para validação. | * Estabelecer acordos formais (SLAs) com os profissionais de saúde definindo prazos de resposta. |
| **P2** | Falta de experiência da equipe com API ChatGPT ou similar. | * Contratar consultoria especializada para revisões de código ou orientação inicial. |
| **P3** | Baixa adesão/retenção de usuários ao aplicativo. | * Focar fortemente em UX/UI para tornar o app intuitivo e agradável. |
| **J1** | Recursos financeiros insuficientes para completar desenvolvimento. | * Verificar viabilidade de utilização de incentivos públicos. |
| **J2** | Alteração nas legislações sobre uso de IA na saúde. | * Projetar o sistema com flexibilidade para se adaptar a novas exigências. |
| **J3** | Aumento não controlado do escopo. | * Comunicar claramente aos stakeholders o impacto de novas solicitações. |
| **T1** | Indisponibilidade ou instabilidade da API do ChatGPT. | * Implementar mecanismos de retry com backoff exponencial para requisições falhas. |
| **T2** | Incompatibilidade com dispositivos móveis diversos/antigos. | * Realizar testes abrangentes em uma variedade de dispositivos físicos e emuladores. |
| **T3** | Sobrecarga do servidor (alto tráfego ou requisições IA). | * Implementar estratégias de caching em diferentes níveis (aplicação, banco, CDN). |

#### Contingência

| Risco    | Descrição | Ação de Contingência |
| :---- | :------------------------------------------------------------ | :------------ |
| **P1** | Indisponibilidade/Demora dos profissionais da saúde para validação. | * Implementar um sistema de "validação preliminar" automatizada com regras básicas, deixando claro ao usuário que a validação final profissional está pendente. |
| **P2** | Falta de experiência da equipe com API ChatGPT ou similar. | * Contratar equipe terceira para avanço do projeto. |
| **P3** | Baixa adesão/retenção de usuários ao aplicativo. | * Implementar melhorias com base no feedback dos usuários ativos. |
| **J1** | Recursos financeiros insuficientes para completar desenvolvimento. | * Reduzir o escopo do projeto focando no Produto Mínimo Viável (MVP). |
| **J2** | Alteração nas legislações sobre uso de IA na saúde. | * Ajustar as funcionalidades e políticas do app para garantir conformidade. |
| **J3** | Aumento não controlado do escopo. | * Manter o foco no MVP se os recursos ficarem apertados. | 
| **T1** | Indisponibilidade ou instabilidade da API do ChatGPT. | * Utilizar uma API de backup ligada a uma outra IA. |
| **T2** | Incompatibilidade com dispositivos móveis diversos/antigos. | * Priorizar a correção de bugs com base na popularidade dos dispositivos afetados. |
| **T3** | Sobrecarga do servidor (alto tráfego ou requisições IA). | * Implementar rate limiting (limitação de requisições por usuário/IP). |



---