# Cérebro no Obsidian para o Claude

Um vault modelo do [Obsidian](https://obsidian.md) que vira a **memória de longo prazo** do [Claude Code](https://claude.com/claude-code). Com ele, o Claude:

- lê quem você é e o que está fazendo antes de responder;
- registra **toda conversa** numa nota em `07 Sessões/`;
- guarda cada decisão em `06 Decisões/`, com contexto e motivo;
- atualiza os projetos (próximos passos e log) e o índice sozinho.

Resultado: você não precisa explicar tudo de novo a cada conversa, e tem um histórico pesquisável do que fez.

## O que vem aqui

```
vault/                     ← abra esta pasta no Obsidian
├── 00 Índice.md           ← ponto de entrada (estrutura + projetos e áreas ativos)
├── 00 Sobre mim.md        ← preencha: quem você é e como quer que o Claude trabalhe
├── 00 Inbox/              ← captura rápida
├── 01 Projetos/           ← coisas com objetivo e fim
├── 02 Áreas/              ← responsabilidades contínuas
├── 03 Recursos/           ← referências e como-fazer
├── 04 Arquivo/            ← projetos encerrados
├── 05 Diário/             ← notas diárias manuais (o Claude não mexe)
├── 06 Decisões/           ← uma nota por decisão
├── 07 Sessões/            ← uma nota por conversa com o Claude
└── 99 Templates/          ← Sessão, Decisão, Projeto, Área
claude/CLAUDE.md           ← as instruções que fazem o Claude usar o vault
```

As notas que começam com **"Exemplo -"** mostram como fica um projeto, uma decisão e uma sessão preenchidos. Apague quando quiser.

## Como usar

1. **Baixe** o repositório (botão *Code → Download ZIP*) ou clone:
   ```bash
   git clone https://github.com/yorramalessandro2-sys/cerebro-obsidian-claude.git
   ```
2. **Mova a pasta `vault`** para onde quiser guardar (pode ser numa pasta sincronizada, como OneDrive ou Google Drive) e renomeie se quiser.
3. **Abra no Obsidian:** *Abrir pasta como cofre* → escolha a pasta `vault`. Os templates já apontam para `99 Templates`.
4. **Preencha `00 Sobre mim.md`.**
5. **Instale as instruções do Claude:** copie `claude/CLAUDE.md` para o seu arquivo global do Claude Code:
   - Windows: `C:\Users\SEU-USUARIO\.claude\CLAUDE.md`
   - macOS / Linux: `~/.claude/CLAUDE.md`

   Se já existir um, cole o conteúdo no fim dele.
6. **Edite o caminho** no topo do `CLAUDE.md` para o caminho real do seu vault e escreva o resumo de uma linha.
7. No Claude Code, **adicione a pasta do vault** à sessão (ou abra a sessão nela) para o Claude conseguir ler e escrever as notas.

Pronto. Na próxima conversa, o Claude consulta o índice e cria a nota da sessão sozinho.

## Dicas

- Quer que ele não leia alguma nota (senhas, documentos)? Cite o nome dela na regra 6 do `CLAUDE.md`. Melhor ainda: não guarde senhas no vault.
- O índice é o que mantém tudo achável. Se um projeto não aparece lá, peça ao Claude para atualizar.
- Funciona com outros agentes que leem um arquivo de instruções (como `AGENTS.md`): basta copiar o mesmo texto.

## Licença

[MIT](LICENSE). Use, adapte e compartilhe.
