# MediPainel Clínica — painel médico conceito

Dashboard **conceitual azul-acinzentado em tablet** para clínicas, inspirado na referência 0035 (dashboard médico com fila de pacientes, corpo 3D ao centro e cartão do paciente) do plano de sites do Estúdio Rick Digital. Marca, textos e corpo em SVG são próprios. **Todos os pacientes, sinais vitais, histórico e exames são fictícios de demonstração** — sem diagnósticos, sem promessas médicas e sem substituir avaliação profissional de saúde.

**URL prevista:** https://rickdigitalestudio.github.io/medi-painel-clinica/

## O que funciona
- Painel interativo em palco tablet: fila de 5 pacientes fictícios clicável, com busca por nome e filtro por estado (aguardando / em atendimento / retorno); ao selecionar, cartão do paciente, sinais vitais demo, abas e gráfico mudam (`aria-live`)
- Corpo humano estilizado em SVG próprio (silhueta azul/teal elegante, sem grafismo) com 5 hotspots pulsantes por sistema/região — cabeça e pescoço, pulmões, coração, coluna e articulações — e descrição demo do foco ao lado, sem diagnóstico
- Abas funcionais (resumo / histórico / exames) e gráfico SVG de frequência cardíaca demo que muda por paciente
- Formulário demo de pedido de demonstração com validação: gera resumo na página (com escape de HTML) e link de WhatsApp (11) 98942-6415 pronto, sem enviar nada para servidor
- Premium: tilt 3D + brilho (shine) no tablet, gradiente animado no título, orbes com parallax, corpo flutuante, anel orbital, reveal ao rolar e microinterações; respeita `prefers-reduced-motion` e desliga tilt em ecrãs touch
- Avisos de conceito/dados fictícios na barra superior, no painel, junto ao gráfico, em aviso destacado e no rodapé

## Estrutura
- `index.html` — ficheiro único autocontido (CSS+JS inline, corpo/gráfico/ícones em SVG próprio, sem imagens externas)
- `cover.svg` — capa 1200×630 (og:image / card do portfólio, selo CONCEITO · NOVO)
- `sitemap.xml`, `robots.txt`

Conceito criado pelo **Estúdio Rick Digital — Sites que Vendem**.
Portfólio: https://rickdigitalestudio.github.io/profissional-rickdutra/
