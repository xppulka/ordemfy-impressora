# Imprimir do celular na impressora USB do computador

O **Ordemfy PrintBridge** é um programa que fica aberto no computador e recebe as impressões do aplicativo Ordemfy. A impressora continua ligada no cabo USB.

## ⬇️ [Baixar para Windows](https://github.com/xppulka/ordemfy-impressora/releases/latest/download/OrdemfyPrintBridge-8.2.0-Windows-Setup.exe)

**Antes de começar**
- Windows 10 ou mais novo.
- A impressora já instalada no Windows (ela aparece em *Impressoras e scanners*). Se não aparecer, instale primeiro o programa do fabricante.
- Computador e celular na **mesma rede Wi-Fi**. Pelo 4G não funciona.

## Parte 1: no computador

1. Clique em **Baixar para Windows** e abra o arquivo baixado.
2. O Windows pode mostrar "O Windows protegeu o computador", porque o programa ainda não tem assinatura digital. Confira se o arquivo veio desta página, clique em **Mais informações** e depois em **Executar assim mesmo**.
3. Siga a instalação até o fim e abra o programa.
4. Se o Windows perguntar sobre acesso à rede, marque **Redes privadas** e clique em **Permitir acesso**.
5. Clique em **+ Adicionar impressora**.
6. Escolha a sua impressora, marque **Cupons, vendas e ordens de serviço**, dê um nome (por exemplo, "Balcão") e salve.
7. Clique em **Testar impressão**. Só continue se sair papel.
8. Marque **Abrir junto com o computador**, no rodapé.

![Tela principal do programa](imagens/interface.png)

9. Clique em **Como conectar**. Anote o **Computador (IP)** e a **Porta**: você vai digitar os dois no celular. Os números da imagem são só um exemplo, use os que aparecem na sua tela.

![Onde ver o IP e a porta](imagens/conectar.png)

## Parte 2: no celular

1. Abra o aplicativo Ordemfy, vá em **Impressoras** e toque em **Impressora de documentos**.
2. Em "Como imprimir", escolha **PrintBridge (PC na rede)** e toque em **Continuar**.
3. Digite o **IP do computador** e a **Porta** que você anotou.
4. Toque em **Testar conexão**. Deve aparecer "PrintBridge encontrado".
5. Escolha o papel da sua impressora: **80mm** ou **58mm**.
6. Toque em **Imprimir teste** e depois em **Salvar**.

Repita a Parte 2 em cada celular que for imprimir.

## Não funcionou?

| O que acontece | O que fazer |
| --- | --- |
| O teste não sai nem no computador | Confira o cabo, o papel e se a impressora aparece no Windows. |
| O celular não encontra o computador | Veja se os dois estão no mesmo Wi-Fi (não use a rede de visitantes) e se o programa está aberto, no ícone perto do relógio. |
| Funcionava e parou | O IP do computador pode ter mudado. Abra **Como conectar** e digite o número novo no celular. |
| Para de imprimir depois de um tempo | O computador está suspendendo. Nas configurações de energia do Windows, coloque **Nunca** em suspender. |

Ainda com dificuldade? Mande uma foto da tela para o suporte do Ordemfy no WhatsApp.
