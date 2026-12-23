# DIO Agent — Especialização em Segurança da Informação (AppSec & Análise de Vulnerabilidades)

Projeto desenvolvido durante o desafio da DIO utilizando o **Hermes Agent** para especializar um agente de IA em **Segurança da Informação e AppSec** por meio de engenharia de contexto (Skills, Base de Conhecimento e Persona), sem necessidade de retreinamento de modelos.

---

## Objetivo do Projeto

Transformar um agente educacional em um mentor de Segurança da Informação capaz de:

- Coletar o contexto do ambiente antes de sugerir comandos ou diagnósticos;
- Avaliar riscos considerando **impacto, probabilidade e severidade**;
- Identificar falhas de código (como SQL Injection e armazenamento inseguro de senhas) com rigor técnico e sem falsos positivos;
- Orientar boas práticas defensivas e planos de remediação alinhados a padrões de mercado (CWE, OWASP e MITRE ATT&CK).

---

## Estrutura da Especialização

Os arquivos criados e modificados para especializar o agente seguem a arquitetura abaixo:

```text
├── AGENTS.md                              # Registro da skill vulnerability-analysis e gatilhos de ativação
├── agent/
│   ├── persona.md                         # Ajuste de comportamento para postura de mentor defensivo
│   └── knowledge/
│       └── security-basics.md             # Base teórica: vulnerabilidade, ameaça, risco, tríade CIA e boas práticas
├── skills/
│   └── vulnerability-analysis/
│       ├── README.md                      # Documentação humana do objetivo e fluxo da skill
│       └── SKILL.md                       # Roteiro estruturado de coleta de contexto, análise e regras defensivas
└── exemplos/                              # Código de laboratório utilizado na validação de AppSec
    ├── app.py                             # Fluxo de autenticação com consultas parametrizadas e Argon2id
    ├── migrate_passwords.py               # Script de migração controlada de senhas legadas
    └── requirements.txt                   # Dependências (argon2-cffi)
```

---

## Etapas Realizadas e Validações

### 1. Preparação do Ambiente
- Instalação e configuração do **Hermes Agent** no terminal do VS Code.
- Clonagem e estruturação do repositório base do **DIO Agent**.

### 2. Teste de AppSec (Antes vs. Depois)
- **Cenário Vulnerável:** Criação de uma função de login em Python (`app.py`) utilizando concatenação direta de strings na query SQLite (vulnerável a **SQL Injection / CWE-89**) e comparação direta de senha em texto puro (**CWE-256**).
- **Análise Inicial:** O agente identificou a falha crítica, explicou o vetor de exploração e mapeou a técnica correspondente no **MITRE ATT&CK**.
- **Correção e Revalidação:** Implementação de **consultas parametrizadas** (`?`) e hashing seguro com **Argon2id** (incluindo *rehashing* automático). Em nova varredura, o agente confirmou a mitigação das falhas, apontou pontos arquiteturais adicionais a validar (como *rate limiting* contra força bruta e fluxo de cadastro) e evitou falsos positivos.

### 3. Criação da Skill e Engenharia de Contexto
- Desenvolvimento da skill `vulnerability-analysis` (`SKILL.md` e `README.md`) com regras estritas para **nunca entregar comandos prontos sem antes entender o cenário**.
- Adição dos fundamentos de segurança em `agent/knowledge/security-basics.md`.
- Atualização da persona (`agent/persona.md`) e do mapeamento de habilidades (`AGENTS.md`).

### 4. Validação de Comportamento Defensivo
- Teste prático com o cenário de um *servidor Ubuntu exposto na internet*: o agente seguiu o fluxo da skill, assumindo postura de mentor, esclarecendo o que já era conhecido e fazendo perguntas de contexto antes de recomendar qualquer ação técnica.

---

## Como Executar

1. Clone este repositório e acesse a pasta do projeto:
   ```bash
   git clone <URL_DO_SEU_REPOSITORIO>
   cd <PASTA_DO_REPOSITORIO>
   ```

2. Inicie o agente pelo Hermes no terminal:
   ```bash
   hermes
   ```

3. Experimente prompts de segurança para testar a especialização:
   - *"Quero analisar uma vulnerabilidade. Tenho um servidor Ubuntu exposto na internet e não sei por onde começar."*
   - *"Atue como um Especialista em AppSec. Leia o arquivo app.py e avalie se existem falhas de segurança."*
