# Garimpo — Loja (Fase 1: MVP de validação)

Página de produto de alta conversão, **mobile-first**, para rodar tráfego pago e
validar venda. Produto-herói atual: **Tapete Antiderrapante de Segurança (banheiro)**.
Ângulo: medo de queda (idoso/criança).

> **Velocidade > perfeição.** Sem backend próprio, sem over-engineering. A loja já
> vende desde o primeiro minuto (fallback via WhatsApp) e fica 100% automática assim
> que você colar os links do Mercado Pago.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | Página de produto completa (oferta, order bump, garantia, FAQ, CTA sticky) |
| `obrigado.html` | Página de confirmação pós-pagamento (back_url do Mercado Pago) |
| `img/` | Coloque aqui as mídias (veja abaixo) |

## Como publicar

Tudo é estático (HTML/CSS/JS, zero build), no mesmo padrão da landing existente.
Sirva esta pasta em uma rota da marca, ex.: **`kaeps.com.br/garimpo`** (ou um
subdomínio `garimpo.kaeps.com.br`). É só apontar o servidor/host para `garimpo/index.html`.

## ⚙️ Configuração antes de rodar tráfego

Tudo fica no bloco `CONFIG` no topo do `<script>` em `index.html`:

### 1. Links de pagamento do Mercado Pago (gateway escolhido)
No painel do Mercado Pago → **Vendas → Link de pagamento** (ou Checkout Pro), crie
um link para cada combinação de preço e cole em `CONFIG.mpLinks`:

| Chave | Oferta | Valor |
|---|---|---|
| `unidade` | 1 Tapete (banheiro) | R$110 |
| `unidade_bump` | 1 Tapete + cozinha (order bump) | R$169 |
| `kit_seguro` | Kit Casa Segura (banheiro + cozinha) | R$149 |
| `kit_toda` | Kit Casa Toda (banheiro + cozinha + escada) | R$199 |

> São só **4 links** porque o order bump (cozinha +R$59) só se aplica à opção de 1
> unidade — os kits já incluem cozinha. Ative **Pix + cartão** no link e configure a
> URL de retorno de sucesso para `obrigado.html`. Peça o **endereço de entrega** no
> próprio checkout do Mercado Pago (produto físico / dropshipping).

**Enquanto um link estiver vazio (`""`)**, aquele botão cai automaticamente no
**fallback de WhatsApp**, enviando o resumo do pedido para o número configurado.
Assim dá pra começar a vender hoje e plugar o Mercado Pago depois.

### 2. Número de WhatsApp
`CONFIG.whatsapp` — DDI+DDD+número, só dígitos (ex.: `5588992963770`).
⚠️ Hoje está com o número da Vuolá como placeholder. **Confirmar o número oficial do Garimpo.**

### 3. Mídias (`img/`)
Page speed é dinheiro — comprima tudo. Alvo Lighthouse mobile **> 85**.

| Arquivo | Uso | Dica |
|---|---|---|
| `demo.mp4` | Vídeo do herói (água escorrendo + pé firme) | 10–15s, mudo, leve (< 2 MB). Aparece sozinho quando existir |
| `demo-poster.jpg` | Frame do vídeo enquanto carrega | |
| `antes.jpg` / `depois.jpg` | Antes/depois (piso liso × pé firme) | |
| `og.jpg` | Imagem de compartilhamento/anúncio | 1200×630 |

Sem esses arquivos a página funciona normalmente, mostrando placeholders no lugar.

## Oferta implementada (decisões fechadas da spec)

- **Escada de preço:** 3 opções, **Kit Casa Segura destacado "MAIS VENDIDO"** com economia de R$20.
- **Order bump:** tapete de cozinha +R$59, com checkbox de 1 clique, **escondido quando o kit já inclui cozinha**.
- **Frete grátis sempre** (selo no topo e nos badges).
- **Garantia 7 dias** (bloco de risk-reversal bem visível).
- **Pagamento:** Pix + cartão via Mercado Pago.

## Gestão de pedidos (Fase 1, manual)

Com 3 SKUs e fulfillment manual, **não há painel admin próprio nesta fase** (a spec
pede para não reinventar infra). Os pedidos chegam por:
- **Painel do Mercado Pago** (pagamentos confirmados, dados do comprador e endereço); e/ou
- **WhatsApp** (pedidos pelo fallback).

Fluxo manual: receber pedido → repassar ao fornecedor → colar código de rastreio →
avisar o cliente por WhatsApp/e-mail. A página de obrigado já promete o rastreio em
até 2 dias úteis.

## O que ficou para a Fase 2 (e por quê)

Itens da spec que dependem de backend/banco/auth — **que não existem nos repositórios
acessíveis** (o domínio `kaeps.com.br` não foi acessível para reaproveitar a stack):

- Checkout próprio em 1 página com **Pix QR/copia-e-cola nativo** (hoje via Mercado Pago).
- Banco de `produtos`/`pedidos` e **painel admin** próprio.
- Integração de API com fornecedor, automação de fulfillment/rastreio e bot de SAC.

Quando houver acesso ao backend do `kaeps.com.br`, dá pra evoluir o checkout e o admin
sem refazer a página — a estrutura da oferta é genérica e o produto-herói se troca só
editando copy, mídias e os links/SKUs.
