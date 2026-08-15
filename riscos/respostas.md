# Etapa 3 — Definição de Estratégias de Resposta

Para os riscos mais relevantes do projeto, foram definidas estratégias de resposta adequadas (evitar, mitigar, transferir ou aceitar).

---

### 1. Instabilidade da API Externa de Prontuário
* **Estratégia:** Mitigar
* **Justificativa:** Como a integração é um componente crítico do aplicativo, o risco não pode ser evitado ou transferido. Mitigar a dependência direta via arquitetura reduz o impacto de oscilações do sistema terceiro no app.
* **Ações Associadas:**
  * **Criar uma Camada de Abstração/Mocks:** Desenvolver uma API intermediária (*Façade/Adapter*) e utilizar dados simulados (*mock server*) para que a equipe continue o desenvolvimento sem depender da estabilidade imediata do sistema externo.
  * **Acordo de Alinhamento Técnico:** Agendar reuniões técnicas de alinhamento com os mantenedores da API para obter documentação atualizada, alinhamento de *endpoints* e canal direto de suporte.
  * **Tratamento de Falhas Resiliente:** Implementar mecanismos no app como cache local temporário, filas de reprocessamento e mensagens claras de erro para o usuário em caso de indisponibilidade da API.

---

### 2. Alterações de Requisitos / Aumento de Escopo (*Scope Creep*)
* **Estratégia:** Evitar
* **Justificativa:** Aceitar mudanças contínuas no meio do desenvolvimento desestabiliza o planejamento e compromete o prazo. É necessário criar uma barreira operacional para evitar alterações descontroladas.
* **Ações Associadas:**
  * **Congelamento Provisório de Escopo (*Scope Freeze*):** Estabelecer um marco onde novos requisitos só serão avaliados para versões subsequentes (*Fase 2* ou *sprints* futuras).
  * **Fluxo Formal de Gestão de Mudanças (*Change Control*):** Exigir que qualquer nova validação ou regra no agendamento passe por uma análise de impacto (prazo x custo x esforço) aprovada formalmente pelos stakeholders antes de entrar no *backlog*.
  * **Priorização via Backlog:** Utilizar a técnica MoSCoW (*Must have, Should have, Could have, Would have*) junto aos stakeholders para identificar o que é estritamente indispensável para o lançamento.

---

### 3. Sobrecarga e Dificuldade em Cumprir Prazos da Equipe
* **Estratégia:** Mitigar
* **Justificativa:** Reduzir a carga de trabalho atual é essencial para evitar queda de produtividade, erros no código e desmotivação dos 4 desenvolvedores.
* **Ações Associadas:**
  * **Reestimativa do Backlog com Dados Reais:** Reavaliar o esforço das tarefas pendentes considerando a produtividade atual da equipe, em vez das estimativas iniciais pré-projeto.
  * **Ajuste de Expectativas de Entrega:** Reordenar as *sprints* e renegociar prazos com o negócio com base na capacidade de entrega real do time (*velocity*).
  * **Remoção de Impedimentos:** Centralizar a negociação técnica no gerente de projetos para blindar os desenvolvedores de interrupções diárias e alinhamentos excessivos com stakeholders.

---

### 4. Gargalo na Garantia da Qualidade (1 Tester para 4 Devs)
* **Estratégia:** Mitigar
* **Justificativa:** A discrepância no tamanho do time exige otimização do processo de testes para não comprometer a qualidade do produto final nem paralisar a esteira de liberação.
* **Ações Associadas:**
  * **Automação de Testes Críticos:** Priorizar a automação de testes de regressão e fluxos principais (como o agendamento de consultas) para desonerar a validação manual do tester.
  * **Cultura de Testes no Dev (*Shift-Left Testing*):** Responsabilizar os desenvolvedores pela escrita de testes unitários e de integração antes do envio do código para a etapa de QA.
  * **Testes de Aceitação Estruturados:** Treinar ou envolver usuários-chave/stakeholders na homologação do sistema (UAT), dividindo a validação final com o tester.

---

### 5. Atraso no Cronograma Global
* **Estratégia:** Aceitar (Ativamente)
* **Justificativa:** Dado o cenário intermediário com pendências críticas e sobrecarga, manter o prazo original sem alterar escopo ou recursos é irrealista. Aceitar o atraso de forma ativa permite gerenciar o impacto com transparência.
* **Ações Associadas:**
  * **Reserva de Contingência:** Incorporar um buffer de tempo (ex.: 2 a 3 semanas) no cronograma oficial para absorver incertezas da API e validações finais.
  * **Plano de Lançamento Fases/MVP:** Propor aos stakeholders o lançamento de uma versão simplificada (*Minimum Viable Product*) contendo apenas o agendamento essencial, deixando integrações complexas para atualizações posteriores.
  * **Comunicação Transparente de Status:** Apresentar relatórios de progresso baseados em fatos e riscos para alinhar as expectativas da alta gestão e dos clientes.
