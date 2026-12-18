# Passo 1: Instalação (uma vez só)

Reserve uns 15 minutos. Você faz isso uma vez por computador.

| # | O que | Onde |
|:---:|---|---|
| 1 | Conta paga do Claude | [claude.com/pricing](https://claude.com/pricing) |
| 2 | App do Claude no computador | [claude.com/download](https://claude.com/download) |
| 3 | Extensão Claude in Chrome | [claude.com/chrome](https://claude.com/chrome) |
| 4 | WhatsApp no computador | App instalado (recomendado) ou WhatsApp Web |
| 5 | A skill | [emissao-nfse-whatsapp.zip](../baixar/emissao-nfse-whatsapp.zip) |
| 6 | Emissor Nacional aberto no Chrome | [nfse.gov.br/EmissorNacional](https://www.nfse.gov.br/EmissorNacional) |

---

## 1. Conta do Claude

A extensão Claude in Chrome só funciona nos **planos pagos** (Pro ou superior). Assine em [claude.com/pricing](https://claude.com/pricing).

## 2. App do Claude

Baixe em [claude.com/download](https://claude.com/download), instale e entre com a sua conta. Use o **app de computador**: no navegador ou no celular, a skill não consegue ler o WhatsApp instalado no computador.

## 3. Extensão Claude in Chrome

É ela que deixa o Claude preencher o Emissor Nacional **no seu Chrome**, com o seu login.

1. No **Google Chrome**, abra [claude.com/chrome](https://claude.com/chrome).
2. Clique em **Add to Chrome** (Adicionar ao Chrome). Isso abre a [página da extensão na Chrome Web Store](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn).
3. Clique em **Usar no Chrome** e confirme.
4. No ícone de quebra-cabeça do Chrome, **fixe** a extensão do Claude.
5. Clique no ícone do Claude e entre com a sua conta.

> **Login com certificado digital** só funciona no Chrome com a extensão. No navegador interno do app do Claude aparece o erro `403 Access denied`.

## 4. WhatsApp no computador

A skill funciona de dois jeitos:

| Canal | Como o Claude usa | Quando escolher |
|---|---|---|
| **App do WhatsApp instalado** (recomendado) | Controla a janela do app no seu computador | Mostra o histórico completo |
| **WhatsApp Web** | Pelo Chrome, com a extensão | Se você não tem o app instalado |

Nos dois casos, o **celular precisa estar ligado e com internet**. No WhatsApp Web, deixe **uma aba só** aberta: duas abas derrubam a sessão.

Na primeira vez, o app do Claude pede permissão para controlar o WhatsApp. Quem aprova é você.

## 5. Instale a skill

1. Baixe o arquivo **[emissao-nfse-whatsapp.zip](../baixar/emissao-nfse-whatsapp.zip)** (botão de download, à direita) e descompacte. Dentro há a pasta `emissao-nfse-whatsapp` com o arquivo `SKILL.md`.
2. Abra uma **conversa nova** no app do Claude.
3. **Anexe o arquivo `SKILL.md`** (clipe ou arrastar) e envie, com ou sem texto. Pode escrever só "instala isso".
4. O Claude grava a skill no seu computador, diz qual canal do WhatsApp recomenda e já começa o mapeamento ([passo 2](2-primeiro-uso-mapeamento.md)).

**Outro jeito: pelas configurações.** No Claude, abra **Configurações → Capacidades** e ligue **Execução de código e criação de arquivos**. Depois envie o **ZIP inteiro, sem descompactar**, em **Plugins → Adicionar → Enviar plugin** (em algumas versões: **Personalizar → Skills → + → Enviar uma skill**). O guia oficial está em [Using Skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude).

**Claude Code:** copie a pasta `emissao-nfse-whatsapp` para `%USERPROFILE%\.claude\skills\` (Windows) ou `~/.claude/skills/` (Mac/Linux).

**Para conferir:** numa conversa nova, pergunte `Quais skills você tem?`. A `emissao-nfse-whatsapp` tem que aparecer.

**Atualizar para uma versão nova:** faça o mesmo de novo. O Claude compara as versões, guarda a antiga como backup e mantém o que já aprendeu com você.

## 6. Emissor Nacional aberto no Chrome

1. Clique no ícone da extensão do Claude no Chrome. Ele cria um **grupo de abas do Claude**.
2. Nesse grupo, abra [nfse.gov.br/EmissorNacional](https://www.nfse.gov.br/EmissorNacional) e **faça você o login** (certificado digital, gov.br ou senha).

> O Claude só enxerga as abas do **grupo do Claude**. Uma aba logada fora do grupo, em outro perfil do Chrome ou em janela anônima não vale. Se precisar, arraste a aba já logada para dentro do grupo.

A sessão do Emissor cai depois de 20 minutos parada. É só entrar de novo: o rascunho fica salvo em **Rascunhos**.

---

Pronto. Siga para o **[Passo 2: Primeiro uso (mapeamento)](2-primeiro-uso-mapeamento.md)**.
