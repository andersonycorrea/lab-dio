# Análise de segurança: `app.py`

## Escopo

O repositório não tem `app.py` na raiz. A análise abaixo corresponde a `agent/knowledge/app.py`. Foi feita apenas sobre o código disponível; nenhum banco de dados ou deployment foi examinado.

## Conclusão

Não há vulnerabilidade crítica confirmada no estado atual do arquivo. A consulta ao SQLite usa parâmetros vinculados e a autenticação verifica hashes Argon2id. Não foi demonstrado um caminho de exploração pela entrada de usuário neste trecho.

## Pontos analisados

### Injeção SQL

A busca do usuário usa placeholder e passa o valor como parâmetro (`agent/knowledge/app.py:18-21`). A entrada é tratada como dado, não como parte do comando SQL. Portanto, não há evidência de SQL injection/CWE-89 neste código.

### Armazenamento e verificação de senhas

A versão anterior comparava a senha recebida diretamente com o valor da coluna `password`. Isso seria um risco sério se a coluna contivesse senhas em texto puro (CWE-256), mas o código, sozinho, não prova como os dados estavam armazenados. O banco não foi localizado nem inspecionado, então essa condição não pode ser confirmada.

Na versão atual, `hash_senha()` gera hashes Argon2id (`agent/knowledge/app.py:10-12`). O login busca o hash pelo nome de usuário e verifica a senha com Argon2id (`agent/knowledge/app.py:18-30`). Hashes incompatíveis ou senhas incorretas são recusados. Se os parâmetros do hash ficarem desatualizados, o código o recalcula após um login válido (`agent/knowledge/app.py:32-38`).

## Correções implementadas

- Mantidas consultas SQL parametrizadas.
- Substituída a comparação direta de senha pelo armazenamento e verificação de hashes Argon2id.
- Adicionada atualização de hashes antigos após autenticação válida.
- Declarada a dependência `argon2-cffi` em `agent/knowledge/requirements.txt`.

## MITRE ATT&CK

Nenhuma técnica é atribuída como achado confirmado: não foi identificada uma falha explorável no trecho atual. T1190 (Exploit Public-Facing Application) só seria pertinente se uma aplicação pública tivesse uma vulnerabilidade explorável; a exposição e o endpoint não estão demonstrados por este arquivo.

## Itens ainda a validar

- Não encontrei no repositório um fluxo de cadastro ou redefinição de senha que chame `hash_senha()`. Esses fluxos precisam armazenar o hash retornado, nunca a senha original.
- Registros legados em texto puro serão recusados pelo login atual. O script `agent/knowledge/migrate_passwords.py` foi criado para uma migração controlada, mas não foi executado: o caminho do banco não foi identificado.
- A proteção contra tentativas repetidas de login (limite de tentativas, atraso ou bloqueio) não aparece nesta função; deve ser avaliada na camada da aplicação.
- A configuração real do servidor, do firewall e do serviço web não faz parte desta análise.

## Verificação realizada

A sintaxe foi compilada e seis testes isolados passaram para o fluxo de login, cobrindo senha correta, senha incorreta, hash malformado ou legado, entrada com caracteres especiais e atualização de hash desatualizado. Esses testes usaram um banco temporário; não validam o banco nem o deployment reais.
