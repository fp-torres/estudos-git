# Fluxo com branches e pull requests

1. Atualizar a `main` local: `git switch main && git pull`.
2. Criar uma branch curta para a tarefa: `git switch -c feat/nome-da-tarefa`.
3. Fazer commits pequenos, cada um com uma mudança só.
4. Enviar a branch: `git push -u origin feat/nome-da-tarefa`.
5. Abrir o pull request descrevendo o que mudou e como testar.
6. Depois da revisão, juntar na `main` e apagar a branch.
