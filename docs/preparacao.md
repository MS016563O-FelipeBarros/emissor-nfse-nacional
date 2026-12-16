# Preparação: receber o pedido no WhatsApp e emitir a nota com o Claude

## O que tem nesta pasta

```
emissor-nfse-nacional/
├── baixar/emissao-nfse-whatsapp.zip  ← A SKILL pronta (é este arquivo que você envia ao Claude)
├── skills/emissao-nfse-whatsapp/     ← a mesma skill, em pasta (para o Claude Code)
│   ├── SKILL.md
│   ├── references/ (01 mapeamento · 02 WhatsApp · 03 Emissor · 04 mensagens)
│   ├── templates/mapa-clientes.exemplo.md
│   └── mapa-clientes.md              ← seu mapa (criado no 1º uso; fica fora do Git)
├── prompts/                          ← textos para colar no chat (não são importados)
└── docs/preparacao.md                ← este arquivo
```

---

## 1. Antes de tudo (uma vez só)

| # | O que fazer | Como conferir |
|---|---|---|
| 1 | Instalar o **app do Claude** (desktop) e entrar na sua conta | O app abre normalmente |
| 2 | Instalar a extensão **Claude in Chrome** no Google Chrome e conectá-la ao app | No app aparece o Chrome conectado; a extensão mostra "conectado" |
| 3 | No **Chrome**, entrar no **WhatsApp Web** (web.whatsapp.com) com **"Continuar conectado"** marcado | As conversas aparecem |
| 4 | No **Chrome**, entrar no **Emissor Nacional** (nfse.gov.br/EmissorNacional) com o **CNPJ da empresa que vai emitir** (certificado, gov.br ou senha) | Aparece "LOGADO COMO: <CNPJ>" |
| 5 | **Importar a skill** (seção 2) | O Claude reconhece a skill numa conversa nova |
| 6 | Ter em mãos: o **regime** de cada empresa emitente e, se for do Simples, a **alíquota efetiva** | Vai ser perguntado no mapeamento |

## 2. Importar a skill

**App do Claude (desktop ou claude.ai):** baixe o [ZIP da skill](../baixar/emissao-nfse-whatsapp.zip) e envie em **Plugins → Adicionar → Enviar plugin**. Não descompacte. Passo a passo com os menus e a extensão do Chrome: [instalacao.md](instalacao.md).

**Claude Code:** copie a pasta `emissao-nfse-whatsapp` para `%USERPROFILE%\.claude\skills\`.

**Para testar:** abra uma conversa nova e pergunte "quais skills você tem?". A `emissao-nfse-whatsapp` deve aparecer na lista.

## 3. Regras de ouro para não travar

1. **WhatsApp Web em UMA aba só.** Duas abas derrubam a sessão e você precisa escanear o QR code de novo. Se o Claude abrir a aba dele (no grupo de abas "Claude"), feche a sua.
2. **Login, QR code e captcha são sempre seus.** O Claude para e pede.
3. **O Emissor tem que estar logado no CNPJ da empresa do pedido.** O Claude confere e avisa se estiver em outro CNPJ.
4. **Cada download (XML e PDF) pede um captcha.** Fique por perto no fim da emissão.
5. **A sessão do Emissor cai depois de 20 minutos parada.** É só entrar de novo; o rascunho fica salvo em "Rascunhos".

## 4. Primeira vez: o mapeamento

Numa conversa nova, cole o texto do `prompts/01-configurar-mapeamento.md` (versão curta):

```
Quero configurar a emissão de notas pelo WhatsApp. Mapeia de onde vêm os pedidos dos meus clientes.
```

Mande um **print da sua lista de conversas** com os grupos dos clientes e diga quem do escritório participa dos grupos. Depois, valide o mapa que o Claude mostrar e escolha as preferências.

> Para refazer o mapeamento do zero, apague o `mapa-clientes.md` (o modelo fica em `templates/`).

## 5. No dia a dia: pedido chegou no WhatsApp → nota emitida

```
Vê no WhatsApp se tem pedido de nota para emitir.
```

O que acontece:
1. O Claude lê as conversas do mapa e lista os pedidos (**pendente** ou **já atendido**).
2. Para cada pendente, ele propõe os códigos e explica o motivo.
3. Ele preenche o Emissor e para na conferência: **"Posso emitir?"** → você responde **"sim"**.
4. Emite e informa a chave → você resolve o **captcha** de cada download.
5. O XML e o PDF chegam em **Downloads** (o nome do arquivo é a chave de acesso).
6. (Opcional) Ele rascunha a resposta no grupo e só envia com o seu "sim".

## 6. Automático (de X em X minutos)

Use o `prompts/03-verificacao-agendada.md`. No modo agendado, o Claude **prepara a nota até a conferência e avisa**, mas **não emite sozinho**. Você volta e dá o "sim".

## 7. Problemas comuns

| Aconteceu | Faça |
|---|---|
| WhatsApp pediu o QR code | Escaneie **na aba do grupo "Claude"** e feche as outras abas do WhatsApp |
| "Não foi possível…" ao abrir a foto do pedido | Espere o WhatsApp sincronizar; se não abrir, mande o CNPJ do tomador no chat |
| Pedido em **áudio** | O Claude não ouve áudio; ele usa a transcrição do WhatsApp ou pergunta a você |
| Nada chegou em Downloads | O captcha está aberto esperando você |
| Logado no CNPJ errado | Saia e entre no Emissor com o CNPJ da empresa do pedido |
