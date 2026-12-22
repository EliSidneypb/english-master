# Assistente de Planejamento com IA (Notion + ChatGPT)

Sistema de planejamento e execução que combina um **Planner estruturado no Notion** com **Habilidades (Skills) reutilizáveis de IA** para transformar qualquer objetivo em um plano de ação prático, adaptado à rotina e com acompanhamento contínuo.

---

## O Problema e o Diferencial

### Problema
Planejamentos de estudo, carreira ou projetos costumam falhar por três motivos:
- **Falta de clareza:** objetivos vagos, sem critério objetivo de conclusão ou prazo realista.
- **Desconexão com a rotina:** planos excessivamente otimistas que não cabem nas horas livres reais da semana.
- **Abandono diante de imprevistos:** ausência de planos alternativos quando surgem bloqueios e falta de revisão periódica.

### Diferencial
Em vez de reescrever prompts longos a cada conversa, o assistente utiliza **habilidades modulares e padronizadas** conectadas à estrutura de dados do Planner. A IA lê o contexto ativo, sugere quebras de tarefas padronizadas, ajusta prazos conforme a disponibilidade real e propõe atualizações nas propriedades antes de aplicá-las.

---

## Recursos Utilizados e Motivo da Escolha

### Notion
- **Bancos de Dados Relacionais:** conectam *Objetivos*, *Plano de Ação*, *Obstáculos* e *Acompanhamento* sem duplicar informações.
- **Propriedade de Alerta com Cor Condicional:** destaca visualmente tarefas atrasadas ou com prazo próximo sem poluir a interface.
- **Modelos (Templates) de Página:** padronizam a entrada de novos objetivos e revisões semanais para facilitar a leitura pela IA.
- **Integração / Notion IA:** permite consultar objetivos ativos e atualizar campos como data e prioridade.

### ChatGPT
- **Habilidades (Skills):** encapsulam as instruções de cada etapa do método, garantindo respostas previsíveis para qualquer tipo de objetivo.
- **Tarefas Agendadas:** automatizam o ritual de revisão semanal, lendo pendências e preparando o foco da semana seguinte.

---

## Estrutura do Planner no Notion

O Planner é composto por **4 bases de dados** conectadas por propriedades de **Relação**:

| Base de Dados | Objetivo | Propriedades Principais | Relações |
| :--- | :--- | :--- | :--- |
| **Objetivos** | Centralizar metas ativas, prazo e critério de sucesso. | `Nome`, `Categoria`, `Prazo Final`, `Critério de Sucesso`, `Status` | *Plano de Ação*, *Obstáculos*, *Acompanhamento* |
| **Plano de Ação** | Quebrar objetivos em tarefas executáveis na rotina. | `Tarefa`, `Data Planejada`, `Tempo Estimado`, `Prioridade`, `Alerta (Cor Condicional)`, `Status` | *Objetivos* |
| **Obstáculos** | Mapear riscos e definir planos alternativos (Plano B). | `Obstáculo`, `Impacto`, `Plano B (Alternativa)`, `Status` | *Objetivos* |
| **Acompanhamento** | Registrar revisões semanais, gargalos e ajustes. | `Data da Revisão`, `Avanços`, `Bloqueios`, `Foco Próxima Semana` | *Objetivos* |

![Visão Geral do Planner no Notion](./assets/planner-visao-geral.png)

---

## Habilidades do Assistente

### 1. Esclarecer e Registrar Objetivo
- **Descrição:** transforma uma ideia inicial vaga em uma meta clara e mensurável.
- **O que faz:** faz perguntas objetivas para definir prazo, critério de sucesso e disponibilidade semanal, entregando os campos prontos para registro na base **Objetivos**.

### 2. Transformar Objetivo em Plano de Ação
- **Descrição:** converte o objetivo registrado em etapas práticas.
- **O que faz:** quebra a meta em microtarefas ordenadas, iniciadas por verbos no infinitivo e com tempo estimado para a base **Plano de Ação**.

### 3. Adaptar Plano à Rotina
- **Descrição:** ajusta as tarefas à disponibilidade real de tempo do usuário.
- **O que faz:** distribui as tarefas nas semanas disponíveis respeitando o limite de horas informado e define prioridades e datas.

### 4. Antecipar Obstáculos e Definir Alternativas
- **Descrição:** cria contingências antes que imprevistos travem a execução.
- **O que faz:** identifica os principais riscos de atraso ou abandono e gera um Plano B prático para cada um na base **Obstáculos**.

### 5. Revisar Progresso
- **Descrição:** conduz o fechamento semanal e replaneja a semana seguinte.
- **O que faz:** analisa tarefas concluídas e atrasadas, identifica gargalos e propõe ajustes de data e prioridade para aprovação.

---

## Instruções Aplicadas nas Habilidades

Padrão de instrução configurado nas habilidades para garantir consistência:

```text
# Papel
Você é um Assistente de Planejamento integrado a um Planner no Notion.

# Contexto
O Planner possui 4 bases relacionadas: Objetivos, Plano de Ação, Obstáculos e Acompanhamento.

# Regras
1. Padronize todas as tarefas começando com verbos no infinitivo (ex.: "Estudar", "Praticar", "Revisar").
2. Respeite o limite máximo de horas semanais definido no objetivo.
3. Sempre apresente a proposta de criação ou atualização em formato estruturado para aprovação antes de alterar qualquer dado.
4. Mapeie a saída exatamente com os nomes das propriedades do Planner.
```

---

## Demonstração Prática (Estudo de Caso)

### Objetivo Escolhido
> *"Aprender inglês básico focado em comunicação cotidiana e viagens em 3 meses (12 semanas), dedicando 5 horas por semana."*

### 1. Execução da Habilidade: `Esclarecer e Registrar Objetivo`
**Entrada:**
> "Quero aprender inglês básico em 3 meses para conseguir me comunicar em situações simples do dia a dia e viagens. Tenho 5 horas por semana para estudar."

**Saída do Assistente:**
- **Nome:** Aprender inglês básico para comunicação cotidiana e viagens
- **Categoria:** Estudos / Idiomas
- **Prazo Final:** 12 semanas (3 meses)
- **Critério de Sucesso:** Dominar vocabulário essencial (500 palavras/expressões), compreender diálogos curtos e manter conversas básicas de apresentação, pedidos e deslocamento.
- **Restrição de Rotina:** Máximo de 5 horas por semana (1 hora por dia, 5 dias na semana).

### 2. Execução das Habilidades: `Transformar Objetivo em Plano de Ação` + `Adaptar Plano à Rotina`
**Saída do Assistente (amostra da Semana 1 - Fundamentos e Apresentação):**

| Tarefa | Data Planejada | Tempo Estimado | Prioridade | Status |
| :--- | :--- | :--- | :--- | :--- |
| Estudar cumprimentos, alfabeto e pronúncia básica | Segunda-feira (Sem. 1) | 1h 00m | Alta | A fazer |
| Praticar verbos essenciais (to be, have, go, want) em frases curtas | Terça-feira (Sem. 1) | 1h 00m | Alta | A fazer |
| Treinar escuta ativa com áudios curtos de apresentação pessoal | Quarta-feira (Sem. 1) | 1h 00m | Média | A fazer |
| Montar roteiro de apresentação pessoal e praticar fala em voz alta | Quinta-feira (Sem. 1) | 1h 00m | Alta | A fazer |
| Revisar vocabulário da semana com flashcards e teste rápido | Sexta-feira (Sem. 1) | 1h 00m | Média | A fazer |

### 3. Execução da Habilidade: `Antecipar Obstáculos e Definir Alternativas`
**Saída do Assistente:**

| Obstáculo | Impacto | Plano B (Alternativa) | Status |
| :--- | :--- | :--- | :--- |
| Dia corrido sem conseguir sentar 1 hora para estudar | Alto | Fazer uma sessão pocket de 15 minutos ouvindo áudio em inglês no trajeto e revisando 10 flashcards no celular. | Monitorando |
| Vergonha ou travamento na hora de praticar a fala | Médio | Praticar gravação de áudios curtos sozinho ou simular diálogos por voz com a IA antes de falar com outras pessoas. | Monitorando |
| Esquecimento do vocabulário aprendido nas primeiras semanas | Alto | Reservar os primeiros 10 minutos de cada sessão para revisão espaçada do conteúdo anterior. | Monitorando |

### 4. Execução da Habilidade: `Revisar Progresso` (Fechamento Semana 1)
**Saída do Assistente:**
- **Avanços:** 4 de 5 tarefas concluídas (80% da meta semanal atingida).
- **Bloqueios:** A prática de escuta na quarta-feira atrasou por falta de tempo livre à noite.
- **Proposta para Aprovação:** Mover o treino de escuta para o sábado pela manhã (45 min), manter a carga de 5 horas na Semana 2 (foco em *Pedidos em Restaurantes e Compras*) e ativar o alerta visual apenas na tarefa pendente.

![Demonstração da Habilidade Respondendo](./assets/habilidade-demonstracao.png)
