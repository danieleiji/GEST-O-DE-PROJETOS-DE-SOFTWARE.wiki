
## Analise de risco
**Riscos Identificados:**

*   **Pessoas:** <br>
P1: Indisponibilidade dos profissionais da saúde para validação. <br>
P2: Falta de experiência da equipe com a API do ChatGPT ou desenvolvimento de API similar. <br>
P3: Baixa adesão/retenção de usuários ao aplicativo. <br>
*   **Projeto:** <br>
J1: Recursos financeiros insuficientes para completar o desenvolvimento/lançamento. <br>
J2: Alteração nas legislações/regulamentações sobre uso de IA na área da saúde. <br>
J3: Aumento não controlado do escopo (Scope Creep) durante o desenvolvimento. <br>
*   **Tecnologia:** <br>
T1: Indisponibilidade ou instabilidade da API do ChatGPT. <br>
T2: Incompatibilidade com ampla gama de dispositivos móveis (Android/iOS antigos ou específicos). <br>
T3: Sobrecarga do servidor devido a alto número de usuários ou requisições à IA. <br>



| Risco                                                              | Probabilidade | Impacto | Importância|
| :----------------------------------------------------------------- | :------------ | :------ | :------------------------- |
| Indisponibilidade dos profissionais da saúde para validação.        | Média         | Alta    | **Alta**                   |
| Falta de experiência da equipe com API ChatGPT ou similar.          | Média         | Média   | **Média**                  |
| Baixa adesão/retenção de usuários ao aplicativo.                   | Alta          | Alta    | **Alta**         |
| Recursos financeiros insuficientes para completar desenvolvimento. | Baixa         | Alta    | **Média**                   |
| Alteração nas legislações sobre uso de IA na saúde.               | Baixa         | Alta    | **Média**                  |
| Aumento não controlado do escopo (Scope Creep).                    | Alta          | Média   | **Alta**                   |
| Indisponibilidade ou instabilidade da API do ChatGPT.              | Média         | Alta    | **Alta**                   |
| Incompatibilidade com dispositivos móveis diversos/antigos.        | Média         | Média   | **Média**                  |
| Sobrecarga do servidor (alto tráfego ou requisições IA).           | Média         | Alta    | **Alta**                   |


### Ações de Mitigação e Contingência

### **Pessoas**

### **P1: Indisponibilidade dos profissionais da saúde para validação.**
- **Ação de mitigação**: Planejar com antecedência e contratar consultores ou profissionais externos para garantir a validação.
- **Ação de contingência**: Implementar validação automatizada dos planos de dieta até que os profissionais possam validar manualmente.

### **P2: Falta de experiência da equipe com a API do ChatGPT ou desenvolvimento de API similar.**
- **Ação de mitigação**: Oferecer treinamentos internos sobre a API do ChatGPT.
- **Ação de contingência**: Contratar consultoria especializada para auxiliar na integração da API.

### **P3: Baixa adesão/retenção de usuários ao aplicativo.**
- **Ação de mitigação**: Realizar pesquisas de usuário para entender necessidades e ajustar a interface e funcionalidades do app.
- **Ação de contingência**: Oferecer promoções ou incentivos para atrair e reter usuários.

---

### **Projeto**

### **J1: Recursos financeiros insuficientes para completar o desenvolvimento/lançamento.**
- **Ação de mitigação**: Revisar o orçamento e buscar parcerias ou investimentos externos.
- **Ação de contingência**: Reduzir o escopo inicial para lançar uma versão mais simples do aplicativo, mantendo as funcionalidades essenciais.

### **J2: Alteração nas legislações/regulamentações sobre uso de IA na área da saúde.**
- **Ação de mitigação**: Monitorar constantemente as regulamentações para garantir que o app esteja em conformidade.
- **Ação de contingência**: Ajustar rapidamente a funcionalidade do app para se adaptar às novas regulamentações.

### **J3: Aumento não controlado do escopo (Scope Creep) durante o desenvolvimento.**
- **Ação de mitigação**: Definir e documentar claramente o escopo do projeto desde o início.
- **Ação de contingência**: Reavaliar as novas funcionalidades propostas e ajustar o cronograma para garantir o cumprimento do escopo original.

---

### **Tecnologia**

### **T1: Indisponibilidade ou instabilidade da API do ChatGPT.**
- **Ação de mitigação**: Monitorar a API constantemente e ter uma solução de backup, como uma API alternativa.
- **Ação de contingência**: Utilizar uma solução de IA alternativa ou adaptar o app para funcionar sem a integração até que a API seja restaurada.

### **T2: Incompatibilidade com ampla gama de dispositivos móveis (Android/iOS antigos ou específicos).**
- **Ação de mitigação**: Testar o aplicativo em diversos dispositivos e otimizar o código para garantir compatibilidade.
- **Ação de contingência**: Lançar uma versão "lite" do aplicativo que funcione em dispositivos mais antigos.

### **T3: Sobrecarga do servidor devido a alto número de usuários ou requisições à IA.**
- **Ação de mitigação**: Implementar escalabilidade automática da infraestrutura para suportar picos de tráfego.
- **Ação de contingência**: Limitar o número de requisições por usuário até que o servidor esteja estabilizado.

