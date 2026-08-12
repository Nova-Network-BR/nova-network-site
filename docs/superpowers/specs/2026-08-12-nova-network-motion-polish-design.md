# NOVA Network — movimento e refinamento visual (design)

## Contexto

O site (`index.html`, publicado em https://nova-network-br.github.io/nova-network-site/)
já passou por spec → plano → implementação subagent-driven → revisão final, com um bug
crítico de scroll corrigido (ver `2026-08-11-nova-network-manifesto-design.md`). Esta é
uma segunda rodada, incremental, sobre o mesmo arquivo — não um redesign.

O usuário pediu para usar as referências de design (`referencias-design/`, 9 repositórios
"awesome" clonados) e os pacotes instalados via npm (`daisyui-npm`, `phosphor-icons-npm`,
`motion-npm`) para melhorar a página. Decisão explícita do usuário: manter a arquitetura
atual — arquivo único, sem build, sem dependência externa. Os pacotes não entram como
dependência de runtime; servem só como referência de técnica/inspiração, portada à mão
para CSS/JS puro dentro do arquivo existente.

Foco escolhido pelo usuário: **Aprovação B** — movimento sutil + refinamento visual geral,
com um toque de assinatura (o barco de papel ganha uma animação ambiente), mantendo o tom
sério e contido do manifesto (rejeitada a versão mais ousada/"premiada", Aprovação C).

## Restrições herdadas (não mudam)

- Arquivo único autocontido, sem build, sem dependência externa.
- Conteúdo continua manifesto-only: nenhuma seção nova (mapa, programas, contato, login).
- `#motif-layer` continua `position:fixed; inset:0; overflow:hidden;` sem alteração — é a
  correção do bug crítico de scroll da rodada anterior. Qualquer animação do barco deve
  ser só `transform` no próprio `#boat-motif` (elemento filho), nunca em `#motif-layer`
  ou `body` — `transform` não afeta `scrollWidth`/layout, então não reabre o bug.
- As correções de acessibilidade já feitas (o `<h1>`, o `aria-label` localizado, as
  guardas de `localStorage`) permanecem intactas.
- `prefers-reduced-motion: reduce` já existe no CSS (`@media (prefers-reduced-motion:
  reduce){ *{ transition:none !important; } }`) mas hoje é inerte — nesta rodada ele
  passa a desligar de fato toda animação nova (ver seção própria abaixo).

## 1. Movimento

- **Entrada do manifesto**: os parágrafos do bloco de idioma visível entram com fade
  (opacity 0→1) + leve subida (`translateY(8px)→0`), em cascata: 0s, 0.08s, 0.16s, 0.24s
  de atraso entre o 1º e o 4º parágrafo, cada transição levando 0.5s — reveal completo em
  ~0.74s. Só o bloco que fica visível no carregamento anima; o bloco oculto não anima até
  ser alternado (ver item seguinte).
- **Troca de idioma**: a troca abrupta atual (`hidden` instantâneo) passa a ser um
  crossfade — o bloco visível esmaece (~150ms) antes da troca, o novo bloco surge
  (~150ms) depois. Duração total da transição: ~300ms, perceptível mas rápida.
- **Barco de papel**: ganha um balanço ambiente contínuo — leve translação vertical e
  rotação (poucos pixels/graus), ciclo de 8–12s, laço infinito, com curva de aceleração
  suave (ease-in-out) para não parecer mecânico. Aplicado exclusivamente ao `#boat-motif`
  via `transform` (ver restrição acima).
- **`prefers-reduced-motion: reduce`**: desliga as três animações acima por completo —
  parágrafos aparecem já no estado final (sem fade/subida), a troca de idioma volta a ser
  instantânea (comportamento atual), e o barco fica estático. Nenhuma dessas três
  experiências depende de movimento para ser compreendida, então desligar é seguro.

## 2. Refinamento visual

- **Contraste tipográfico**: a frase de abertura do manifesto ganha um tamanho
  perceptivelmente maior que o corpo (hoje ambos usam o mesmo `clamp(1.15rem,2.4vw,
  1.6rem)`, distinguidos só por peso/cor) — abertura sobe para algo como
  `clamp(1.4rem,3.2vw,2rem)`, o corpo desce ligeiramente para equilibrar a página como um
  todo. Valores finais ajustados durante a implementação, com captura de tela para
  conferir o equilíbrio visual (mesmo processo já usado na rodada anterior).
- **Escala de espaçamento**: hoje o espaçamento é uma mistura ad hoc de `vh`/`rem`/`em`.
  Passa a existir um pequeno conjunto de tokens de espaçamento (ex.: `--space-xs`,
  `--space-sm`, `--space-md`, mantendo o `clamp` de altura de viewport já existente para
  o espaçamento maior/responsivo), aplicados de forma consistente no cabeçalho, no
  parágrafo e no espaçamento geral do `body`.
- **Filete divisor**: uma linha horizontal fina e curta (usando o token `--rule` já
  existente), centralizada, entre o cabeçalho e o manifesto — recurso editorial de
  estrutura discreta, sem adicionar conteúdo novo.
- **Silhueta do barco**: o path SVG atual (`#boat-motif`, dois `<path>` formando um
  losango + triângulo) lê mais como forma geométrica abstrata do que como barco. Ajuste
  leve na curva do casco para ficar mais legível como um barquinho de papel, mantendo a
  mesma paleta (`--nova-mid`/`--nova-sky`) e o mesmo espírito minimalista. Coordenadas
  finais ajustadas durante a implementação com verificação visual.

## Fora de escopo

- Ícones (Phosphor) — o usuário não pediu nesta rodada.
- DaisyUI, Motion.js ou qualquer outra dependência de runtime — os pacotes instalados
  servem só de referência/inspiração, não entram no HTML.
- Qualquer conteúdo novo (mapa de alumni, lista de programas, contato, login) — continua
  fora de escopo, herdado da spec anterior.
- Mudança de arquitetura (build step, múltiplos arquivos, framework).

## Abordagem técnica

- Tudo inline no mesmo `index.html` já existente: novas regras `@keyframes`/`transition`
  no `<style>`, e um pequeno ajuste na função `setLang` (arquivo atual, linhas 161–170)
  para sequenciar o crossfade em vez de alternar `hidden` de forma síncrona — a chamada
  inicial de carregamento (linha 176) não deve animar, só as trocas feitas pelo clique no
  botão.
- Nenhum arquivo novo, nenhuma dependência nova, nenhuma mudança de build.
