# NOVA Network — página-manifesto (design)

## Contexto

A NOVA Network é uma ONG de alumni engagement para ex-participantes de programas de
intercâmbio do Departamento de Estado dos EUA (IVLP, YLAI, Humphrey, OneBeat, YA, entre
outros). Posicionamento central, fornecido pelo usuário:

> Building an independent, transnational network where ideas and connections outlast
> institutions and government administrations.
>
> At NOVA, my work is about creating space beyond programs, borders, and political
> cycles, bringing people together through shared values, curiosity, and purpose to turn
> exchange experiences into lasting collaboration, leadership, and real-world impact.
>
> NOVA is not just about launching another network.
>
> It's about creating safe, open spaces for ideas to grow and communities to form —
> spaces designed to endure independently of administrations, institutions, or
> political spectrums.

Restrição importante: a NOVA Network é organizacionalmente independente do trabalho do
usuário na Missão Diplomática (embaixada dos EUA). Nenhum conteúdo, dado ou material da
pasta `missao-diplomatica/` do Google Drive do usuário deve alimentar este site — só
material já público (ex.: o mapa de alumni existente, `mapa_alumni_ivlp.html`, que não
está incluído nesta primeira versão, mas pode informar decisões futuras).

## Objetivo desta primeira versão

Uma página-manifesto pública e enxuta: sem login, sem funcionalidade de rede social,
sem diretório de alumni. O objetivo é apresentar a missão da NOVA ao mundo — alumni,
parceiros institucionais, universidades, Departamento de Estado — com credibilidade e
identidade visual próprias, não ligadas a nenhum governo ou instituição.

## Conteúdo e estrutura

Página única (sem rolagem longa), com:

1. **Cabeçalho** — logo da NOVA (redemoinho azul + wordmark "NOVA") e um alternador de
   idioma (PT/EN) ao lado do wordmark, no mesmo grupo centralizado do cabeçalho (não
   isolado num canto — decisão de implementação aprovada pelo usuário após ver o
   resultado no PR: lê melhor como um único bloco coeso).
2. **Manifesto** — o texto de missão do usuário (ver acima), em quatro blocos/parágrafos
   curtos, traduzido para as duas versões de idioma. Este é o conteúdo central da
   página.
3. **Rodapé** — discreto: nome "NOVA Network" e ano. Sem e-mail/contato nesta versão —
   informação de contato não faz parte do conteúdo aprovado para esta fase (ver "Fora
   de escopo").

Fora de escopo nesta versão (não incluir): mapa de alumni embutido, lista de programas
cobertos, formulário de contato, área de membros/login. Podem ser propostos como v2 em
sessão futura.

## Identidade visual

Ancorada na logo fornecida pelo usuário (redemoinho azul estilizado + wordmark "NOVA",
sobre fundo texturizado de barquinhos de papel de origami em tons de azul).

- **Paleta**: derivada da logo — um azul profundo como cor de base (texto/fundo escuro
  ou detalhes), um azul mais claro (tom "céu"/água) como destaque, sobre branco
  quente/tom de papel como fundo principal. Paleta completa (hexadecimais exatos) a
  definir durante a implementação, com tokens para os dois temas (claro/escuro), como de
  costume neste tipo de página.
- **Motivo gráfico**: o barco de papel (dobra/origami) usado como elemento gráfico sutil
  — pode aparecer como textura de fundo discreta, uma pequena ilustração vetorial, ou
  detalhe decorativo perto do manifesto. Não deve competir com o texto.
- **Tipografia**: uma serifada com peso aplicada ao manifesto inteiro (não só à
  abertura), transmitindo permanência de ponta a ponta do texto — decisão de
  implementação aprovada pelo usuário após ver o resultado no PR — pareada com uma
  sans-serif limpa para a interface (alternador de idioma, rodapé). A abertura do
  manifesto se distingue do restante por peso e cor (tom mais profundo da paleta), não
  pela troca de família tipográfica.

## Abordagem técnica

- Um único arquivo HTML autocontido — sem framework, sem build step, sem dependência
  externa (mesmo padrão já usado nos outros projetos do usuário nesta sessão: BH 3D,
  Brasília 3D). Deve abrir diretamente no navegador sem servidor.
- Alternador de idioma implementado em JavaScript simples: os dois textos (PT e EN)
  vivem no mesmo HTML; o alternador troca qual bloco está visível (ou o conteúdo
  exibido), sem duplicar a página nem recarregar.
- Sem backend, sem CMS, sem formulário funcional nesta versão.
- Hospedagem/domínio: decisão explicitamente adiada pelo usuário. O entregável desta
  fase é o arquivo HTML; onde publicar (GitHub Pages, domínio próprio novanetwork.club,
  etc.) fica para depois.

## Fora de escopo (explícito)

- Mapa de alumni, lista de programas, formulário de contato, login/área de membros —
  adiados para uma v2 futura, não fazem parte desta spec.
- Configuração de domínio/hospedagem — adiada; entrega é o arquivo HTML.
- Qualquer conteúdo, dado pessoal ou material vindo da pasta `missao-diplomatica/` do
  Google Drive do usuário.
