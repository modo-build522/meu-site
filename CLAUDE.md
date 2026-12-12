# Meus hábitos

Página web simples para listar hábitos. Sem build, sem servidor, sem dependências.

## Estrutura de pastas

```
meu-site/
├── index.html                      # a página inteira: HTML, CSS (<style>) e JavaScript (<script>)
├── README.md                       # descrição do projeto e como usar
├── CLAUDE.md                       # este arquivo
└── .claude/
    ├── settings.json               # permissões do projeto (comandos git liberados)
    └── skills/
        └── checar-git/SKILL.md     # skill para revisar o git e preparar commits
```

## Regras de trabalho

- Todo texto que aparece na página fica em **português do Brasil**.
- Use só **HTML, CSS e JavaScript puro**. Nada de bibliotecas, frameworks, CDNs ou ferramentas de build.
- **Toda mudança termina com uma lista do que testar no navegador**: passos curtos e concretos (o que clicar, o que digitar, o que deve aparecer).
- **Mensagens de commit em português**, no imperativo/descritivo e curtas (ex.: "Adiciona rodapé à página").

## Como testar

1. Abra o `index.html` direto no navegador (duplo clique, ou `open index.html` no terminal).
2. Depois de cada alteração, recarregue a página (Cmd+R).
3. Siga a lista de testes que acompanha a mudança.
4. Abra o console do navegador (Cmd+Option+J no Chrome, Cmd+Option+C no Safari) e confira que não há erros em vermelho.
