# Etapa 1 — Identificação dos Riscos

Com base no contexto do projeto de desenvolvimento do aplicativo móvel para agendamento de consultas médicas, foram identificados os seguintes riscos:

## Lista de Riscos Identificados

### 1. Risco de Dependência e Instabilidade de API Externa
* **Descrição:** A API do sistema de prontuário não possui documentação clara e passa por constantes alterações, gerando erros de integração, falhas de sincronização e retrabalho contínuo.
* **Contexto:** Ocorre na fase atual e nas etapas de teste da integração crítica, impactando diretamente o funcionamento e a confiabilidade do agendamento de consultas.

### 2. Risco de Escopo Fluido (*Scope Creep*)
* **Descrição:** A inclusão de novas regras de negócio e validações solicitadas pelos stakeholders no meio do fluxo de agendamento aumenta a complexidade do sistema e exige alteração no código já desenvolvido.
* **Contexto:** Surge durante reuniões de alinhamento ou validações intermediárias do produto, alterando os requisitos de funcionalidades que já estavam em andamento ou finalizadas.

### 3. Risco de Sobrecarga e Sobrestimação da Capacidade da Equipe
* **Descrição:** Aumento no volume de trabalho para uma equipe enxuta (4 desenvolvedores), resultando em fadiga (*burnout*), queda na qualidade do código e atrasos constantes na entrega das *sprints*.
* **Contexto:** Evidencia-se no dia a dia do desenvolvimento, ao tentar absorver as alterações de escopo e os ajustes da API externa sem ajustar o cronograma original.

### 4. Risco de Gargalo na Garantia da Qualidade (QA)
* **Descrição:** O fluxo excessivo de alterações no sistema e a falta de estabilidade da API podem sobrecarregar o único tester do projeto, levando a testes insuficientes e fuga de bugs para a versão final.
* **Contexto:** Ocorre na fase final de cada ciclo de entrega e durante os testes integrados do fluxo de agendamento e prontuário.

### 5. Risco de Atraso no Cronograma e Estouro de Orçamento
* **Descrição:** O efeito acumulado da falta de documentação técnica, mudanças de requisitos e gargalos na equipe inviabiliza o cumprimento das datas de entrega pactuadas.
* **Contexto:** Manifesta-se nos marcos (*milestones*) intermediários e no lançamento oficial do aplicativo no mercado.
