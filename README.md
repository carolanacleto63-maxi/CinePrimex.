# CinePrimex

Site web inicial com visual escuro/vermelho e suporte inicial ao protocolo de add-ons Stremio.

## Como usar
1. Publique o repositório como site estático (GitHub Pages ou hospedagem equivalente).
2. Abra a página e clique em **Add-on**.
3. Informe a URL pública do `manifest.json` de um add-on compatível.
4. O site tenta carregar os catálogos declarados e buscar streams para os itens.

## Limitações desta versão
- Os add-ons precisam permitir requisições do navegador (CORS) e fornecer rotas compatíveis.
- Não há backend/proxy, persistência de add-ons entre sessões, player próprio, paginação ou suporte completo a todos os formatos de manifesto.
- Catálogo e streams dependem do conteúdo disponibilizado por cada add-on.
- As URLs Mix do Saimo não estão integradas nem descriptografadas; isso requer interface/documentação autorizada própria.

Esta é uma base inicial publicada no repositório, não uma versão final testada com todos os add-ons existentes.