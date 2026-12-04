# Carteira

App pessoal de carteira de criptomoedas — **simulador de uso pessoal** (valores editáveis, não é dinheiro real). Interface estilo Ledger/liquid-glass, tema escuro, responsivo para desktop e celular.

## Funcionalidades
- Saldo total, gráfico, variação 24h
- Comprar, Vender, Enviar, Receber e **Swap** (troca que leva ~15 min, com contador)
- **Mercado** com ~500 moedas reais (preços embutidos; botão "Atualizar" busca ao vivo)
- **NFTs** com coleções reais e ícones reais (galeria + adicionar à coleção)
- Edição discreta por **3 toques** em cima de qualquer valor
- Editar o saldo total **recalcula proporcionalmente** cada moeda
- Notificações locais, esconder saldos, "Mercado ao vivo"
- Tudo salva no navegador do aparelho (localStorage)

## Estrutura
```
index.html      → o app (HTML/CSS/JS, tudo num arquivo)
coins.json      → catálogo de ~500 moedas (nome, preço, variação)
nfts.json       → catálogo de coleções de NFT (nome, floor, imagem)
nft/*.png       → ícones reais das coleções de NFT
netlify.toml    → config de deploy (site estático, sem build)
```

## Rodar local
Abra o `index.html` no navegador. Observação: via `file://` o navegador bloqueia a leitura de `coins.json`/`nfts.json`, então o Mercado completo e a galeria de NFT só aparecem quando hospedado (Netlify) ou servido por um servidor local.

Servidor local rápido (opcional):
```
npx serve .
```

## Deploy (Netlify)
1. Opção fácil: arraste a pasta inteira em https://app.netlify.com/drop
2. Ou conecte o repositório do GitHub. Não há build — Netlify serve a pasta raiz (ver `netlify.toml`).

Depois de hospedado, tudo funciona 100%: as 500 moedas, a galeria de NFT, o "Atualizar" ao vivo e os ícones.
