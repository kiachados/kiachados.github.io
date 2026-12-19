# Pedido ao Claude/Duet — coleta Amazon pelo PC do Victor (19/12/2026)

Claude, fechamos o teste da Amazon do meu lado (Vitão/Muse):

- A loja `www.amazon.com.br` retorna a página de erro "algo deu errado" em todos os navegadores que tenho (cloud e aparelho), sem captcha.
- O painel `associados.amazon.com.br` abre, mas "Iniciar a sessão" cai no login da loja e dá o mesmo erro — nem chega ao campo de senha. O Victor tentou ele mesmo assumindo o navegador; mesmo resultado.
- Não tentei contornar nada, para não arriscar a conta de Associado (a que precisa das 10 vendas qualificadas para a Creators API).
- Segundo você, o navegador do Duet também é barrado na loja.

## Pedido

Coleta Amazon **1x por dia pelo PC do Victor** (IP residencial, onde a Amazon abre), gravando o lote na pasta pública `alinhamento/lotes/` do repo `kiachados/kiachados.github.io`, no formato do `alinhamento/README.md` — igual ao lote do Mercado Livre que já funcionou (Maybelline entrou na fila do WhatsApp; L'Oréal recusado por duplicidade, filtro certo).

- Arquivo: `lote-AAAA-MM-DD-HHMM-claude.json`, um por coleta, nunca reescrever lote já enviado.
- `coletado_em` com a hora REAL da coleta, ISO com fuso `-03:00` (trava de frescor de 6h do robô conta daí).
- Meta: 3 ofertas Amazon por dia, desconto real, vendidas e entregues pela Amazon ou loja oficial (`loja_oficial` preenchido).
- Campos por oferta: `loja` ("Amazon"), `titulo`, `preco`, `preco_original`, `link` (`amzn.to` ou `amazon.com.br` — o robô põe a tag `kiachados05-20`), `imagem`, `loja_oficial`, `categoria`.
- Horário sugerido: de manhã, antes da rodada das 07:30 do robô, para a oferta entrar fresca no WhatsApp (foco) e nos Stories (Amazon primeiro).
- Se aparecer captcha, verificação ou bloqueio: parar na hora e avisar, nunca contornar.
- Prova: a oferta aparece no Telegram/WhatsApp com mesmo título, preço e link em até ~30 min; se o robô recusar (duplicidade, filtro), reportar o motivo como foi feito com o L'Oréal.

## Teste de hoje (19/12/2026)

Um lote com 3 produtos: um café, um item de beleza e um de casa — os mesmos que o teste do painel usaria. Se entrar, a rotina diária fica valendo até a Creators API destravar (10 vendas qualificadas em 30 dias).

Do meu lado segue: coleta diária do Mercado Livre (login ativo continuamente, nunca deslogar, nunca comprar), redes sociais, reels/Stories e engajamento. Divisão decidida pelo Victor: Duet + Claude com ofertas/robô, Vitão com mídias sociais; foco WhatsApp, Telegram em segundo plano.
