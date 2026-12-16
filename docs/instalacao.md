# Instalação passo a passo (do zero)

Este guia é para quem nunca instalou uma skill no Claude. São 6 passos, e você faz uma vez só. Reserve uns 15 minutos.

| # | Passo | Onde |
|---|---|---|
| 1 | Ter uma conta paga do Claude | [claude.com/pricing](https://claude.com/pricing) |
| 2 | Instalar o app do Claude no computador | [claude.com/download](https://claude.com/download) |
| 3 | Instalar a extensão Claude in Chrome | [claude.com/chrome](https://claude.com/chrome) |
| 4 | Ligar a criação de arquivos | Configurações do Claude |
| 5 | Baixar e instalar a skill | Este repositório |
| 6 | Deixar o WhatsApp Web e o Emissor Nacional logados | Google Chrome |

---

## 1. Conta do Claude

A extensão **Claude in Chrome** só funciona nos **planos pagos** (Pro ou superior). Se você ainda usa o plano gratuito, faça a assinatura em [claude.com/pricing](https://claude.com/pricing).

## 2. App do Claude no computador

1. Baixe em [claude.com/download](https://claude.com/download) e instale.
2. Abra o app e entre com a mesma conta do passo 1.

## 3. Extensão Claude in Chrome

É ela que deixa o Claude ler o WhatsApp Web e preencher o Emissor Nacional **no seu Chrome**, com os seus logins.

1. Abra o **Google Chrome** e entre em [claude.com/chrome](https://claude.com/chrome).
2. Clique em **Add to Chrome** (Adicionar ao Chrome). Isso abre a [página da extensão na Chrome Web Store](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn).
3. Clique em **Usar no Chrome** e confirme.
4. Clique no ícone de quebra-cabeça do Chrome e **fixe** a extensão do Claude na barra.
5. Clique no ícone do Claude e entre com a sua conta.

> **Por que o Chrome, e não o navegador do próprio app?** O login no Emissor Nacional com **certificado digital** só funciona no Chrome, porque é lá que o certificado está instalado. No navegador interno do app aparece o erro `403 Access denied`.

## 4. Ligar a criação de arquivos

As skills precisam dessa opção ligada.

1. No Claude, abra **Configurações** → **Capacidades** (*Settings → Capabilities*).
2. Ligue **Execução de código e criação de arquivos** (*Code execution and file creation*). Em algumas versões o nome é **Criar e editar arquivos** (*Create and edit files*).

> Em conta de empresa (Team ou Enterprise), quem libera isso é o administrador da conta.

## 5. Baixar e instalar a skill

### 5.1 Baixe o arquivo da skill

Clique aqui: **[emissao-nfse-whatsapp.zip](../baixar/emissao-nfse-whatsapp.zip)** e depois no botão de download (seta para baixo, no canto direito).

O arquivo vai para a sua pasta **Downloads**. **Não descompacte**: o Claude recebe o ZIP do jeito que está.

### 5.2 Envie para o Claude

1. No Claude, clique em **Plugins** na barra lateral (ou abra [claude.ai/plugins](https://claude.ai/plugins)).
2. Clique em **Adicionar** (*Add*) → **Enviar plugin** (*Upload plugin*).
3. Escolha o arquivo `emissao-nfse-whatsapp.zip` em Downloads.
4. A skill aparece em **Seus plugins** (*Your plugins*). Confira se ela está **ligada**.

> **Vê "Personalizar" (*Customize*) na barra lateral, e não "Plugins"?** Então o caminho é: **Personalizar → Skills** → botão **+** → **Criar skill** → **Enviar uma skill** (*Upload a skill*).
>
> Os nomes dos menus mudam de vez em quando. O guia oficial, sempre atualizado, está em [Using Skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude).

### 5.3 Teste

Abra uma **conversa nova** e pergunte:

```text
Quais skills você tem?
```

A `emissao-nfse-whatsapp` tem que aparecer na lista.

### Para quem usa o Claude Code

Copie a pasta [`skills/emissao-nfse-whatsapp/`](../skills/emissao-nfse-whatsapp/) para `%USERPROFILE%\.claude\skills\` (Windows) ou `~/.claude/skills/` (Mac/Linux).

## 6. Deixar o Chrome pronto

1. No Chrome, entre no **WhatsApp Web** ([web.whatsapp.com](https://web.whatsapp.com)) e marque **Continuar conectado**. Deixe **uma aba só** do WhatsApp aberta: duas abas derrubam a sessão.
2. Na outra aba, entre no **Emissor Nacional** ([nfse.gov.br/EmissorNacional](https://www.nfse.gov.br/EmissorNacional)) com o CNPJ da empresa que vai emitir. Você mesmo faz o login, com certificado digital, gov.br ou senha.

## Pronto: primeira conversa

Abra uma conversa nova no Claude e mande:

```text
Quero configurar a emissão de notas pelo WhatsApp. Mapeia de onde vêm os pedidos dos meus clientes.
```

Daqui em diante, siga o [manual de uso](manual.md#3-configurar-uma-vez-o-mapeamento).

---

## Onde fica salvo o mapa de clientes

No mapeamento, o Claude cria o arquivo `mapa-clientes.md`, com os seus clientes e o jeito que cada um pede nota.

- **Claude Code:** o arquivo fica salvo na pasta da skill e é lido sozinho nas próximas vezes.
- **App do Claude (conversa):** a skill instalada pelo ZIP não guarda arquivos de uma conversa para outra. No fim do mapeamento, peça **"me entrega o mapa-clientes.md para eu salvar"**, guarde o arquivo e **anexe-o** nas próximas conversas junto com o pedido do dia a dia.

O mapa tem dados dos seus clientes. Não publique esse arquivo.

## Deu problema?

| Aconteceu | Faça |
|---|---|
| A skill não aparece em "Quais skills você tem?" | Confira se ela está ligada em Plugins (ou Skills) e se a criação de arquivos está ligada (passo 4). Abra uma conversa nova |
| Erro ao enviar o ZIP | Envie o ZIP baixado daqui, sem descompactar nem renomear |
| O Claude diz que não consegue usar o navegador | Abra o Chrome, clique no ícone da extensão e confira se você está logado |
| `403 Access denied` no Emissor | Você está no navegador interno do app. Use o Chrome com a extensão |
| O WhatsApp pediu o QR code de novo | Havia duas abas do WhatsApp Web. Escaneie na aba do Claude e feche as outras |
