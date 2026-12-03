# Vitor Sans Imóveis

Site de imóveis em React + Vite, com catálogo, simuladores e painel administrativo demonstrativo.

## Rodar localmente

1. Instale Node.js 20 ou superior.
2. Na pasta do projeto, execute `npm install`.
3. Copie `.env.example` para `.env` e configure `VITE_WHATSAPP_NUMBER` com o número real da equipe, incluindo país e DDD, somente números.
4. Execute `npm run dev` (no PowerShell do Windows, use `npm.cmd run dev`).
5. Abra o endereço local informado pelo Vite.

Sem o número configurado, os botões de contato levam ao formulário. O formulário e o painel guardam os dados somente no navegador atual; nenhum funcionário recebe uma notificação. Com o número configurado, o formulário abre uma conversa do WhatsApp com a mensagem preenchida, mas a pessoa ainda precisa confirmar o envio no WhatsApp.

## Recursos

- Catálogo com finalidade, tipo, bairro, faixa de preço, número mínimo de quartos e ordenação.
- Banner rotativo na home e busca para Manaus por compra/aluguel, casa/apartamento, zona, bairro e faixa de preço.
- Dois carrosséis na página inicial: casas e apartamentos disponíveis para venda; casas e apartamentos disponíveis para aluguel.
- Detalhes de imóvel com valores mensais de condomínio e IPTU opcionais.
- Filtros de busca sem distinção de acentos.
- Simuladores de compra e locação.
- Painel demonstrativo para cadastrar imóveis e exportar dados locais.
- As listagens iniciais estão marcadas como ilustrativas. Substitua títulos, fotos, preços e descrições antes de publicar.

## Antes de publicar

- Conecte autenticação, banco de dados e armazenamento de fotos. O painel e os contatos são locais e não servem como CRM compartilhado.
- Configure o número oficial em `VITE_WHATSAPP_NUMBER` e revise as mensagens e políticas de privacidade.
- Substitua os imóveis e imagens demonstrativos por dados reais autorizados.
- O login administrativo atual (`admin / Vitor@2026`) é somente de demonstração. Não o use em produção.
