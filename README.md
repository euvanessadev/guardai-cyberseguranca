# GuardAI: Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades

Projeto desenvolvido no bootcamp da **DIO**, no qual transformo o **DIO Agent** (rodando sobre o **Hermes**) em um mentor de cibersegurança, capaz de analisar vulnerabilidades e propor correções da mesma forma que um profissional de AppSec faria.

## 🎯 Objetivo

Especializar um agente de IA já existente — sem treinar modelo algum — apenas por meio de arquivos Markdown (persona, conhecimento e skills), para que ele seja capaz de:

- Identificar uma vulnerabilidade de **SQL Injection** em um formulário de login
- Explicar o risco e o funcionamento do ataque
- Propor e validar a correção via **consulta parametrizada**
- Atuar com uma persona ajustada de especialista em segurança de aplicações (AppSec)

## 🧰 Ferramentas utilizadas

- **Hermes** — framework/runtime usado para rodar o DIO Agent localmente
- **DIO Agent** — repositório-base do agente, já pronto, especializado apenas via Markdown
- **Markdown** — usado para criar persona, base de conhecimento e skills, sem fine-tuning
- Ambiente de teste com **login vulnerável a SQL Injection** (exemplo didático)

## 📂 Trilha de conteúdo do curso

1. Conhecendo o DIO Agent
2. Instalando o Hermes e Explorando o Projeto
3. Construindo o GuardAI Especialista em AppSec
4. Criando uma Extensão de Segurança Personalizada
5. Ensinando Fundamentos de Segurança ao GuardAI
6. Entendendo o Desafio

## 🛠️ Etapas realizadas

1. **Instalação do ambiente**
   - Clonagem do repositório-base do DIO Agent
   - Instalação e configuração do Hermes
   - Execução local do agente para validar o funcionamento padrão

2. **Criação da persona GuardAI**
   - Definição, em Markdown, de uma persona de especialista em AppSec (`skills/appsec-specialist.md`)
   - Ajuste de tom, prioridades e forma de resposta do agente diante de vulnerabilidades

3. **Construção da skill de análise de vulnerabilidades**
   - Criação de uma base de conhecimento em Markdown (`skills/vulnerability-analysis-skill.md`)
   - Conteúdo cobrindo: identificação de SQL Injection, impacto, e boas práticas de correção

4. **Teste prático com login vulnerável**
   - Reprodução de um formulário de login com consulta SQL concatenada diretamente (vulnerável)
   - Submissão de payload de SQL Injection para demonstrar o bypass de autenticação
   - Arquivos de exemplo em `examples/login-vulnerable.md` e `examples/login-fixed.md`

5. **Correção guiada pelo GuardAI**
   - O agente analisa o código vulnerável e sugere a correção
   - Implementação da correção utilizando **consulta parametrizada (prepared statements)**
   - Nova tentativa de ataque validada como bloqueada

6. **Extensão personalizada de segurança**
   - Criação de uma extensão/skill adicional ensinando o GuardAI a reconhecer outros padrões de vulnerabilidade (ex: ausência de sanitização de entrada)

## 📸 Evidências

As capturas de tela da análise conduzida pelo GuardAI estão na pasta `docs/` (prints da interação do agente identificando a vulnerabilidade, explicando o risco e validando a correção).

## 📚 Principais aprendizados

- É possível especializar um agente de IA apenas com arquivos de contexto (Markdown), sem necessidade de treinar ou ajustar pesos de modelo
- SQL Injection continua sendo uma das vulnerabilidades mais comuns e críticas em aplicações web (OWASP Top 10)
- Consultas parametrizadas são a forma mais eficaz e recomendada de mitigar esse tipo de ataque
- Agentes de IA bem configurados podem atuar como um "primeiro nível" de revisão de segurança, apoiando (mas não substituindo) times de AppSec

## 📜 Finalidade

Repositório com finalidade exclusivamente **educacional**, desenvolvido no contexto do bootcamp de Cibersegurança/IA da DIO (Digital Innovation One).

---

**Autor:** [seu nome aqui]
**Bootcamp:** GuardAI — Agente Inteligente para Cibersegurança — DIO
**Projeto:** GuardAI: Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades
