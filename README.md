# DefenderHackSkill

Skill do Codex para revisão defensiva de código e configuração.

Ela analisa repositórios autorizados, procura vulnerabilidades com evidência no código, explica precondições e impacto provável, prioriza correções e sugere uma forma segura de validação.

## Escopo

- Revisão estática do código e da configuração indicada pelo usuário.
- Achados com caminho/linha, mecanismo, impacto, correção, validação proposta e nível de confiança.
- Aplicável a diferentes projetos e tecnologias.

## Limites

- Não faz varredura de sistemas publicados nem envia tráfego para alvos.
- Não executa testes, aplicações, migrações, containers ou scripts sem pedido explícito.
- Não cria código para roubo de credenciais, malware, persistência, evasão, negação de serviço ou exploração de sistemas reais.
- Não expõe segredos encontrados durante a análise.

## Conteúdo

`skills/secure-code-review/SKILL.md` contém as instruções da Skill.

Depois de instalar a pasta da Skill no diretório de Skills do Codex, invoque-a com `$secure-code-review` ou peça uma revisão defensiva do repositório.
