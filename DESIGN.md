# DESIGN.md — VIZZU Personalização de Lojas

> Referência de identidade visual e princípios de design deste projeto. Leia antes de alterar a página de vendas.

## Nicho e Público
- **Nicho**: personalização visual de lojas virtuais, com foco em lojistas da FacilZap.
- **Público-alvo**: lojistas que já vendem ou estão montando a loja, mas percebem aparência genérica, catálogo desorganizado ou baixa confiança visual. A decisão é cuidadosa e depende de clareza de escopo e segurança no processo.
- **Tom de voz**: direto, profissional e acessível; sem jargão, pressão artificial ou promessas de faturamento.

## Paleta de Cores
- **Primária**: `#11120F` — fundos de alto contraste e texto principal.
- **Accent/CTA**: `#C8FF3D` — reservada para botões, plano recomendado e pontos de decisão.
- **Neutra/base**: `#F2F1E9` — fundo editorial e áreas de respiro.
- **Apoio**: `#FFFFFF`, `#D8D8CE`, `#6F716A`.
- **Regra de uso**: o verde-limão não é usado em texto corrido; identifica ação, seleção e progresso.

## Tipografia
- **Display/Headlines**: General Sans, 600.
- **Corpo**: General Sans, 400/500.
- **Acentos/labels**: General Sans, 600, caixa alta e tracking amplo.
- **Escala**: H1 `clamp(3.2rem, 8.8vw, 8.6rem)` / H2 `clamp(2.2rem, 5vw, 4.8rem)` / H3 `1.35rem` / Body `1rem` / Small `.78rem`.

## Princípios de Layout
- Composição editorial assimétrica no desktop e prioridade linear no mobile.
- Grid máximo de 1200px, espaçamento base de 8px e seções entre 80px e 144px.
- Alternância de densidade: hero amplo → prova visual escura → argumento claro → planos → processo escuro → FAQ claro.
- Bordas de 1px, raios entre 18px e 32px; sombra apenas em mockups que representam a loja.

## Elementos de Assinatura
- Molduras de “vitrine” com barra de navegador, cards de produto e etiquetas numeradas.
- Recortes côncavos nas transições de blocos, reinterpretando a referência como módulos que se encaixam.
- Números grandes e trilhos horizontais para comunicar evolução do visual ao catálogo completo.

## Animação e Interação
- **Princípio geral**: toda animação revela conteúdo ou confirma uma ação.
- **Entrada de seções**: fade + translate-y de 18px, uma única vez.
- **Hover em cards**: pequena elevação apenas nos pacotes clicáveis.
- **CTAs**: mudança de fundo e deslocamento do ícone; foco visível.
- `prefers-reduced-motion` desativa transições e rolagem suave.

## Componentes e Fontes Usadas
- **Biblioteca de componentes**: HTML, CSS e JavaScript nativos; sem dependência de UI externa.
- **Assets visuais**: logo VIZZU existente e vídeos reais já presentes na página anterior.
- **Design de referência**: inspiração fornecida pelo usuário — contraste preto/lima, escala tipográfica e ritmo modular; composição e conteúdo reinterpretados para serviços de personalização de lojas.

## Estrutura de Seções (ordem final da página)
1. Hero — dor percebida + transformação + CTA.
2. Demonstração/portfólio — vídeos reais de lojas.
3. Contexto — sinais de que o visual está custando confiança.
4. Oferta — comparação clara dos três pacotes.
5. Como funciona — briefing, criação e revisão.
6. Escopo e segurança — o que muda e o que não é prometido.
7. FAQ — objeções operacionais.
8. Diagnóstico/CTA final — captura de lead e WhatsApp.

## Histórico de Decisões Relevantes
- 2026-08-17 — removida urgência artificial e oferta única; os três pacotes passam a orientar a escolha.
- 2026-08-17 — prova baseada nos vídeos reais já disponíveis, sem inventar depoimentos ou métricas.
- 2026-08-17 — referência visual usada como princípio de contraste e ritmo, não como cópia literal.
