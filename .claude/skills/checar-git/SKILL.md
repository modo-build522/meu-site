---
name: checar-git
description: Revisa o estado do git ao terminar uma funcionalidade. Mostra o git status, resume o que mudou, sugere uma mensagem de commit em português e pergunta se o usuário quer fazer commit e push. Use sempre que uma funcionalidade for concluída, ou quando o usuário pedir para "checar o git", "ver o que mudou" ou "preparar um commit".
---

# Checar git

Use esta skill sempre que terminarmos uma funcionalidade.

## Regra principal

**Nunca faça `git commit` nem `git push` sem perguntar antes e receber um "sim" claro do usuário.** Mesmo que pareça óbvio, sempre pergunte. A aprovação vale só para aquele commit/push; na próxima vez, pergunte de novo.

## Passos

1. **Ver o estado do repositório**
   - Rode `git status` para ver arquivos modificados, novos e removidos.
   - Rode `git diff` (e `git diff --staged`, se houver algo no stage) para entender as mudanças.
   - Rode `git branch --show-current` para saber em qual branch estamos.
   - Se não houver nenhuma mudança, avise o usuário e pare aqui.

2. **Resumir o que mudou**
   - Escreva um resumo curto, em português, em linguagem simples.
   - Liste os arquivos alterados e, para cada um, uma frase sobre o que mudou.
   - Avise se aparecer algo que não deveria ir para o commit (por exemplo `.env`, senhas, chaves, arquivos muito grandes ou temporários).

3. **Sugerir uma mensagem de commit**
   - Em português, curta (até ~50 caracteres na primeira linha), no imperativo ou descritiva, no mesmo estilo dos commits anteriores (veja `git log --oneline -5`).
   - Exemplo: `Adiciona formulário de contato`.

4. **Perguntar ao usuário**
   - Pergunte se ele quer:
     - fazer commit com a mensagem sugerida (ou com outra mensagem que ele preferir);
     - fazer push depois do commit;
     - ou não fazer nada agora.
   - Espere a resposta. Não execute nada antes disso.

5. **Só depois da confirmação**
   - Se o usuário aprovar o commit: adicione os arquivos certos (`git add <arquivos>`, evitando arquivos sensíveis) e faça o commit com a mensagem combinada.
   - Se o usuário aprovar o push: rode `git push` (use `git push -u origin <branch>` se a branch ainda não existir no remoto).
   - Mostre o resultado de cada comando. Se algo der errado, explique o erro e não tente "forçar" (nada de `--force`).
