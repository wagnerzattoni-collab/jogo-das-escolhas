# Jogo das Escolhas — app instalável

O jogo já está pronto para virar ícone no celular e funcionar sem internet. Falta só colocar num endereço na internet (de graça) e instalar no celular dela.

| O que tem aqui | Para quê |
|---|---|
| `index.html` | O jogo. |
| `manifest.webmanifest`, `sw.js`, `icons/`, `.nojekyll` | O que faz virar app instalável e funcionar offline. |
| `CLAUDE.md` | Instruções para o Claude Code (regras do jogo, pontos, decisões). Ele lê sozinho. |
| `docs/caderno-dos-pais.html` | O caderno das aulas. Só referência, não precisa publicar. |

> Abrir o `index.html` com dois cliques mostra o jogo, mas **não** o modo app: isso só funciona num endereço `https://`.

## 1. Publicar de graça no GitHub Pages (uns 10 minutos, sem instalar nada)

1. Crie uma conta em https://github.com (se ainda não tiver).
2. Clique em **New repository** (botão verde ou o "+" no canto). Nome: `jogo-das-escolhas`. Deixe **Public**. Clique **Create repository**.
3. Na página do repositório vazio, clique no link **uploading an existing file**.
4. Abra a pasta `Documentos\jogo-das-escolhas` no Windows, selecione **tudo menos a pasta `docs`** (se não aparecer o `.nojekyll`, ligue em Exibir → Itens ocultos) e arraste para a página. Espere subir e clique **Commit changes**.
5. Vá em **Settings → Pages**. Em "Branch", escolha **main** e **/(root)**, clique **Save**.
6. Em 1 ou 2 minutos aparece o endereço, algo como `https://SEU-USUARIO.github.io/jogo-das-escolhas/`. Abra para conferir.

**Sobre o "Public":** qualquer um com o endereço consegue ver e jogar o jogo. Os dados dela (respostas, senha, histórico) **não** vão para a internet: ficam só no celular dela. Repositório privado com Pages só no plano pago do GitHub.

## 2. Instalar no celular dela

- **Android:** abra o endereço no **Chrome** → menu ⋮ → **Instalar app** (ou "Adicionar à tela inicial").
- **iPhone/iPad:** abra no **Safari** → botão Compartilhar → **Adicionar à Tela de Início**.

Depois disso, ela abre pelo ícone, em tela cheia, e funciona mesmo sem internet.

## 3. Coisas importantes (sinceras)

- **O progresso dela no jogo antigo (o link do Claude) não passa para o app.** Cada endereço guarda seus próprios dados. Ou ela termina a temporada lá antes, ou recomeça no app.
- **Os dados só existem naquele celular.** Limpar dados do navegador, desinstalar o app ou trocar de aparelho apaga tudo. Um bom próximo pedido: botão de backup na Área dos pais.
- **No iPhone**, o Safari pode apagar dados de sites que ficam semanas sem abrir. Instalado na tela de início isso é bem menos provável, mas é mais um motivo para ter backup.
- **Se mudar o jogo depois**, é preciso subir os arquivos de novo no GitHub (passo 1, item 3 em diante, substituindo). O celular pega a versão nova na próxima vez que abrir com internet.

## 4. Continuar mudando o jogo com o Claude Code

Abra o app Claude → aba **Code** → escolha a pasta `Documentos\jogo-das-escolhas`. Ou, pelo PowerShell: `irm https://claude.ai/install.ps1 | iex`, depois `cd "$HOME\Documents\jogo-das-escolhas"` e `claude` ([guia oficial](https://code.claude.com/docs/en/quickstart)).

Pedidos que fazem sentido:

> Leia o CLAUDE.md. Adicione na Área dos pais um botão para salvar o progresso num arquivo e outro para carregar esse arquivo. Não mude histórias nem pontuação.

> Me ajude a publicar as mudanças no GitHub Pages usando git, para eu não precisar arrastar arquivos.

Vá um passo por vez e teste cada um. O Claude Code pede permissão antes de mudar arquivos ou rodar comandos; na dúvida, pergunte "por quê?".
