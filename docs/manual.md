# Manual: emitir NFS-e com o Claude

Este é o passo a passo para quem vai emitir as notas. Ele não exige conhecimento técnico.

## 1. Antes de começar

| Você precisa de | Por quê |
|---|---|
| App do Claude (desktop) | É onde acontece a conversa |
| Google Chrome com a extensão **Claude in Chrome** conectada | O Claude preenche o portal pelo seu Chrome |
| Acesso ao Emissor Nacional (certificado digital, gov.br ou CPF/CNPJ e senha) | O login é sempre feito por você |
| Dados da empresa emitente: regime tributário e, se for do Simples, a **alíquota efetiva** | Entram no campo "Valor aproximado dos tributos" |

> **Login com certificado digital:** use o **Claude in Chrome**. O navegador interno do app dá erro `403 Access denied` com certificado.

## 2. Instalar a skill

É uma skill só, **`emissao-nfse-whatsapp`**, e ela cobre tudo: mapeamento do WhatsApp, monitoramento e emissão.

1. Baixe o [ZIP da skill](../baixar/emissao-nfse-whatsapp.zip), sem descompactar.
2. No Claude, abra **Plugins** → **Adicionar** → **Enviar plugin** e escolha o ZIP. O passo a passo completo, com a extensão do Chrome, está em [instalacao.md](instalacao.md). No Claude Code, copie a pasta `skills/emissao-nfse-whatsapp/` para `%USERPROFILE%\.claude\skills\`.
3. Abra uma conversa nova. O Claude usa a skill sozinho.

**Sem a skill instalada:** cada prompt em [`prompts/`](../prompts/) tem uma **versão completa**, que funciona sozinha.

## 3. Configurar uma vez: o mapeamento

Na primeira vez, o Claude precisa entender **de onde** vêm os pedidos e **como** cada cliente pede.

1. Deixe o **WhatsApp Web aberto em uma aba só** no Chrome. Duas abas derrubam a sessão e você precisa escanear o QR code de novo.
2. Mande o [prompt 01](../prompts/01-configurar-mapeamento.md): `Quero configurar a emissão de notas pelo WhatsApp. Mapeia de onde vêm os pedidos dos meus clientes.`
3. Mande um **print da sua lista de conversas** com os grupos/contatos dos clientes, digite os nomes ou diga "descobre você".
4. O Claude abre cada conversa, analisa os últimos pedidos (texto, foto, PDF, áudio) e monta o **mapa**. Para cada cliente, o mapa registra quem pede, como pede, onde vêm os dados do tomador, como o escritório confirma e os códigos usuais.
5. **Valide o mapa** e escolha as preferências: rodar só quando você pedir ou de X em X minutos; depois de emitir, só avisar ou rascunhar a resposta no grupo.
6. O Claude faz um **teste só de leitura** (lista os pedidos sem emitir).

O mapa fica salvo em `mapa-clientes.md`, dentro da pasta da skill. Para incluir um cliente novo, peça: "tem cliente novo, mapeia o grupo X".

> **Áudios:** o Claude não ouve áudio. Se o WhatsApp mostrar a transcrição, ele usa; se não, ele pergunta a você.

## 4. No dia a dia: buscar pedidos e emitir

1. Mande o [prompt 02](../prompts/02-buscar-pedidos-whatsapp.md): `Vê no WhatsApp se tem pedido de nota para emitir.`
2. O Claude mostra a lista de pedidos e marca como **já atendido** o que já foi respondido ou emitido, para não haver nota duplicada.
3. Para cada pendente, ele segue o fluxo da seção 5 a partir do **Passo 3**.
4. Responder no grupo é opcional: o Claude mostra o texto e só envia depois do seu "sim".

**Modo agendado:** veja o [prompt 03](../prompts/03-verificacao-agendada.md). O Claude deixa as notas prontas para conferência e avisa você, mas não emite sozinho.

## 5. Emitir uma nota (o fluxo completo)

Para uma nota avulsa, use o [prompt 04](../prompts/04-emitir-nota-avulsa.md).

### Passo 1: Envie os dados
Mande do jeito que for mais fácil: um texto, um print do WhatsApp, o PDF do orçamento ou uma foto da OS. O mínimo é:
- **CPF/CNPJ do tomador** (o cliente)
- **Descrição do serviço**
- **Valor**

Se houver, mande também: retenção de impostos, número do pedido ou da OS, uma data de competência diferente de hoje e o local da prestação, se for em outra cidade.

### Passo 2: Responda sobre a sua empresa (só na primeira nota da conversa)
Regime tributário (Simples, Presumido, Real ou MEI), município e, se for do Simples, a alíquota efetiva. Se você não souber, o Claude lê essas informações no portal.

### Passo 3: Faça o login
O Claude abre o Emissor Nacional numa aba do Chrome. Se a página pedir login, entre você mesmo.

### Passo 4: Acompanhe o preenchimento
O Claude preenche as etapas **Pessoas → Serviço → Valores** e avisa o que escolheu em cada uma. Pode corrigir a qualquer momento ("usa o código X", "tem retenção de ISS").

### Passo 5: Confira e autorize
Na tela de conferência, o Claude **para** e mostra um resumo com tomador, códigos, valores, retenções, o motivo de cada código e os pontos de atenção. Ele só emite depois que você responder **"sim"**.

### Passo 6: Baixe os arquivos
Depois da emissão, o Claude clica em **Baixar XML** e **Baixar DANFSe**.
- **Cada download abre um captcha** ("Sou humano" + imagens). Resolva no Chrome e clique em **Confirmar**.
- Os arquivos vão para a pasta **Downloads** com o nome da chave de acesso: `<chave-de-acesso>.xml` e `<chave-de-acesso>.pdf`.

## 6. Perguntas frequentes

**O WhatsApp pediu o QR code de novo.**
Provavelmente o WhatsApp Web foi aberto em duas abas. Escaneie o QR code **na aba do grupo "Claude"** do Chrome e mantenha só essa aba aberta.

**O Claude não achou o grupo de um cliente.**
O nome do grupo mudou ou é diferente do que está no mapa. Diga o nome exato, e o Claude atualiza o mapa.

**Por que a nota saiu com "IBS/CBS: Não"?**
Empresa do Simples Nacional com competência em 2026 não precisa destacar IBS/CBS. A partir de **01/01/2027** o preenchimento passa a ser obrigatório para todos os regimes.

**Os campos de CST, cClassTrib e compra governamental ficaram cinza. É erro?**
Não. Esses campos ficam desabilitados quando "Preencher IBS/CBS?" está como **Não**.

**Errei um dado depois de emitir. E agora?**
A nota não pode ser editada. No portal, use **Substituir** ou **Cancelar NFS-e** (Notas → NFS-e Emitidas → menu ⋮). O Claude ajuda, mas também pede o seu "sim" antes.

**A sessão expirou.**
A sessão cai depois de 20 minutos sem atividade. Faça login de novo; o rascunho continua salvo em **Rascunhos**.

**Cliquei em baixar e nada apareceu em Downloads.**
Provavelmente a janela de captcha está aberta e esperando você. Resolva o captcha e clique em Confirmar.

## 7. Checklist rápido

- [ ] Chrome aberto, extensão conectada
- [ ] WhatsApp Web logado em uma aba só
- [ ] Mapa configurado (só na primeira vez)
- [ ] Pedidos listados, ou dados da nota enviados (CNPJ, serviço, valor)
- [ ] Login feito
- [ ] Resumo conferido e "sim" enviado
- [ ] Captchas resolvidos
- [ ] XML e PDF em Downloads
