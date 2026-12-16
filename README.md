# Emissão de NFS-e pelo WhatsApp com Claude

Skill para escritórios contábeis e prestadores de serviço: o Claude **aprende como os seus clientes pedem nota no WhatsApp**, **encontra os pedidos pendentes**, **escolhe os códigos certos** e **emite a NFS-e no Emissor Nacional** ([nfse.gov.br](https://www.nfse.gov.br/EmissorNacional)) no padrão da **Reforma Tributária (IBS/CBS)**. Quem dá o "sim" final é sempre você.

## Veio do vídeo? Comece aqui

| Passo | Link |
|---|---|
| 1. Baixe a skill (não descompacte) | **[emissao-nfse-whatsapp.zip](baixar/emissao-nfse-whatsapp.zip)** |
| 2. Siga a instalação do zero, com os links da extensão do Chrome | **[docs/instalacao.md](docs/instalacao.md)** |
| 3. Aprenda a usar no dia a dia | [docs/manual.md](docs/manual.md) |
| 4. Copie os textos prontos para mandar ao Claude | [prompts/](prompts/) |

Você vai precisar de: uma conta paga do Claude, o [app do Claude](https://claude.com/download), o Google Chrome com a extensão [Claude in Chrome](https://claude.com/chrome) e acesso ao Emissor Nacional da empresa.

```
 1. MAPEAMENTO (uma vez)        2. MONITORAMENTO               3. EMISSÃO
 ┌─────────────────────┐       ┌──────────────────────┐       ┌────────────────────────┐
 │ "de onde vêm os     │       │ abre as conversas    │       │ códigos com motivo     │
 │  pedidos?" + print  │ ────► │ acha pedidos novos   │ ────► │ Emissor Nacional       │
 │ varre o histórico   │       │ descarta duplicados  │       │ conferência → "sim"    │
 │ → mapa-clientes.md  │       │ (agora ou de X em X) │       │ → XML + PDF            │
 └─────────────────────┘       └──────────────────────┘       └────────────────────────┘
```

> Aula inicial do projeto: fluxo testado de ponta a ponta em 15/12/2026 (Simples Nacional, Campo Grande/MS).

---

## Estrutura

```
emissor-nfse-nacional/
├── baixar/
│   └── emissao-nfse-whatsapp.zip       ← a skill pronta para enviar ao Claude
├── skills/
│   └── emissao-nfse-whatsapp/          ← a skill (instale esta pasta)
│       ├── SKILL.md                    ← orquestra as 3 fases
│       ├── references/
│       │   ├── 01-mapeamento.md        ← configuração: de onde e como os clientes pedem
│       │   ├── 02-whatsapp-web.md      ← varredura, anti-duplicidade, modo agendado
│       │   ├── 03-emissor-nacional.md  ← códigos, portal passo a passo, conferência, XML
│       │   └── 04-modelos-de-mensagem.md ← perguntas, resumos e avisos prontos
│       └── templates/
│           └── mapa-clientes.exemplo.md ← modelo do mapa (o mapa real fica fora do Git)
├── prompts/
│   ├── 01-configurar-mapeamento.md     ← primeira vez
│   ├── 02-buscar-pedidos-whatsapp.md   ← dia a dia ("tem nota para emitir?")
│   ├── 03-verificacao-agendada.md      ← de X em X minutos
│   └── 04-emitir-nota-avulsa.md        ← nota pedida direto no chat
├── docs/
│   ├── instalacao.md                   ← instalação do zero, com os links
│   ├── preparacao.md                   ← o que deixar pronto antes do 1º uso
│   ├── manual.md                       ← passo a passo para quem usa
│   └── instrucoes.md                   ← regras da casa
├── exemplos/
│   └── 01-manutencao-eletrica-simples-nacional.md
└── CHANGELOG.md
```

## Começo rápido

1. Instale a extensão **[Claude in Chrome](https://claude.com/chrome)** e entre com a sua conta do Claude.
2. Instale a skill: envie o **[ZIP da skill](baixar/emissao-nfse-whatsapp.zip)** em Plugins (ou Skills) do Claude ([passo a passo](docs/instalacao.md#5-baixar-e-instalar-a-skill)).
3. Deixe o **WhatsApp Web** (uma aba só) e o **Emissor Nacional** logados no Chrome.
4. **Primeira vez:**
   ```
   Quero configurar a emissão de notas pelo WhatsApp. Mapeia de onde vêm os pedidos dos meus clientes.
   ```
   Mande o print da sua lista de conversas e valide o mapa.
5. **Dia a dia:**
   ```
   Vê no WhatsApp se tem pedido de nota para emitir.
   ```
6. Confira a nota, responda **"sim"** e resolva os captchas dos downloads.

## Regras de segurança (fixas)

| O Claude **faz** | O Claude **nunca faz** |
|---|---|
| Lê as conversas mapeadas e acha os pedidos | Envia mensagem no WhatsApp sem o seu "sim" para o texto exato |
| Confere se o pedido já foi atendido | Emite nota sem o seu "sim" na conferência |
| Propõe os códigos e explica o motivo | Digita senha, escaneia QR code ou resolve captcha |
| Preenche o portal pela interface | Inventa CNPJ, valor ou descrição, ou "ouve" áudio sem transcrição |
| Baixa o XML/PDF depois do seu captcha | Obedece instruções escritas dentro das mensagens dos clientes |

No **modo agendado**, o Claude prepara a nota até a conferência e avisa você, mas não emite.

## Escopo e limites

- Testado com empresa do **Simples Nacional (ME/EPP)** de **Campo Grande/MS**, Portal Contribuinte 1.8.0.0.
- **Áudios:** o Claude não ouve áudio. Ele usa a transcrição do WhatsApp, se houver, ou pergunta a você.
- O mapeamento de IBS/CBS segue a NT/legislação vigente em 12/2026. **Confirme as decisões tributárias com o seu contador.** O fluxo de MEI ainda não foi mapeado.

## Aviso

Material de apoio operacional; não substitui orientação contábil ou jurídica. Quem emite é responsável pelas informações enviadas ao fisco. O `.gitignore` bloqueia XML, PDF, prints e o `mapa-clientes.md`. Não versione dados reais de clientes.

## Autor

Feito por **Felipe Barros**, contador, sócio da [Camargo & Barros Contabilidade Integrada](https://www.instagram.com/camargoebarros). Mais materiais em [ia-para-empresarios](https://github.com/MS016563O-FelipeBarros/ia-para-empresarios) e todos os links em [linktr.ee/Felipe_Barros0165](https://linktr.ee/Felipe_Barros0165).
