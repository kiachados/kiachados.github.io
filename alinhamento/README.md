# Lotes de ofertas manuais (Muse, Duet)

O robô lê `lote-AAAA-MM-DD-HHMM-<agente>.json` desta pasta e da pasta `alinhamento/lotes/` do site
(kiachados/kiachados.github.io) a cada rodada (só lotes de hoje e de ontem). Código: `fontes/lotes.py`.
Nunca reescrever um lote já enviado. Trava de frescor: 6 h contadas da hora REAL da coleta.

## Lojas e links aceitos
| Loja | Quem coleta | O que mandar em `link` |
|---|---|---|
| Mercado Livre | Muse | link `meli.la` do Gerador de links |
| Amazon | (nenhum agente abre a loja hoje) | `amzn.to` ou `amazon.com.br` (o robô põe a tag) |
| Puma, Riachuelo, Drogaria Venancio, OPPO (Awin, aprovadas e SEM feed) | Duet | link da PÁGINA do produto na loja: o robô monta o deep link da Awin |
| Lojas da Lomadee sem produto na API (Shein, Mobly, Walita, Simple Organic, Morena Rosa, Maria Valentina...) | Duet | link da PÁGINA do produto + `"afiliacao": "lomadee"`: o robô monta o deep link da Lomadee |
| Magalu (Influenciador Magalu, loja `kiachadosoficial`) | Duet | `"loja": "Magalu"` + o link da PÁGINA do produto: `magazinevoce.com.br/magazinekiachadosoficial/<produto>/p/<código>/...` ou o link comum `magazineluiza.com.br/<produto>/p/<código>/...` (o robô troca para a nossa loja). Sem login. Preferir `seller_id=magazineluiza` (vendido e entregue pela Magalu) ou loja oficial da marca. Link de outra loja de divulgador é recusado |
| Netshoes, Perfumaria Sumire (Rakuten, aprovadas) | Duet | link da PÁGINA do produto na loja: o robô monta o deep link da Rakuten. Loja da Rakuten ainda pendente (Natura, Boticário, Farm, Hering...) é recusada até a aprovação |

## Rodízio de lojas do Duet (dono, 19/12/2026)
Público: o que AS MULHERES compram (beleza, moda dela, casa e cozinha, família, academia e bem-estar). Só loja oficial, desconto real.
Prioridade, com 1 a 3 ofertas de cada por lote, alternando entre os lotes:
1. **Moda feminina (Lomadee):** Shein, Morena Rosa, Sawary, Amoedo, Maria Valentina.
2. **Casa e cozinha (Lomadee):** Mobly, Walita.
3. **Beleza e farmácia:** Simple Organic (Lomadee), Drogaria Venancio (Awin), Perfumaria Sumire (Rakuten).
4. **Moda e casa (Awin):** Riachuelo.
5. **Magalu (loja kiachadosoficial, ativa desde 19/12):** casa e cozinha, eletroportáteis, mercado e beleza.
6. **Fitness e academia:** Netshoes (Rakuten; creatina, whey, isotônico, legging, tênis feminino), Puma (Awin).
Loja nova na lista: antes, 1 teste (o navegador abre a página sem captcha?). Se bloquear, pula a loja e anota no lote seguinte (`"nota_agente"`), sem contornar.

## Formato
```json
{"coletado_em": "2026-12-20T09:12:00-03:00", "agente": "duet",
 "ofertas": [{"loja": "Riachuelo", "titulo": "Vestido midi floral", "preco": 99.90, "preco_original": 159.90,
   "link": "https://www.riachuelo.com.br/...", "imagem": "https://...", "loja_oficial": "Riachuelo",
   "categoria": "modafeminina", "nota": 4.7, "vendidos": 0, "cupom": ""},
  {"loja": "Mobly", "afiliacao": "lomadee", "titulo": "...", "preco": 399.90, "preco_original": 599.90,
   "link": "https://www.mobly.com.br/...", "categoria": "casa"}]}
```
Obrigatórios: `loja`, `titulo`, `preco`, `link`, **`imagem` (pelo menos 1 foto oficial do produto: sem foto o robô não posta)** e a hora (`coletado_em`, ISO com fuso). Desconto real (preço "De" visível na página), produto em estoque, só a loja oficial.
Conferência (o foco é o WhatsApp): `python -X utf8 -m fontes.lotes` mostra onde cada oferta está ("enviada no WhatsApp", "na fila", "ainda não").
