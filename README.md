# DevBurguer API e Interface

Projeto full stack para gerir um delivery de hamburgueres. O back-end expoe uma API REST em Node.js/Express com autenticao JWT, upload de imagens e pagamentos com Stripe; o front-end em React/Vite entrega a vitrine, carrinho e painel administrativo.

## Estrutura do repositorio
- `Back-End/` – API Express com PostgreSQL (usuarios, produtos, categorias), MongoDB (pedidos) e integracao Stripe.
- `Front-End/devburguer-interface/` – SPA em React com carrinho persistido, checkout Stripe e area admin para produtos e pedidos.

## Principais recursos
- Autenticacao e autorizacao via JWT; senhas com bcrypt e controle de acesso por perfil admin.
- CRUD de produtos e categorias com upload de imagens via Multer, servidas em `/product-file` e `/category-file`.
- Carrinho local, resumo do pedido e checkout com Stripe Payment Intent.
- Pedidos armazenados no MongoDB com trilha de status e painel admin para atualizacao.
- Validacoes com Yup no back-end e front-end; formatacao e qualidade com Biome/ESLint.

## Requisitos
- Node.js 18+
- PostgreSQL (padrão: host `localhost`, porta `5433`, db `dev-burguer-db`)
- MongoDB (padrão: `mongodb://localhost:27017/devburguer`)
- Conta Stripe e chaves de teste/produção

## Configuracao rapida

### Back-end (API)
1. `cd Back-End`
2. `npm install`
3. Ajuste credenciais em `src/config/database.cjs` (PostgreSQL) e `src/database/index.js` (Mongo, se necessario).
4. Crie um `.env` com `STRIPE_SECRET_KEY=<sua_chave_secret>` para a integracao de pagamentos.
5. Rode as migracoes: `npx sequelize-cli db:migrate`
6. (Opcional) Popular o banco: `psql -U postgres -d dev-burguer-db -f devburguer-backup.sql`
7. Inicie o servidor: `npm run dev` (porta 3001). Uploads ficam em `Back-End/uploads/`.

### Front-end (Interface)
1. `cd Front-End/devburguer-interface`
2. `npm install`
3. Ajuste o publishable key do Stripe em `src/config/stripeConfig.js` e o `baseURL` da API em `src/services/api.js` se a porta/host mudar.
4. `npm run dev` e acesse a URL do Vite (padrao `http://localhost:5173`).

## Fluxo de uso
1. Crie conta (`/users`) ou via tela de cadastro; faca login (`/sessions`). O token fica em `localStorage` e e enviado pelo interceptor do Axios.
2. Navegue pelo cardapio (filtro por categorias e ofertas), adicione itens ao carrinho e avance para o checkout.
3. No checkout, a aplicacao cria um Payment Intent (`/create-payment-intent`), processa o pagamento via Stripe e, ao sucesso, grava o pedido em Mongo (`/orders`).
4. Usuarios admin podem criar/editar produtos (com imagem e flag de oferta), cadastrar categorias e atualizar status dos pedidos.

## Endpoints da API
- `POST /users` – cria usuario (`name`, `email`, `password`, `admin` opcional).
- `POST /sessions` – autentica e retorna token JWT.
- `POST /products` – cria produto (admin). Multipart: `name`, `price`, `category_id`, `offer`, `file`.
- `PUT /products/:id` – edita produto (admin). Aceita os mesmos campos.
- `GET /products` – lista produtos com categoria.
- `POST /categories` – cria categoria (admin). Multipart: `name`, `file`.
- `PUT /categories/:id` – edita categoria (admin).
- `GET /categories` – lista categorias.
- `POST /orders` – cria pedido; body: `products:[{id, quantity}]`.
- `GET /orders` – lista pedidos.
- `PUT /orders/:id` – atualiza `status` do pedido (admin).
- `POST /create-payment-intent` – cria Payment Intent no Stripe; body: `products:[{id, quantity, price}]`.
- Arquivos estaticos: `/product-file/:fileName`, `/category-file/:fileName`.

> As rotas apos `/sessions` exigem `Authorization: Bearer <token>`. Defina a flag `admin` direto na criacao ou no banco para destravar rotas de administracao.

## Scripts uteis
- Back-end: `npm run dev` (server com watch), `npx sequelize-cli db:migrate`
- Front-end: `npm run dev`, `npm run build`, `npm run preview`

## Notas
- O baseURL do front esta em `src/services/api.js` (porta 3001 por padrao).
- Substitua as chaves de teste do Stripe por chaves proprias em producao.
- Uploads sao persistidos localmente; lembre-se de manter `Back-End/uploads/` acessivel ao deploy.
