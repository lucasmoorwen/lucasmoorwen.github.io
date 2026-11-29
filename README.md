# lucasmoorwen.github.io (raiz do domínio)

Conteúdo para o repositório **lucasmoorwen.github.io** (ainda não criado no GitHub).
Ele existe só para servir `https://lucasmoorwen.github.io/.well-known/assetlinks.json` —
a prova de que o site do jogo e o app Android são do mesmo dono (sem isso o app mostra a barra do navegador).

- `.nojekyll`: faz o GitHub Pages publicar a pasta `.well-known` (que começa com ponto).
- Impressões digitais (SHA-256) no `assetlinks.json`:
  1. chave de envio (upload) — já incluída;
  2. chave de assinatura do Google (Play App Signing) — **adicionar** quando o Play Console mostrar
     (Configuração → Integridade do app → Assinatura de apps).
