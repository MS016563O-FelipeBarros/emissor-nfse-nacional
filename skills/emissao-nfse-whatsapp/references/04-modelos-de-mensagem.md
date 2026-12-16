# Referência 04: Modelos de mensagem

Textos prontos para cada momento. Adapte, mas seja breve.

---

## §1. Primeira execução: de onde vêm os pedidos?

> Vamos configurar uma vez e pronto. Me diga **de onde chegam os pedidos de nota**:
> - mande um **print da sua lista de conversas** do WhatsApp com os grupos/contatos dos clientes, **ou**
> - digite os nomes dos grupos e contatos, **ou**
> - diga "descobre você" e eu procuro conversas com pedidos de nota nos últimos 60 dias.
>
> Também me diga: quem do seu escritório participa dos grupos? E algum cliente pede nota por outro canal (e-mail, ligação)?

## §2. Resumo do mapeamento (para a pessoa validar)

```
MAPA DE PEDIDOS DE NOTA — confira
1. <Cliente> — <grupo/contato> — pede por <texto + foto | áudio | PDF>
   Gatilho: "<Emitir NF>" · Tomador vem: <na foto citada>
   Emitente: <CNPJ> · <regime> · <município> · alíquota SN <x%>
   Serviços/códigos usuais: <14.01.01 + .054>
   Confirmação do escritório: "<já emitimos>"
2. ...
Pontos de atenção: <ex.: Cliente C pede por áudio; histórico parcial no Cliente A>

Preferências:
• Rodar: [ ] só quando eu pedir  [ ] a cada __ min, das __h às __h
• Depois de emitir: [ ] só me avisar  [ ] rascunhar resposta no grupo para eu aprovar
Está certo?
```

## §3. Resumo da varredura

```
PEDIDOS DE NOTA NO WHATSAPP — <dd/mm hh:mm>
1. <Cliente> — <remetente>, <hh:mm> — "<serviço>" — R$ <valor>
   Tomador: <nome/CNPJ ou "falta CNPJ"> — STATUS: <PENDENTE | já atendido (motivo)>
2. <Cliente> — nenhum pedido novo
Pendentes: <n>
```

## §4. Proposta de códigos (antes de preencher)

> **<Cliente> → <tomador>, R$ <valor>**
> • Serviço: <cTribNac> + <complementar>: <por quê, em 1 linha>
> • NBS: <código>: <por quê>
> • IBS/CBS: <Sim/Não>: <regime + competência>
> • ISS: <sem retenção / retido>: <por quê>
> Vou preencher no Emissor.

## §5. Conferência

Use o modelo da referência 03, §5, e termine **sempre** com:
> **Posso emitir?** (sim/não)

## §6. Aviso do modo agendado

> 🔔 **<n> nota(s) pronta(s) para conferência**
> 1. <Cliente> → <tomador> — R$ <valor> (pedido de <remetente>, <hh:mm>)
> Abra o chat e responda **"sim"** para emitir, ou diga o que corrigir.

Se não houver pedidos:
> Nenhum pedido novo de nota (<dd/mm hh:mm>).

Se houver problema:
> ⚠ WhatsApp desconectado: escaneie o QR code na aba do Claude. / ⚠ Sessão do Emissor expirou: faça login de novo.

## §7. Nota emitida

> ✅ **NFS-e emitida**: <Cliente> → <tomador>, R$ <valor>
> Chave: `<chave>`
> Para baixar o XML, resolva o captcha na aba do Emissor (um por arquivo).

Depois do download:
> Arquivos em Downloads: `<chave>.xml` e `<chave>.pdf`.

## §8. Resposta no grupo (só com "sim" para o texto exato)

> Boa tarde, já emitimos a nota de R$ <valor> para <tomador>. Segue o PDF.

Antes de enviar, pergunte:
> Posso enviar no grupo "<nome>" a mensagem acima, com o PDF `<chave>.pdf` anexado?
