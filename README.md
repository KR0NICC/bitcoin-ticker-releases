# ₿ Bitcoin Ticker

Um visor pequeno que fica na barra de tarefas do Windows e mostra o preço do Bitcoin em tempo quase real, em **R$** ou **US$**. Ele também mostra quanto vale o seu saldo.

```
₿ R$ 273.218,00 | Seu Dinheiro: R$ 1.366,09  [R$] [✎ BTC]
```

## ⬇️ Download

Baixe o **`BitcoinTicker.exe`** na página de [**Releases**](../../releases/latest) e dê dois cliques. Não precisa instalar nada.

> O Windows pode mostrar o aviso **"O Windows protegeu o computador"**, porque o app não tem assinatura digital paga. Para abrir, clique em **Mais informações** e depois em **Executar assim mesmo**.

Requisitos: Windows 10 ou 11 (o .NET Framework 4.8 já vem instalado).

## Funcionalidades

- O preço do BTC atualiza a cada 5 segundos (dá para escolher 3, 10, 30 ou 60 s). Fica verde quando sobe e vermelho quando cai.
- Um botão troca a moeda entre **R$** e **US$**.
- **Seu Dinheiro**: clique em **✎ BTC**, digite quantos bitcoins você tem e veja quanto isso vale.
- Dá para **arrastar** o visor para qualquer lugar. A posição fica salva.
- O **botão direito** abre as opções: atualizar agora, intervalo, iniciar com o Windows, posição padrão e sair.
- Ele some sozinho quando um jogo ou vídeo está em tela cheia.

## De onde vem o preço?

A fonte principal é a API pública da **Binance** (pares BTC/BRL e BTC/USDT). Se ela falhar, o app usa a **CoinGecko**. O Bitcoin é negociado 24 horas por dia, 7 dias por semana, e o preço muda a cada negociação.

As configurações ficam em `%APPDATA%\BitcoinTicker\config.ini`.

---

Este repositório guarda só as versões para download. O código-fonte é privado.
