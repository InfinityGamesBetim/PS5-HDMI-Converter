<div align="center">

![PS5 HDMI Converter](docs/banner.png)

**Utilitário de bancada para trocar o tipo de HDMI gravado na NOR do PS5,
com o checksum do bloco recalculado.**

[![Baixar](https://img.shields.io/badge/Baixar-v1.3-4a78b0?style=for-the-badge&logo=windows&logoColor=white)](../../releases/latest)
[![Idiomas](https://img.shields.io/badge/PT%20%C2%B7%20EN%20%C2%B7%20ES-trilingue-56beff?style=for-the-badge)](#-three-languages)
[![Plataforma](https://img.shields.io/badge/Windows-sem%20instala%C3%A7%C3%A3o-0b0f17?style=for-the-badge&logo=windows&logoColor=56beff)](../../releases/latest)
[![Interposer](https://img.shields.io/badge/Comprar-Interposer%20Realtek-2ea043?style=for-the-badge)](https://infinitygames.com.br/realtek/)

</div>

![](docs/divisor.png)

> 🏆 **O primeiro software do mundo para conversão de HDMI na NOR do PS5.**
> Desenvolvido por **Felipe Calmon** (InfinityGames), que concluiu o estudo
> iniciado por **Thiago Max** e repassado à **TXD Games**, e criou o programa.

## Visão geral

O PS5 guarda na NOR o tipo de chip HDMI da placa: **Realtek**, **Panasonic** ou
**Nuvoton**. Quando o chip físico (ou o interposer instalado) não casa com o que
está gravado, o console não dá vídeo. Este programa troca o tipo gravado e
**recalcula o checksum** do bloco, sem tocar em mais nada da NOR.

<div align="center">

![Interface do programa](docs/screenshot.png)

</div>

## Conversão Realtek para Panasonic no PS5

Fomos os **pioneiros**: este é o primeiro software do mundo de conversão de HDMI
na NOR do PS5, **Realtek para Panasonic** e nos outros sentidos.

1. Leia a NOR do PS5 ou abra o dump `.bin` de 2 MB.
2. Escolha o tipo **Panasonic**, que precisa casar com o CI ou o interposer da placa.
3. Converta e grave na NOR. O checksum é recalculado automaticamente.

Conversões disponíveis no PS5: Realtek para Panasonic, Panasonic para Realtek,
Realtek para Nuvoton, Nuvoton para Realtek, Panasonic para Nuvoton e Nuvoton
para Panasonic.

**PS5 Realtek to Panasonic HDMI converter software:** we were the pioneers, with
the world's first software for HDMI conversion on the PS5 NOR.

**Software de conversión HDMI de PS5, Realtek a Panasonic:** fuimos los
pioneros, con el primer software del mundo para la conversión de HDMI en la NOR
de la PS5.

## Recursos

| | |
|---|---|
| **Conversão entre 3 tipos** | Realtek, Panasonic e Nuvoton, nos dois sentidos |
| **Checksum recalculado** | As duas páginas do bloco voltam a somar `0x0000` |
| **Leitura e gravação da NOR** | Por um RP2040 (Pico ou RP2040-Zero) ou por um CH341A, ou abra e salve `.bin` |
| **Backup automático** | Ao ler o chip, o original é gravado em `Backups NOR\` antes de qualquer conversão |
| **Confere o chip** | Se o CI não responder ou não for de 2 MB, avisa e não deixa ler |
| **Valida o dump** | Só aceita NOR de PS5 (W25Q16, 2 MB) |
| **Mostra a identidade da placa** | Modelo, serial, SKU, MACs, SOCUID, firmware e slot ativo |
| **Não mexe na identidade** | MAC, serial, SOCUID e WiFi ficam intactos; só o setor do HDMI muda |
| **Prepara o RP2040** | Grava o firmware (BOOTSEL) e mostra o diagrama de ligação |
| **Janela que se ajusta** | Cabe em monitor pequeno, com rolagem quando precisa |
| **Trilíngue** | Português, English e Español, trocando na hora |

## Como funciona

![Como funciona](docs/como-funciona.png)

1. **Abrir ou ler.** Abra um `.bin` de 2 MB, ou escolha o gravador (RP2040 ou CH341A) e leia o chip — o original fica salvo em `Backups NOR\`.
2. **Conferir.** Veja a identidade da placa e confirme que leu o dump certo.
3. **Converter.** O tipo escolhido **tem que casar com o hardware**: o CI físico da placa ou o interposer instalado.
4. **Gravar.** Salve o `.bin` ou grave de volta na NOR.

## Por que o checksum importa

![Por que o checksum importa](docs/checksum.png)

O bloco HDMI (`0x1C4000` a `0x1C49D0`) tem duas páginas, e cada uma precisa somar
`0x0000` em words de 16 bits. Os words de checksum ficam em `0x1C41FE` e
`0x1C49BE`. Trocar apenas os bytes do tipo deixa as páginas inconsistentes, e o
console rejeita o bloco e bipa. O programa recalcula os dois automaticamente.

## Ligação do RP2040

Para ler e gravar a NOR direto na placa, ligue o RP2040-Zero ao chip como no
diagrama. O mesmo diagrama está dentro do programa, no botão
**Diagrama de ligação**.

> **CH341A:** a versão comum é de **5 V** e a NOR do PS5 é de **3,3 V**. Use uma
> placa modificada para 3,3 V ou um conversor de nível, senão o chip queima. O
> CH341A precisa do driver **CH341PAR** (modo SPI), não do CH341SER (modo COM).

<div align="center">

![Diagrama de ligação RP2040-Zero e NOR do PS5](docs/ligacao.jpg)

</div>

## Download

1. Abra a aba **[Releases](../../releases/latest)** e baixe `Conversor_HDMI_PS5_v1.3.zip`.
2. Extraia o ZIP (botão direito, **Extrair tudo**).
3. Abra `Conversor_HDMI_PS5.exe` dentro da pasta. Não precisa instalar, mas
   a pasta `_internal` tem de ficar junto do exe.

SHA256 do ZIP:
`a325d6671c14a28331a7d04c5f88615286b6844117f4dc39c2820f5966c1cd0b`

## 🌐 Three languages

**English:** the world's first software for HDMI conversion on the PS5 NOR.
Felipe Calmon completed the study started by Thiago Max and passed on to TXD
Games, and developed the program. It is a bench tool that converts the HDMI type stored in the PS5 NOR
between Realtek, Panasonic and Nuvoton, recalculating the block checksum so the
console does not beep. Reads and writes the NOR through an RP2040 or a CH341A,
and saves a backup of the original before converting. Download the ZIP from
[Releases](../../releases/latest), extract it and run the exe inside the folder.

**Español:** el primer software del mundo para la conversión de HDMI en la NOR
de la PS5. Felipe Calmon concluyó el estudio iniciado por Thiago Max y entregado a
TXD Games, y desarrolló el programa. Es una herramienta de banco que convierte el tipo de HDMI guardado en la
NOR de la PS5 entre Realtek, Panasonic y Nuvoton, recalculando el checksum del
bloque para que la consola no pite. Lee y graba la NOR mediante un RP2040 o un
CH341A, y guarda una copia del original antes de convertir. Descarga el ZIP en
[Releases](../../releases/latest), extráelo y abre el exe de la carpeta.

## Interposer Realtek

Converte o HDMI do PS5 para Nuvoton direto no hardware.
**[Onde comprar o Interposer Realtek](https://infinitygames.com.br/realtek/)**

## Créditos

- **Início do estudo do offset de HDMI do PS5:** **Thiago Max**, que o repassou à **TXD Games**.
- **Conclusão dos estudos e desenvolvimento do software, o primeiro do mundo:** **Felipe Calmon**, InfinityGames.

## Aviso

Ferramenta de bancada, para técnicos. Use por sua conta e risco. O tipo de HDMI
gravado precisa corresponder ao CI físico (ou ao interposer) da placa, senão o
console não dá vídeo.

---

<div align="center">

© 2026 Felipe Calmon, InfinityGames. Todos os direitos reservados.

</div>
