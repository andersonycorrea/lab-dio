# DIO Agent — Segurança e AppSec

Especialização de agente de IA com **Hermes** focada em análise defensiva, usando apenas arquivos de contexto sem treinar modelos.

## O Que o Agente Faz

- Pede informações sobre o ambiente antes de sugerir comandos;
- Avalia riscos por impacto, probabilidade e severidade;
- Revisa código buscando falhas (CWE/OWASP/MITRE) sem gerar alarmes falsos;
- Explica boas práticas de proteção de forma didática.

## Organização dos Arquivos

```text
lab-dio/
├── AGENTS.md
├── agent/
│   ├── persona.md
│   └── knowledge/security-basics.md
├── skills/vulnerability-analysis/
│   ├── README.md
│   └── SKILL.md
└── docs/
    ├── app.md
    └── validacao-servidor-ubuntu.md
```

## Evidências e Testes

- **Revisão de Código:** Relatório em [app.md](./app.md) validando consultas parametrizadas e hashes Argon2id.
- **Mentoria em Servidor:** Simulação em [validacao-servidor-ubuntu.md](./validacao-servidor-ubuntu.md) provando a coleta de contexto antes da ação.

## Como Rodar

```bash
git clone https://github.com
cd lab-dio
hermes
```

