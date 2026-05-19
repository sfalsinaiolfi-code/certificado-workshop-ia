# Certificado Online — Workshop Produtividade Administrativa com IA

Sistema web para emissão automática de certificados de conclusão do workshop "Produtividade Administrativa com Inteligência Artificial".

## Como funciona

1. O participante preenche o nome completo.
2. Responde a uma avaliação com 10 questões de múltipla escolha sobre o conteúdo do workshop.
3. Se acertar pelo menos 8 questões, recebe um certificado em PDF com 2 páginas (frente e verso) para download imediato.

## Tecnologia

Página HTML 100% estática, sem backend. A geração do PDF é feita no próprio navegador usando [jsPDF](https://github.com/parallax/jsPDF).

## Como editar

Para alterar o nome da ministrante, datas, perguntas do quiz ou itens da grade, edite as constantes `CONFIG` e `QUIZ` no início do bloco `<script>` em `index.html`.
