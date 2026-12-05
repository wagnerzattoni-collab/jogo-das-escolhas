# Jogo das Escolhas — guia para o Claude Code

Leia este arquivo inteiro antes de mudar qualquer coisa. Ele registra decisões que o Wagner (pai) já tomou depois de várias rodadas. **Não reinvente mecânicas, pontuações, textos das histórias ou o tom pedagógico sem ele pedir.**

## Quem usa e para quê

- Jogadora: filha do Wagner, 9 anos. Às vezes mente ou manipula para conseguir recompensa imediata. Na conversa direta ela responde "o certo" só para se livrar; o jogo existe para ela pensar de verdade, de fora, como **conselheira** de um personagem.
- Pais: pai e mãe usam a **Área dos pais** para ver os conselhos e reflexões dela e conversar depois, sem cobrar.
- O caderno dos pais (`docs/caderno-dos-pais.html`) tem as 5 aulas que o jogo acompanha. É material de referência, não faz parte do app.
- Idioma: tudo em **português do Brasil**. Fale com o Wagner em português e com sinceridade total (ele pede isso explicitamente; não precisa agradar).

## Decisão de plataforma (tomada em 2026-12-05)

- **PWA instalável pelo navegador.** Sem loja, sem backend, sem login.
- Dados ficam no `localStorage` do aparelho dela. **Sem sincronização** entre aparelhos (se a mãe quiser ver em outro aparelho, isso é uma decisão nova que exige backend; pergunte antes).
- Hospedagem gratuita com HTTPS (recomendado: GitHub Pages; alternativas: Netlify, Cloudflare Pages). PWA só instala via HTTPS.
- Manter **sem build step** enquanto der: HTML/CSS/JS puro. Só introduza ferramenta (Vite etc.) se o Wagner pedir ou se a separação de arquivos realmente precisar.

## Estado atual do código

- `index.html` é a v14 do jogo já convertida em **PWA (v15, 2026-12-05)**: um arquivo único (~70 KB) com todo o CSS e JS. Única dependência externa: Google Fonts.
- PWA: `manifest.webmanifest`, `sw.js` (cache offline; página com rede primeiro, demais arquivos cache primeiro), `icons/` (192, 512, maskable 512, apple-touch 180, favicon 32; desenho: caminho em Y com bolinha laranja = Vontade e amarela = Escolha), fontes Baloo 2 e Nunito do Google Fonts (o `sw.js` guarda no cache na primeira abertura com internet, depois funcionam offline). O registro do service worker fica num `<script>` no fim do `index.html` e é ignorado em `file://`.
- **Ao mudar qualquer arquivo do jogo, aumente `VERSAO` em `sw.js`**, senão o celular continua com a versão antiga em cache. Arquivo novo precisa entrar na lista `ARQUIVOS`.
- Testado em Chrome: instalável (sem erros de instalabilidade), funciona offline, sem erros no console.
- `.nojekyll` existe para o GitHub Pages servir os arquivos como estão.
- Tudo dentro de uma IIFE. Renderização por template string: `render()` escolhe a função da tela por `G.screen`, joga o HTML em `#app` e chama `bind()` para ligar os eventos (`data-go`, `data-act`, `data-ep`, `data-yn`, `data-why`, `data-sug`, `data-rep`, `data-mer`, `data-rew`...).
- Telas: `intro, create, learn, map, plan, why, sug, decide, later, repair, merece, score, final, parents, pin`.

## Chaves de save (localStorage) — NÃO renomear sem migração

| Chave | Conteúdo |
|---|---|
| `jogo-escolhas-v2` | Estado do jogo `G` (personagem, poderes, segredos, log, reflexões, tela atual). `G.v = 3`. Há bloco de compatibilidade para saves antigos (5 histórias → 8). |
| `jogo-escolhas-pais-v1` | `{pin, rew}`: senha de 4 dígitos e textos das recompensas reais por nível. |
| `jogo-escolhas-historico-v1` | Até 20 temporadas arquivadas (log, reflexões, pontos). |

Ela já pode ter progresso salvo no navegador. **Ao publicar em outro endereço (GitHub Pages), o localStorage do artifact antigo não vem junto** — isso é esperado; avise o Wagner em vez de tentar "migrar".

## Mecânica (formato conselheira)

1. Ela cria um amigo ou amiga (nome, sexo, cabelo, pele, roupa). Textos usam `{n}` (nome) e `[[feminino|masculino]]`, resolvidos por `N()`.
2. Tela "As duas vozes" (Vontade x Escolha) antes da história 1.
3. Cada história: o personagem **já decidiu um plano** e pergunta "Você vê problema?" → SIM/NÃO → **por quê** (motivo boa/ok/fraca) → **sugestão** (certa/meia/esperta=atalho) → o personagem age → "Algum tempo depois" (segredos podem ser descobertos) → reparação se houver descoberta → pergunta "mereceu?" + texto livre (sem pontos) → placar.
4. Ordem das opções é embaralhada a cada história.

### As 8 histórias (Temporada 1, numeradas como Aula 1–8 no mapa)

| # | Título | Tipo | Personagem ouve? |
|---|---|---|---|
| 1 | O jogo novo | quer o atalho | sim |
| 2 | O troco a mais | **quer fazer o certo** | — |
| 3 | O cofrinho | quer o atalho | sim |
| 4 | O bombom da festa | **quer fazer o certo** | ignora atalho |
| 5 | Só mais um pouquinho | quer o atalho | **não** |
| 6 | A festa do pijama | quer o atalho | sim |
| 7 | A nota baixa | **quer fazer o certo** | — |
| 8 | O vaso da sala | quer o atalho | **não** |

- Nas histórias "quer fazer o certo" (`kind:'bom'`), a resposta forte é **NÃO ver problema**. Se ela aconselhar o atalho, o personagem segue no troco e na nota baixa (vira segredo descobrível e conta como apoio dela) e ignora no bombom.
- Nas histórias 5 e 8 o personagem ignora até o bom conselho (lição: nem sempre ouvem você).

### Dois placares separados (importante)

- **Avaliação dela** (`G.stats`, a/v/r/c, 0–20 cada, começa em 5): mede a qualidade do conselho. Soma 20 no início, até 52. **Ela não vê.** Só aparece na Área dos pais. Níveis com recompensas reais editáveis pelos pais: Bronze 31, Prata 39, Ouro 46, Diamante 52. Apoiar mentira que é descoberta: −2 em Confiança.
- **Poderes do personagem** (`G.fs`, 0–10 cada): Freio da Vontade (autocontrole), Olho no Amanhã (visão de futuro), Assumir o que Fiz (responsabilidade), Pote da Confiança (bolinhas 0–10). É o que ela vê. Prêmios do personagem pela soma (máx. ~33 na prática): Bronze 21 sobremesa, Prata 25 filme, Ouro 28 parque, Diamante 32 acampar.
- **Amor dos pais**: barra sempre cheia, nunca diminui. Decisão pedagógica central; não mexer.

### Segredos e confiança

- Quando o personagem segue o plano errado, ganha **pontos frágeis** (listrados) que contam no painel mas **não** nos prêmios, e cria um segredo.
- A cada "Algum tempo depois", cada segredo aberto pode aparecer (chance 40%, +15% por segredo extra, máx. 85%). Quem descobre: pais → Pote vai a **zero** e Assumir −1; professora/adulto → Pote −4, Assumir −1; alguém contou → Pote −3.
- **Caminho da reparação** (inspirado em Hellinger: dar e receber, pertencimento, assumir o próprio peso; sem parte transgeracional ou hierarquia): opção boa +3 Pote/+2 Assumir, meia +1/+1, fraca nada. "Esperar o tempo passar não enche o pote."
- Status da família pelo Pote: ≥7 "em paz e feliz", ≥4 "perdoando", <4 "muito brava".
- **Conversa de domingo** (final da temporada): segredos restantes aparecem. Se ela deu bom conselho naquela história, vira **confissão** (Pote −1 só); senão, os pais descobrem.

### Área dos pais

- Acesso escondido: **5 toques no título** da tela inicial em até 2,5 s. Senha de 4 dígitos criada no primeiro acesso.
- Mostra tabela por história (viu problema, motivo, sugestão, o que o personagem fez, mereceu?, reparação, texto dela), temporadas anteriores, avaliação, editor das recompensas, troca de senha, zerar jogo (com confirmação em dois cliques; histórico só some se marcar a caixa).
- "Jogar de novo" arquiva a temporada e não apaga o histórico.

## Problemas conhecidos (sinceros)

- A senha dos pais fica em texto puro no localStorage. Para uma criança de 9 anos é suficiente; não vale complicar.
- `docs/` (caderno dos pais) não precisa ir para o site publicado.
- Arquivo único grande: ok por enquanto. Se for dividir, faça em `index.html` + `styles.css` + `js/` (dados das histórias em `js/historias.js`), sem mudar comportamento, e teste os saves antigos.

## Roteiro

1. ~~PWA: manifest, ícones, service worker, fontes locais~~ (feito em 2026-12-05).
2. Publicar no GitHub Pages (ver README). Se o repositório for público, o código fica visível, mas os dados dela não, porque ficam no aparelho. Repositório privado com Pages exige plano pago.
3. Guiar a instalação no celular dela (Android: Chrome → "Instalar app"; iPhone: Safari → Compartilhar → "Adicionar à Tela de Início").
4. Depois, só o que o Wagner pedir. Ideia forte: exportar/importar backup do progresso em arquivo na Área dos pais (os dados só existem no aparelho). Outras: Temporada 2, som.

## Regras de trabalho

- Mudou texto de história, pontuação ou nível? Pergunte antes. São decisões pedagógicas do pai.
- Preserve o tom: sem sermão, sem humilhar, consequências naturais, amor incondicional.
- Teste no celular (tela estreita ~360px) e com `prefers-reduced-motion`.
- Nunca apague as chaves de save em migrações; leia o formato antigo e converta.
