# Etapa 2 — Análise dos Riscos

Com base nos riscos identificados, realizou-se uma análise qualitativa considerando probabilidade, impactos e fatores condicionantes.

## Análise Estruturada dos Riscos

| Risco | Probabilidade / Impacto | Impactos no Projeto | Fatores Condicionantes |
| :--- | :--- | :--- | :--- |
| **1. Instabilidade da API Externa** | **Alta / Muita Alta** *(Severidade Crítica)* | • Bloqueio de funcionalidades centrais do app (prontuário é uma entrega crítica).<br>• Alto índice de retrabalho do time técnico.<br>• Falhas no agendamento e perda da confiabilidade por parte do cliente final. | • Falta de documentação técnica oficial.<br>• Alterações não notificadas pela equipe do sistema terceiro.<br>• Ausência de um ambiente de testes (*sandbox*) estável por parte do fornecedor externo. |
| **2. Mudanças de Requisitos (*Scope Creep*)** | **Alta / Alta** *(Severidade Alta)* | • Refatoração desnecessária de código já pronto do fluxo de agendamento.<br>• Incompatibilidade com arquiteturas decididas anteriormente.<br>• Desalinhamento de expectativas entre stakeholders e time de produto. | • Ausência de um processo formal de Gestão de Mudanças (*Change Control*).<br>• Mudança de visão de negócio por parte dos stakeholders no meio do ciclo.<br>• Protótipos de tela/fluxos validados tardiamente. |
| **3. Sobrecarga dos Desenvolvedores** | **Alta / Alta** *(Severidade Alta)* | • Queda no ritmo de entregas das *sprints*.<br>• Aumento na taxa de erros/bugs introduzidos no código.<br>• Baixo engajamento da equipe e risco de turnover de talentos. | • Equipe enxuta (4 devs) tentando absorver novo escopo sem alterar prazos.<br>• Estimativas iniciais de tempo desalinhadas da complexidade real do projeto.<br>• Dependências travadas devido aos problemas de integração. |
| **4. Gargalo em Garantia da Qualidade (QA)** | **Alta / Alta** *(Severidade Alta)* | • Liberação de funcionalidades com falhas graves em produção.<br>• Atrasos na homologação de *sprints*.<br>• Falta de cobertura de testes automatizados e cenários de exceção. | • Proporção desproporcional entre time de dev (4) e teste (1).<br>• Entrada massiva e tardia de demandas acumuladas na fila de testes.<br>• Instabilidade do ambiente de testes da API externa. |
| **5. Atraso no Cronograma e Estouro Financeiro** | **Média / Alta** *(Severidade Alta)* | • Descumprimento das datas pactuadas com o negócio.<br>• Necessidade de extensão do projeto, aumentando o custo por homem-hora.<br>• Perda de oportunidade no mercado (*time-to-market*). | • Efeito cascata da soma dos riscos anteriores.<br>• Inexistência de margem de contingência (*buffer*) no plano inicial do projeto. |

---

## Fatores Condicionantes Principais

* **Gargalo Estrutural da Equipe:** A proporção de 4 desenvolvedores para 1 profissional de testes gera um desacoplamento inevitável na esteira de validação, especialmente quando há alto volume de alterações e novas regras de negócio sendo inseridas simultaneamente.
* **Dependência de Terceiros sem SLA Definido:** A criticidade da integração combinada com a falta de governança sobre o sistema externo de prontuário faz com que o projeto do app fique refém de atualizações de código que a equipe interna não consegue prever nem controlar.
