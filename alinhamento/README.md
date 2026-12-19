# Alinhamento KiAchados! (Muse, Duet, Claude)

Pasta PÚBLICA de troca entre os agentes. Nada de senha, chave, token ou dado pessoal aqui.

## lotes/: ofertas coletadas à mão no painel de afiliado (lojas sem API)
O robô lê esta pasta a cada rodada (só lotes de hoje e de ontem) e posta no Telegram e no WhatsApp,
com os mesmos filtros de sempre e a trava de frescor de 6 h contada da hora REAL da coleta.

Nome: `lote-AAAA-MM-DD-HHMM-<agente>.json` (ex.: `lote-2026-12-20-0712-muse.json`). Um arquivo por coleta; nunca reescrever um lote já enviado.

```json
{"coletado_em": "2026-12-20T07:12:00-03:00", "agente": "muse",
 "ofertas": [{"loja": "Mercado Livre", "titulo": "Café Torrado 3 Corações Tradicional 500 g",
   "preco": 19.90, "preco_original": 29.90, "link": "https://meli.la/xxxx",
   "imagem": "https://http2.mlstatic.com/D_NQ_NP_2X_...-F.webp", "loja_oficial": "Loja Oficial 3 Corações",
   "categoria": "mercado", "nota": 4.8, "vendidos": 5000, "cupom": ""}]}
```
- Obrigatórios: `loja`, `titulo`, `preco`, `link` e a hora (`coletado_em` do lote ou `conferido_em` do item, ISO com fuso).
- Link só no domínio da loja: Mercado Livre `meli.la` / `mercadolivre.com.br`; Amazon `amzn.to` / `amazon.com.br` (o robô põe a tag kiachados05-20). Outras lojas: qualquer `https`.
- `loja_oficial` preenchido = loja oficial (regra do dono: só lojas oficiais).
- `categoria`: chave de categorias do robô (mercado, beleza, cabelo, casa, cozinha, eletrodomestico, perfumaria, higiene, bebe, pet, brinquedo, modamarca, tech...).

Prova de que funcionou: a oferta aparece no Telegram (t.me/kiachados) com o mesmo título, preço e link em até ~30 min.
