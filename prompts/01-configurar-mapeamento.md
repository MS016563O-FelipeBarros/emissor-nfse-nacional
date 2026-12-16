# Prompt 01: Configurar (mapear de onde vêm os pedidos)

Use **uma vez**, logo depois de instalar a skill, ou quando entrar um cliente novo.

**Antes de começar:** Chrome aberto com a extensão **Claude in Chrome** conectada e o **WhatsApp Web** logado em **uma aba só**.

## Versão curta (com a skill instalada)

```text
Quero configurar a emissão de notas pelo WhatsApp. Mapeia de onde vêm os pedidos dos meus clientes.
```

Depois, mande junto ou quando o Claude pedir:
- um **print da sua lista de conversas** com os grupos/contatos dos clientes, **ou**
- os **nomes** dos grupos/contatos, **ou**
- "**descobre você**".

## Versão completa (sem a skill instalada)

```text
Você vai configurar meu assistente de emissão de NFS-e pelo WhatsApp. Use o Claude in Chrome.

1. Me pergunte de onde chegam os pedidos de nota: eu mando um print da lista de conversas,
   digito os nomes, ou peço para você descobrir (busca por "nota", "NF", "emitir" nos últimos
   60 dias, e eu confirmo a lista). Pergunte também quem do meu escritório participa dos grupos.
2. No WhatsApp Web (uma aba só; se pedir QR code, pare e me avise), abra cada conversa e
   analise os últimos 3 pedidos de nota ou 60 dias:
   quem pede, como pede (texto, print/foto, PDF, áudio), a frase que inicia o pedido, onde vêm
   os dados do tomador, o valor, os extras (retenção, nº de OS) e como o escritório confirma
   ("já emitimos", envio do PDF).
   Abra as fotos para ler os dados. Você não consegue ouvir áudio: se não houver transcrição,
   marque "pede por áudio" e me pergunte como tratar.
3. Para cada cliente, descubra o CNPJ emitente, o regime (e a alíquota do Simples), o município e
   os códigos já usados em notas anteriores no Emissor Nacional.
4. Monte o MAPA (cliente, conversa, como pede, gatilho, onde vem o tomador, confirmação, códigos
   usuais, observações) e me mostre para eu validar.
5. Pergunte minhas preferências: rodar só quando eu pedir ou de X em X minutos; depois de emitir,
   só me avisar ou rascunhar a resposta no grupo para eu aprovar.
6. Salve o mapa e faça um teste SÓ DE LEITURA: liste os pedidos que você encontraria agora
   (pendente ou já atendido). Não emita nada.

Regras: só leia o WhatsApp, não envie mensagens; nunca digite senha nem resolva captcha.
```

## O que esperar

> **Claude:** Vamos configurar uma vez e pronto. Me diga de onde chegam os pedidos de nota…
> **Você:** *(manda o print)* Esses três grupos e a Fulana no privado. No grupo estamos eu e o meu sócio.
> **Claude:** Achei as 4 conversas. Analisando o histórico… *(abre cada uma)*
> ```
> MAPA DE PEDIDOS DE NOTA — confira
> 1. Cliente A — grupo — texto + foto citada · gatilho "Emitir Nfe" · confirma "já emitimos"
>    Simples 6% · Campo Grande/MS · códigos usuais 14.01.01 + .054
> 2. Cliente D — privado — pede por ÁUDIO (sem transcrição) → como prefere tratar?
> ...
> ```
> Rodar só quando você pedir ou a cada X minutos?
