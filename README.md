# IPS Rio 2026 — Front-end do portal no ArcGIS Hub

Componentes e páginas em HTML/CSS/JavaScript desenvolvidos para o portal do **Índice de Progresso Social (IPS) Rio 2026**, publicado pelo Instituto Pereira Passos (IPP / Prefeitura do Rio) no **ArcGIS Hub**.

> Custom HTML/CSS/JS components and pages built for the Rio de Janeiro Social Progress Index (IPS Rio 2026) portal on ArcGIS Hub.

## O que tem aqui

| Arquivo | Descrição |
|---|---|
| `paginas/comparacao-dimensoes.html` | Página interativa de evolução/comparação das dimensões do IPS, com seletor de ano |
| `paginas/expediente.html` | Página de expediente (equipe e créditos) com seletor de edição |
| `componentes/card-estudo.html` | Card reutilizável para destacar estudos e publicações (hover, foco acessível) |
| `assets/` | Imagens usadas nos cards das dimensões |

## Como usar no ArcGIS Hub
1. No editor do site, adicione um card **Text** ou **Embed**, conforme o componente.
2. Cole o conteúdo do arquivo `.html` correspondente.
3. Para cabeçalho e rodapé personalizados, o Hub separa HTML e CSS em campos diferentes — cole cada parte no campo certo.

## Decisões de design
- Paleta institucional em tons de azul/petróleo, com variáveis CSS (`--azul`, `--marinho`, etc.) para facilitar ajustes.
- Layout responsivo (CSS Grid/Flexbox, `clamp()` para tipografia).
- Estados de `:hover` e `:focus-visible` para navegação por teclado.

## Tecnologias
HTML5 · CSS3 · JavaScript · ArcGIS Hub

## Autoria
Desenvolvido por **Lilian Santos Pinto** durante estágio no Instituto Pereira Passos (Gerência de Monitoramento e Avaliação de Políticas Públicas).
Os dados e a marca IPS Rio pertencem à Prefeitura do Rio de Janeiro / IPP.
