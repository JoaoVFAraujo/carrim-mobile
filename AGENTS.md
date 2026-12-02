# Instruções para agentes

Commit, push, criação de PR, merge e deploy dependem da autorização do usuário para a operação correspondente. Esta regra não autoriza criar ou publicar um PR por conta própria.

## Fluxo obrigatório para main

1. Antes de alterar arquivos, conferir status/diffs e preservar todas as mudanças existentes. Criar uma branch separada a partir da main atualizada, com prefixo feature/ ou fix/; não usar codex/.
2. Nunca fazer commit diretamente na main nem push direto para main. Toda alteração, inclusive documentação e este AGENTS.md, deve passar por pull request de uma branch separada para main.
3. Só integrar quando não houver apontamentos pendentes, a revisão do head atual estiver concluída e os checks estiverem aprovados. Usar Create a merge commit, nunca squash. Depois, atualizar a main local e excluir somente a branch de trabalho já integrada.
4. Na entrega, informar os links dos PRs, o resultado da revisão, as correções e as validações. Distinguir merge via PR de push direto.

Autorização para integrar na main não dispensa este fluxo. Respeitar as autorizações já concedidas na conversa; esta regra não autoriza deploy.
