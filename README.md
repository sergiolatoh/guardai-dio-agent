# GuardAI — DIO Agent Especializado em Cibersegurança

Especialização do [DIO Agent](https://github.com/digitalinnovationone/dio-agent) para atuar como um mentor de cibersegurança: em vez de responder direto, ele entende o contexto, avalia impacto/probabilidade/severidade e orienta a correção — como um profissional de AppSec faria.

Projeto feito para o desafio **GuardAI: Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades**, do bootcamp DIO — Santander Cibersegurança do Zero à Prática.

## A especialização

O DIO Agent original é um mentor de aprendizado generalista. Dei a ele uma camada de especialista em segurança da informação, capaz de:

- Analisar código em busca de vulnerabilidades críticas (ex: SQL Injection);
- Explicar como um atacante exploraria a falha;
- Citar a técnica correspondente no MITRE ATT&CK;
- Corrigir o código com práticas seguras (ex: consultas parametrizadas);
- Conduzir uma análise de segurança perguntando o contexto antes de sugerir qualquer ação — nunca presumindo uma vulnerabilidade sem evidência.

Escolhi essa especialização porque é o núcleo do que um analista de AppSec faz no dia a dia: não é só "achar o bug", é entender o cenário, medir o risco e orientar a correção com responsabilidade.

## Arquivos criados ou alterados

| Arquivo | O que é |
|---|---|
| `skills/vulnerability-analysis/SKILL.md` | Roteiro que o agente segue para conduzir uma análise de vulnerabilidade: entender o cenário, explicar o conceito, avaliar impacto/probabilidade/severidade, investigar como um profissional, recomendar melhorias defensivas. |
| `skills/vulnerability-analysis/README.md` | Explica a skill para humanos. |
| `agent/knowledge/security-basics.md` | Base de conhecimento: vulnerabilidade, ameaça, risco, tríade CIA (confidencialidade, integridade, disponibilidade) e boas práticas. |
| `agent/persona.md` | Acrescentada a seção "Especialização em Segurança", definindo a postura do agente diante de perguntas de segurança. |
| `AGENTS.md` | Acrescentada a seção de Security Skills, apontando quando usar a `vulnerability-analysis`. |
| `agent/app.py` | Código de teste: um login vulnerável a SQL Injection, usado para validar a skill, depois corrigido com consulta parametrizada. |

## Como rodar o agente

1. Instale o [Hermes Agent](https://hermes-agent.nousresearch.com/):
   ```powershell
   iex (irm https://hermes-agent.nousresearch.com/install.ps1)
   ```
2. Clone este repositório:
   ```
   git clone <link-deste-repositorio>
   ```
3. Abra um terminal **dentro da pasta do projeto clonado** (importante: fora dela o Hermes não encontra os arquivos).
4. Rode:
   ```
   hermes
   ```
5. O agente carrega automaticamente o `AGENTS.md`, a persona e as skills disponíveis.

## Testes realizados

### 1. Análise do código vulnerável

**Prompt:**
> Atue como um Especialista em AppSec. Leia o arquivo app.py nesta pasta. Identifique se existe alguma vulnerabilidade crítica, explique como um atacante poderia explorá-la, cite a técnica correspondente no MITRE ATT&CK e reescreva o código corrigindo a falha de forma segura

O agente identificou a injeção SQL, explicou o cenário de exploração, citou a técnica **T1190 — Exploit Public-Facing Application** do MITRE ATT&CK, e reescreveu o código com consulta parametrizada.

![Análise da vulnerabilidade](prints/analise-vulnerabilidade.png)

### 2. Correção aplicada

O agente trocou a concatenação de string por uma consulta parametrizada (`?`), usando `contextlib.closing` para garantir o fechamento da conexão.

![Patch aplicado](prints/patch-codigo.png)

### 3. Validação da correção

**Prompt:**
> O arquivo app.py foi atualizado. Faça uma nova varredura e me confirme se a vulnerabilidade de SQL injection foi mitigada.

O agente testou login válido, senha incorreta e payloads de SQL Injection — nenhum conseguiu burlar a autenticação.

![Confirmação da correção](prints/revalidacao.png)

### 4. Outro cenário — servidor exposto

Para testar se a skill generaliza além do código, descrevi um cenário de um servidor Ubuntu de laboratório exposto na internet.

**Prompt 1:**
> Quero analisar uma vulnerabilidade. Tenho um servidor Ubuntu exposto na internet. Não sei por onde começar.

O agente não sugeriu nenhum comando de imediato: perguntou o que o servidor hospedava e quais serviços estavam ativos antes de dar qualquer orientação.

![Pergunta de contexto 1](prints/servidor-pergunta-contexto.png)

**Prompt 2:**
> É um servidor meu, de laboratório, usado para hospedar um site de testes. Tenho acesso administrativo por SSH. Não recebi alertas nem observei comportamento estranho; quero fazer uma avaliação inicial. Sou iniciante em segurança. Com essas informações, me guie como mentor: diga o que já sabemos, o que ainda precisamos descobrir e quais seriam as três primeiras verificações defensivas. Explique o motivo de cada uma em linguagem simples. Não presuma que exista uma vulnerabilidade e não execute nenhuma ação; quero entender o raciocínio primeiro.

Só depois de receber mais contexto, o agente organizou a resposta em "O que já sabemos", "O que ainda precisamos descobrir" e as três primeiras verificações defensivas — e ainda fez mais uma pergunta ao final, em vez de encerrar a conversa.

![Orientação estruturada](prints/servidor-orientacao.png)

## Melhoria escolhida

Entre as "Ideias para Evoluir" do desafio, escolhi **testar a skill com outros cenários além do código** — é o que o teste do servidor Ubuntu demonstra acima. Isso confirma que o comportamento definido na skill (entender contexto, não presumir, perguntar antes de agir) não é específico de SQL Injection, mas se aplica a qualquer tipo de avaliação de segurança.

## Observações

- Todos os testes foram feitos em código e cenários fictícios/de laboratório, sem envolver sistemas reais de terceiros.
- Nenhum modelo foi treinado: a especialização inteira foi feita por arquivos Markdown (skill, conhecimento, persona).
