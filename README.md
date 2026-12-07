# DIG! — cópia pública do registro do sorteio

Este repositório guarda, fora do servidor do jogo, uma cópia de cada
**âncora** do registro público do sorteio do
[DIG! Caça ao Tesouro](https://dig.sistemas4u.com.br/transparencia).

A API do jogo grava aqui sozinha, a cada 5 minutos, as âncoras novas. Ninguém
escreve à mão. A chave que grava só alcança este repositório, e o ramo `main`
não aceita reescrita nem exclusão: o que entrou fica, com a data do envio
guardada pelo GitHub.

## O que é uma âncora

O registro público do sorteio é uma corrente: cada entrada (a promessa de uma
escavação, o resultado dela, um abandono) leva o hash da anterior. O hash da
última entrada, a **cabeça**, resume o registro inteiro até ali. A cada
5 minutos, se o registro andou, uma autoridade de carimbo de tempo de fora
(DigiCert; Sectigo se a primeira não responder) carimba a cabeça. Isso é a
âncora.

Se alguém refizer o registro depois — mudar, tirar ou trocar a ordem de
qualquer entrada —, a cabeça daquela entrada em diante muda e deixa de bater
com a cópia daqui.

## Só hashes e carimbos

Nada de explorador: nenhum apelido, conta, e-mail ou lugar.

- `ancoras/AAAA-MM.jsonl` — uma linha por âncora, no mês do carimbo (UTC):

  ```json
  {"seq":7,"cabeca":"e4da9a5e…","hora":"2026-12-06T21:57:59.000Z","autoridade":"DigiCert SHA256 RSA4096 Timestamp Responder 2026 1"}
  ```

  `seq` é o número da entrada do registro que a âncora fecha; `cabeca`, o hash
  dessa entrada; `hora` e `autoridade`, de quem carimbou e quando.

- `carimbos/AAAA-MM/<seq>.tsr` — o carimbo (RFC 3161, `TimeStampToken` em
  DER) dos bytes `dig-ancora/1|<seq>|<cabeca>`.

## Como conferir

**No navegador.** Em
[dig.sistemas4u.com.br/transparencia](https://dig.sistemas4u.com.br/transparencia),
o botão "Conferir o registro inteiro neste navegador" baixa o registro do
jogo, refaz a corrente e compara cada âncora daqui com a cabeça da mesma
entrada. Se uma delas não bater, ou se o registro tiver menos entradas do que
a cópia, a página diz que não confere.

**Por fora.** O registro está em
`https://dig.sistemas4u.com.br/v1/transparencia/registro?desde=1&n=500`
(em páginas de até 500). A regra do hash de cada entrada está na página de
transparência.

**O carimbo, com OpenSSL** (exemplo da âncora da entrada nº 7):

```sh
printf 'dig-ancora/1|7|<cabeca da linha>' > dados.txt
openssl ts -verify -token_in -in carimbos/2026-12/7.tsr -data dados.txt -CAfile <lista de raízes do sistema>
```

A lista de raízes do sistema (por exemplo `/etc/ssl/certs/ca-certificates.crt`
no Linux) já traz a raiz da DigiCert e a da Sectigo. A resposta esperada é
`Verification: OK`.
