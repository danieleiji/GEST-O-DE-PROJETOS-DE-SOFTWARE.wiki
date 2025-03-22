Para calcular os Pontos Não Ajustados (PNA) por caso de uso, o método avalia quatro fatores principais:

Tipo de interação (complexidade do ator):

Simples (1 ponto): Outro sistema acessado por interfaces de programação (API)
Média (2 pontos): Outro sistema acessado interagindo através da rede (TCP/IP)
Complexa (3 pontos): Um usuário interagindo através de interface gráfica


Regras de negócio:

Simples (1 ponto): Uma regra
Média (2 pontos): Duas a três regras
Complexa (3 pontos): Mais de três regras


Número de entidades manipuladas:

Simples (1 ponto): Uma entidade
Média (2 pontos): Duas a três entidades
Complexa (3 pontos): Mais de três entidades


Tipo de manipulação de dados (CRUD):

Simples (1 ponto): Ler, excluir
Média (2 pontos): Criar
Complexa (3 pontos): Atualizar

# Calculos:

| Item | Cálculo | Resultado |
|------|---------|-----------|
| **Cálculo PNA** | | |
| Tipo de interação | Complexa | 3 |
| Regras de negócio | Complexa | 3 |
| Entidades | Simples | 1 |
| Manipulação de dados | Complexa | 3 |
| Total PNA | 3 + 3 + 1 + 3 | 10 |
| **Cálculo PA** | | |
| PA | PNA × c = 10 × 1 | 10 |
| **Cálculo PUC** | | |
| PUC | (PA × DA) / 36 = (10 × 18) / 36 | 5 |
| **Cálculo Esforço** | | |
| Esforço | PUC × Produtividade = 5 × 20h | 100 horas |
| **Cálculo Prazo** | | |
| Prazo | Esforço / Jornada = 100h / 8h | 12,5 dias |
| **Cálculo Custo** | | |
| Custo | Esforço × Valor hora = 100h × R$70 | R$7.000,00 |

# UC-01:

| Item | Resultado |
|------|-----------|
| PNA (Pontos Não Ajustados) | 10 |
| PA (Pontos Ajustados) | 10 |
| PUC (Pontos por Caso de Uso) | 5 |
| Esforço | 100 horas |
| Prazo | 12,5 dias úteis |
| Custo | R$7.000,00 |