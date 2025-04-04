## **Risco de pessoas:**
1. Indisponibilidade dos profissionais da saúde para análise inicial do projeto.
2. Falta de experiência da equipe para o desenvolvimento da API.
3. Falta de aderência do público ao app.

## **Risco de projeto**
1. Recursos financeiros limitados.
2. Alteração nas legislações governamentais sobre o uso de IA para área da saúde.
3. 

## **Risco de tecnologia:
1. Indisponibilidade do ChatGPT.
2. Incompatibilidade com dispositivos móveis.
3. Sobrecarga do servidor onde o app ficará hospedado.

## **Probabilidade de impacto**
| Risco  | Probabilidade | Direita |
|:---------|:-----------:|--------:|
|Indisponibilidade dos profissionais da saúde para análise inicial do projeto. | Texto B     | Texto C |
|Falta de experiência da equipe para o desenvolvimento da API.| Exemplo 2   | Exemplo 3 |
|Falta de aderência do público ao app.| Exemplo 2   | Exemplo 3 |
|Recursos financeiros limitados.| Exemplo 2   | Exemplo 3 |
|Alteração nas legislações governamentais sobre o uso de IA para área da saúde.| Exemplo 2   | Exemplo 3 |
|Indisponibilidade do ChatGPT.| Exemplo 2   | Exemplo 3 |
|Incompatibilidade com dispositivos móveis.| Exemplo 2   | Exemplo 3 |
|Sobrecarga do servidor onde o app ficará hospedado.| Exemplo 2   | Exemplo 3 |

**Análise de Riscos e Planos de Ação - FitAI**

| ID | Fonte      | Risco                                                                 | Probabilidade | Impacto | Prioridade | Ação de Mitigação (Reduzir Probabilidade/Impacto)                                                                                                | Ação de Contingência (Se o Risco Ocorrer)                                                                                                     |
| :- | :--------- | :-------------------------------------------------------------------- | :------------ | :------ | :--------- | :----------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------- |
| P1 | Pessoas    | Indisponibilidade dos profissionais da saúde para análise inicial.      | Média         | Média   | **Média**  | Agendar reuniões com antecedência; Ter contatos alternativos; Definir claramente a pauta e o tempo necessário.                               | Realocar tarefas da equipe; Utilizar documentação preliminar robusta; Adiar tarefas dependentes específicas se necessário.                     |
| P2 | Pessoas    | Falta de experiência da equipe para o desenvolvimento da API (ChatGPT). | Média         | Alta    | **Alta**   | Treinamento específico; Contratação de consultor/especialista; Prototipagem e prova de conceito focada na integração; Revisão de código rigorosa. | Alocar mais tempo para desenvolvimento/teste da API; Contratar recurso adicional emergencialmente; Simplificar a integração inicial (MVP).   |
| P3 | Pessoas    | Falta de aderência do público ao app.                                 | Média         | Alta    | **Alta**   | Pesquisa de mercado; Lançamento Beta com coleta de feedback; Marketing focado nos diferenciais; Criação de personas e validação de valor.       | Analisar feedback e pivotar funcionalidades; Intensificar campanhas de marketing direcionadas; Criar programas de engajamento/indicação.     |
| PR1| Projeto    | Recursos financeiros limitados.                                       | Alta          | Alta    | **Crítico** | Priorização estrita do backlog (foco no MVP); Otimização de custos (ferramentas, nuvem); Busca proativa por novas fontes de financiamento/parcerias. | Plano de corte de escopo progressivo; Renegociação de prazos/entregas; Busca emergencial por investimento; Redução temporária da equipe.      |
| PR2| Projeto    | Alteração nas legislações (IA para saúde).                            | Baixa         | Alta    | **Média**  | Monitoramento contínuo da legislação; Consulta jurídica preventiva; Arquitetura flexível para adaptações; Foco em transparência com o usuário.   | Reservar orçamento/tempo para adequação; Comunicar mudanças aos usuários; Suspender/adaptar funcionalidades afetadas.                       |
| PR3| Projeto    | Escopo mal definido ou mudança frequente (Scope Creep).               | Média         | Alta    | **Alta**   | Definição clara do MVP; Processo formal de controle de mudanças (análise de impacto); Comunicação transparente com stakeholders sobre o escopo.  | Reunião para realinhar escopo e expectativas; Repriorização do backlog; Renegociar prazo/custo se a mudança for aprovada e impactante.       |
| T1 | Tecnologia | Indisponibilidade do ChatGPT (ou API da IA).                          | Média         | Alta    | **Alta**   | Implementar tratamento de erro robusto (retries, backoff); Monitorar status da API; Avaliar APIs alternativas como fallback; Cache de respostas. | Plano de comunicação aos usuários sobre instabilidade; Ativar API de fallback (se houver); Oferecer funcionalidade reduzida/offline temporária. |
| T2 | Tecnologia | Incompatibilidade com dispositivos móveis (versões OS, modelos).      | Média         | Média   | **Média**  | Definir versões mínimas suportadas (Android/iOS); Testes em múltiplos dispositivos/emuladores; Usar frameworks cross-platform maduros.         | Priorizar correções para dispositivos mais populares; Comunicar limitações conhecidas; Oferecer suporte focado nos problemas reportados.        |
| T3 | Tecnologia | Sobrecarga do servidor onde o app ficará hospedado.                   | Média         | Alta    | **Alta**   | Arquitetura escalável (cloud); Testes de carga e stress pré-lançamento; Monitoramento contínuo de performance e recursos; Otimização de queries. | Plano de escalonamento rápido (vertical/horizontal); Otimização emergencial de código/DB; Utilizar CDN; Limitar temporariamente recursos pesados. |

**Prioridades:**
*   **Crítico:** Requer atenção imediata e planos robustos.
*   **Alta:** Requer atenção prioritária e planos de mitigação/contingência bem definidos.
*   **Média:** Deve ser monitorado e ter planos básicos definidos.
*   **Baixa:** Aceitar o risco ou monitorar ocasionalmente (não listados aqui por foco nos mais importantes).
