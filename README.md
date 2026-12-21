# VELTA — Centro de negócios

Site pronto a vender na SITIDY. O site fica na raiz deste repositório.

- `index.html` — centro de negócios: hero, ideia, localização, arquitetura, lobby, espaços com filtros e reservas, tecnologia, infraestrutura, contacto e chat
- `admin.html` — painel do comprador: marca, WhatsApp, horário, textos e números, imagens por ficheiro, espaços, pedidos, clientes e chat
- `assets/` — imagens reais do site (21)
- `api/checkout-stk.js` — pagamento no site por M-Pesa via Zumbo (função de servidor)
- `supabase/migrations/0001_velta.sql` — tabelas de conteúdo, pedidos, clientes, chat e pagamentos

## Pagamento

Definir no servidor (nunca neste repositório): `ZUMBO_API_KEY`, `ZUMBO_MERCHANT_ID`, `ZUMBO_WALLET_MPESA` e `ZUMBO_WEBHOOK_SECRET`. Sem estas variáveis, o pagamento no site mostra que ainda não está ligado.

## Notas

- Até o Supabase estar ligado, o painel guarda edições, pedidos, clientes e chat no aparelho.
- Espaços, preços, contactos e WhatsApp são editáveis no painel.
