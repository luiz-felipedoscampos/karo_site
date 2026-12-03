# KARO Parfums

Loja virtual **demonstrativa** de perfumaria japonesa em edição numerada.

🔗 **[Ver o site](https://karo-site-xi.vercel.app)**

> Projeto de demonstração: nenhuma venda é real e o pagamento com cartão é simulado.

## Funcionalidades

- Catálogo com família olfativa e pirâmide de notas
- Sacola, cupom de desconto e frete grátis a partir de R$ 250
- Personalização com gravação, embalagem para presente e amostra
- Pix de demonstração com QR Code e código copia e cola (BR Code com CRC16)
- Consulta de pedido por número e e-mail

## Decisões técnicas

- **Preço definido no servidor:** o navegador nunca decide o valor cobrado.
- **Validação na API:** itens, quantidades, cupom e endereço são conferidos antes de criar o pedido.
- **Cartão:** o servidor recebe apenas os 4 últimos dígitos e o número de parcelas.
- **Sem etapa de build:** arquivos estáticos e funções em `/api`.

## Stack

HTML · CSS · JavaScript · Vercel Functions · Vercel Blob

## Estrutura

| Caminho | Conteúdo |
|---|---|
| `index.html`, `style.css`, `app.js` | Interface da loja |
| `api/perfumes.js` | Catálogo |
| `api/pedidos.js` | Criação e consulta de pedidos |
| `api/pagamento.js` | Pix de demonstração e pagamento simulado |
| `api/_catalogo.js` | Fonte única de preços |

## Publicar

```bash
npm install
npx vercel --prod
```

| Variável | Para que serve |
|---|---|
| `BLOB_READ_WRITE_TOKEN` | Gravar os pedidos no Vercel Blob (sem ela, ficam só em memória) |
| `PIX_CHAVE` | Chave usada no Pix de demonstração (opcional) |
