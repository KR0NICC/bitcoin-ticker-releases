# ₿ Bitcoin Ticker

Um visor pequeno que fica na barra de tarefas do Windows e mostra o preço do Bitcoin em tempo quase real, em **R$** ou **US$**. Ele também mostra quanto vale o seu saldo.

```
₿ R$ 273.218,00 | SEU DINHEIRO: R$ 1.366,09  [R$] [✎ BTC]
```

## ⬇️ Download

1. Baixe o **`BitcoinTicker-Setup-x.y.z.exe`** na página de [**Releases**](../../releases/latest).
2. Abra o arquivo e siga o instalador. Não precisa de administrador.
3. Pronto: o visor aparece na barra de tarefas e **abre sozinho junto com o Windows**, até você desinstalar.

Para **desinstalar**: botão direito no visor > *Desinstalar...*, ou **Configurações > Aplicativos > Aplicativos instalados > Bitcoin Ticker**.

**Atualizações são automáticas** (a partir da v1.3.0): o visor procura versão nova ao abrir e a cada 6 horas, e se atualiza sozinho. Para procurar na hora: botão direito > *Procurar atualizações*.

> O Windows pode mostrar o aviso **"O Windows protegeu o computador"**, porque o app não tem assinatura digital paga. Para abrir, clique em **Mais informações** e depois em **Executar assim mesmo**.

Requisitos: Windows 10 ou 11 (o .NET Framework 4.8 já vem instalado).

## Funcionalidades

- O preço do BTC atualiza a cada 5 segundos (dá para escolher 3, 10, 30 ou 60 s). Fica verde quando sobe e vermelho quando cai.
- Um botão troca a moeda entre **R$** e **US$**.
- **Seu Dinheiro**: clique em **✎ BTC**, digite quantos bitcoins você tem e veja quanto isso vale.
- **Encaixe automático:** fica sozinho num espaço livre da barra, **sem tampar nenhum ícone**, e se reposiciona quando apps abrem ou fecham. Se você arrastar, ele fica onde você colocar.
- **Modo jogo:** com um jogo em tela cheia (CS2 etc.), o visor some e para tudo (preço, atualizações), usando 0% de CPU. Roda com prioridade baixa e no modo de eficiência do Windows 11.
- Visual preto e dourado, com detalhes em branco neon.
- O **botão direito** abre as opções: atualizar agora, intervalo, encaixar automaticamente, procurar atualizações, fechar e desinstalar.


## De onde vem o preço?

A fonte principal é a API pública da **Binance** (pares BTC/BRL e BTC/USDT). Se ela falhar, o app usa a **CoinGecko**. O Bitcoin é negociado 24 horas por dia, 7 dias por semana, e o preço muda a cada negociação.

As configurações ficam em `%APPDATA%\BitcoinTicker\config.ini`.

---

Este repositório guarda só as versões para download. O código-fonte é privado.
