# Platwise — Warframe Trade Companion

**100% Gratuito, leve, sem Overwolf e 100% Anti-Ban** — preços do [Warframe.market](https://warframe.market) ao vivo no jogo, inventário de Partes Prime com valor em platina e ducats, e escolha da melhor recompensa de relíquia. Um HUD discreto que some automaticamente durante as missões.

> **Página oficial, guias visuais e novidades:** **[patreon.com/Platwise](https://patreon.com/Platwise)** *(acesso gratuito — apoie voluntariamente se quiser acelerar o projeto!)*

![Visão geral real do Platwise](docs/platwise_overview.png)

## O que o Platwise faz (Windows 10/11 64-bit)

- **WM Buscar ao vivo (PT-BR e EN):** mais de 3.800 itens com menor venda, maior oferta de compra, mediana de 48h, peças clicáveis do Set Prime e área **COMPRAR** com cópia do sussurro (`/w`) em 1 clique.
- **Recompensas de Relíquia (Fissuras):** selos discretos com valor em platina, ducats e destaque de **Melhor Escolha** direto na tela de recompensa.
- **Inventário Prime (`Alt+I`):** escaneamento manual assistido com ajuste de grade, agrupamento por sets completos e peças faltantes, total em platina/ducats e rastreamento passivo de trocas pelo `EE.log`.
- **Central de Notificações (Sino):** monitore ofertas de compra e venda e gerencie seus alertas no HUD.
- **Discreto e configurável:** alterna entre Hub, Barra compacta e Ícone recolhido (`Alt+D`), com escala (85%–150%), opacidade e atualizações automáticas assinadas em 1 clique.

![Demonstração rápida do Platwise](docs/platwise_demo.gif)

## Baixar / Download

Vá em **[Releases](../../releases/latest)** e escolha:

| Arquivo | Para quem |
|---|---|
| `Platwise-Setup-x.y.z.exe` | **Recomendado.** Instala, cria atalho e avisa quando sair versão nova: atualiza com um clique, sem perder seus dados. |
| `Platwise-x.y.z-portatil.zip` | Sem instalar: descompacte e abra `Platwise.exe`. Os dados ficam na pasta `dados` ao lado. |

**Aviso do Windows (SmartScreen):** o Platwise ainda está em beta e sem assinatura digital paga, então o Windows pode mostrar *"O Windows protegeu o computador"*. Clique em **Mais informações → Executar assim mesmo**. Confira o arquivo pelo `SHA256SUMS` publicado em cada versão.

## 100% Anti-Ban — Seguro para a sua conta

- **Zero injeção de memória:** não injeta DLL, não usa hooks, não lê a memória RAM do Warframe e não altera arquivos do jogo.
- **Leitura 100% passiva:** lê apenas o `EE.log` (arquivo de registro que o próprio jogo grava) e analisa a tela como um print comum via OCR nativo do Windows.
- **Ação humana obrigatória:** nunca clica, nunca joga e nunca negocia por você — só copia a mensagem de compra/venda para você colar no chat.
- Os preços vêm da API pública do [Warframe.market](https://warframe.market).

## Problemas ou sugestões?

- Abra uma **[Issue no GitHub](../../issues)** ou comente na página oficial **[patreon.com/Platwise](https://patreon.com/Platwise)** (use o botão **Reportar problema** na bandeja do app para gerar o `.zip` sem dados pessoais do seu Windows).

## Requisitos

Windows 10 (versão 2004 ou mais nova) ou Windows 11, 64 bits (modo **Tela Cheia Sem Bordas** ou **Janela** no Warframe para exibir o overlay).

---

Platwise é um projeto independente de fã, sem vínculo com a Digital Extremes. Warframe é marca registrada da Digital Extremes Ltd.
