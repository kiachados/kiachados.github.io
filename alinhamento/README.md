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
| Lojas da Lomadee sem produto na API (Shein, Mobly, Walita, Dyson, Simple Organic, Morena Rosa, Maria Valentina...) | Duet | link da PÁGINA do produto + `"afiliacao": "lomadee"`: o robô monta o deep link da Lomadee |

## Formato
```json
{"coletado_em": "2026-12-20T09:12:00-03:00", "agente": "duet",
 "ofertas": [{"loja": "Riachuelo", "titulo": "Vestido midi floral", "preco": 99.90, "preco_original": 159.90,
   "link": "https://www.riachuelo.com.br/...", "imagem": "https://...", "loja_oficial": "Riachuelo",
   "categoria": "modafem", "nota": 4.7, "vendidos": 0, "cupom": ""},
  {"loja": "Mobly", "afiliacao": "lomadee", "titulo": "...", "preco": 399.90, "preco_original": 599.90,
   "link": "https://www.mobly.com.br/...", "categoria": "casa"}]}
```
Obrigatórios: `loja`, `titulo`, `preco`, `link` e a hora (`coletado_em`, ISO com fuso). Desconto real (preço "De" visível na página), produto em estoque, só a loja oficial.
Conferência (o foco é o WhatsApp): `python -X utf8 -m fontes.lotes` mostra onde cada oferta está ("enviada no WhatsApp", "na fila", "ainda não").
