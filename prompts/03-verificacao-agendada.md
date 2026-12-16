# Prompt 03: Verificação agendada (de X em X minutos)

O Claude olha o WhatsApp sozinho de tempos em tempos e **deixa as notas prontas para você conferir**.

> **Importante:** no modo agendado, o Claude **não emite**. Ele encontra o pedido, prepara a nota até a tela de conferência e **avisa você**. O "sim" e os captchas continuam com você. Assim, nenhuma nota sai errada ou duplicada sem alguém olhando.

## Opção A: pedir ao Claude para agendar

```text
Quero que você verifique o WhatsApp a cada 30 minutos, das 8h às 18h, de segunda a sexta,
e me avise quando tiver nota pronta para conferir.
```

O Claude confirma a frequência e cria a tarefa agendada com o prompt da Opção B.

## Opção B: criar a tarefa manualmente

No app do Claude, crie uma **tarefa agendada** com a frequência que quiser e este prompt:

```text
[Verificação agendada de NFS-e]
Use a skill "emissao-nfse-whatsapp" no MODO AGENDADO:
1. Reutilize a aba do WhatsApp Web no Claude in Chrome (não abra outra). Se pedir QR code,
   apenas avise: "WhatsApp desconectado, escaneie o QR na aba do Claude".
2. Leia as conversas do mapa-clientes.md desde a última verificação e liste os pedidos de nota.
3. Descarte os já atendidos (confirmação do escritório ou nota já emitida no Emissor).
4. Para cada pendente: proponha os códigos e preencha no Emissor Nacional até a conferência.
   NÃO clique em "Emitir NFS-e".
5. Termine com um aviso curto:
   "N nota(s) pronta(s) para conferência: <cliente> – <tomador> – R$ <valor>. Responda 'sim'."
   Sem pedidos: "Nenhum pedido novo de nota."
6. Atualize "Última execução" no mapa-clientes.md.
Nunca envie mensagem no WhatsApp, nunca resolva captcha, nunca emita.
```

## Opção C: Claude Code no terminal

```text
/loop 30m Use a skill emissao-nfse-whatsapp no modo agendado: liste os pedidos de nota pendentes e prepare até a conferência, sem emitir.
```

## Boas práticas

- Deixe o Chrome aberto com a extensão conectada e **uma única aba** do WhatsApp Web.
- A sessão do Emissor Nacional cai depois de 20 minutos parada. A tarefa avisa quando isso acontecer; você faz o login de novo, e o rascunho continua salvo em **Rascunhos**.
- Para parar: peça "pare a verificação agendada de notas" ou remova a tarefa em Tarefas agendadas.
