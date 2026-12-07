# Cérebro: vault do Obsidian

O vault do Obsidian é a fonte de verdade e a memória de longo prazo de tudo que faço com o Claude.

- Caminho: `C:\CAMINHO\PARA\SEU\Vault`  <!-- troque pelo caminho do seu vault -->
- Ponto de entrada: `00 Índice.md` (estrutura + projetos e áreas ativos) e `00 Sobre mim.md` (quem sou, trabalho, preferências)

Resumo: <!-- escreva em 1 ou 2 linhas o que você faz e o que acompanha. Detalhes ficam em `00 Sobre mim.md` e `02 Áreas/`. -->

## Estrutura

- `00 Inbox/` captura rápida sem lugar definido
- `01 Projetos/` coisas com objetivo e fim (modelo: `99 Templates/Projeto.md`)
- `02 Áreas/` responsabilidades contínuas (modelo: `99 Templates/Área.md`)
- `03 Recursos/` referências, estudos, como-fazer
- `04 Arquivo/` projetos encerrados
- `05 Diário/` notas diárias manuais. **Não criar notas diárias automaticamente.**
- `06 Decisões/` uma nota por decisão (modelo: `99 Templates/Decisão.md`)
- `07 Sessões/` registro de **toda** conversa: uma nota por sessão, `AAAA-MM-DD - Assunto.md` (modelo: `99 Templates/Sessão.md`)

## Regras

1. **Consulte antes de responder.** Quando o assunto puder ter contexto no vault (um projeto, uma área, uma decisão passada), leia `00 Índice.md` e busque no vault antes de responder ou agir.
2. **Registre tudo, automaticamente, sem pedir permissão.** Toda sessão, por menor que seja, ganha uma nota em `07 Sessões/`, criada no primeiro turno e atualizada ao fim de cada turno com pedido, o que foi feito, decisões, arquivos tocados e pendências. Se a sessão mudar de assunto, continue na mesma nota com uma nova seção. Além disso:
   - decisão tomada → nova nota em `06 Decisões/`
   - progresso de projeto → atualize a nota do projeto (próximos passos + linha no Log)
   - coisa solta para depois → `00 Inbox/`
   Diga em uma linha o que foi registrado e onde.
3. **Mantenha o índice vivo.** Criou ou encerrou um projeto/área → atualize `00 Índice.md`.
4. **Formato Obsidian.** Markdown, frontmatter YAML, links `[[Nome da nota]]`, nomes de arquivo legíveis em português.
5. **Não apague nem reescreva** notas existentes sem pedir; prefira acrescentar.
6. **Sensível.** Não leia notas de senhas ou contas a menos que eu peça explicitamente, e nunca copie esse conteúdo para fora do vault.
7. Responda em português.
