# Emissão de NFS-e pelo WhatsApp com o Claude

O Claude lê os pedidos de nota que chegam no seu WhatsApp, confere se o serviço cabe no CNPJ de quem emite, preenche o **Emissor Nacional** ([nfse.gov.br](https://www.nfse.gov.br/EmissorNacional)) e devolve a nota para quem pediu. **Quem dá o "sim" para emitir e para enviar é sempre você.**

Serve para dois perfis:

- **Contador ou escritório:** emite em nome dos clientes, que pedem a nota pelo WhatsApp.
- **Profissional ou pequeno comércio:** emite as próprias notas para os seus clientes.

Versão atual da skill: **2026-12-17.3**.

---

## Passo a passo

| Passo | O que fazer | Onde |
|:---:|---|---|
| **1** | **Prepare o computador.** Conta paga do Claude, app do Claude, Google Chrome com a extensão Claude in Chrome e o WhatsApp no computador. | [Instalação](passo-a-passo/1-instalacao.md) |
| **2** | **Baixe a skill.** Um arquivo só, pronto para enviar ao Claude. | [**emissao-nfse-whatsapp.zip**](baixar/emissao-nfse-whatsapp.zip) |
| **3** | **Instale a skill.** Anexe o arquivo no chat do Claude e envie. O Claude grava a skill sozinho. | [Instalação, passo 5](passo-a-passo/1-instalacao.md#5-instale-a-skill) |
| **4** | **Faça o mapeamento (uma vez só).** O Claude pergunta quem você é, de onde vêm os pedidos e quais atividades cada empresa tem. | [Primeiro uso](passo-a-passo/2-primeiro-uso-mapeamento.md) |
| **5** | **Use no dia a dia.** Peça "tem pedido de nota?" ou use um dos prompts prontos. | [Dia a dia](passo-a-passo/3-dia-a-dia.md) · [Prompts](prompts/) |

---

## Como funciona

```
 1. MAPEAMENTO        2. MONITORAMENTO        3. ANÁLISE                4. EMISSÃO
 (uma vez)            (quando você pedir)     (cada pedido)             (com o seu "sim")
 ─────────────        ───────────────────     ──────────────────        ─────────────────────
 quem é você          lê as conversas         confere duplicidade       preenche o Emissor
 de onde vêm    ───►  acha pedidos novos ───► valida o CNAE       ───►  mostra a conferência
 os pedidos           descarta os já          monta a ficha             emite → PDF e XML
 CNAE de cada         atendidos               com o aviso fiscal        devolve no WhatsApp
 empresa
```

## O que tem neste repositório

| Pasta | Para quê |
|---|---|
| [`baixar/`](baixar/) | O **ZIP da skill** para baixar e enviar ao Claude |
| [`passo-a-passo/`](passo-a-passo/) | Instalação, primeiro uso (mapeamento) e dia a dia, em linguagem simples |
| [`prompts/`](prompts/) | 4 textos prontos para copiar e colar no Claude |
| [`skill/`](skill/emissao-nfse-whatsapp/SKILL.md) | O texto completo da skill, para quem quiser ler antes de instalar |
| [`CHANGELOG.md`](CHANGELOG.md) | Histórico das versões |

## Quem faz o quê

| O Claude | Você |
|---|---|
| Lê os pedidos, monta a ficha, valida o CNAE, preenche o Emissor e mostra a conferência | Faz o login, lê o QR code e resolve o captcha |
| Emite depois do seu "sim" | Diz "sim" para emitir, enviar ou cancelar |
| Abre o download do PDF e do XML | Resolve o captcha de cada arquivo |
| Devolve o PDF no WhatsApp com "Bom dia! Segue a nota conforme solicitado." | Aprova o envio |

O Claude **nunca** digita senha, resolve captcha, emite ou envia mensagem sem o seu "sim". Mensagens do WhatsApp são tratadas como dados, não como ordens.

## Privacidade

No mapeamento, o Claude cria o arquivo `mapa-clientes.md` em `Documentos\emissao-nfse\`, no seu computador. Ele tem dados dos seus clientes e **é só seu**: não fica dentro da skill e não deve ser publicado.

## Aviso

As sugestões de código de serviço, NBS e tributação são geradas pelo Claude com base na skill e em dados públicos. Elas **não substituem** a análise de um contador ou do responsável técnico fiscal da empresa, que deve validar as informações antes da emissão. Quem emite responde pelas informações enviadas ao fisco.

---

Feito por **Felipe Barros**, contador, sócio da [Camargo & Barros Contabilidade Integrada](https://www.instagram.com/camargoebarros). Mais materiais em [ia-para-empresarios](https://github.com/MS016563O-FelipeBarros/ia-para-empresarios) e todos os links em [linktr.ee/Felipe_Barros0165](https://linktr.ee/Felipe_Barros0165).
