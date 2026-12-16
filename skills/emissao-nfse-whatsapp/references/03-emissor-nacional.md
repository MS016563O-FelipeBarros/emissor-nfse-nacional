# Referência 03: Emissor Nacional NFS-e (parametrização e execução)

> Parte da skill `emissao-nfse-whatsapp`. Leia este arquivo na **Fase 3 (Emissão)**. Ele também funciona sozinho, para uma nota avulsa pedida direto no chat.

Este roteiro transforma um pedido simples ("emite uma nota de R$ 1.500 para o CNPJ X, manutenção de ar-condicionado") em uma NFS-e correta no Emissor Nacional, com os campos da Reforma Tributária. O Claude não só preenche: **explica à pessoa por que cada código foi escolhido** e avisa sobre riscos.

## 0. Fluxo da conversa (o comportamento padrão da skill)

Quando a pessoa pedir para emitir uma nota, siga este roteiro.

> **Se o pedido veio da Fase 2 (WhatsApp):** os Passos 1 e 2 já estão cumpridos com os dados do pedido e do `mapa-clientes.md`. Comece no Passo 3. Use os "códigos usuais" do mapa como ponto de partida e confira se combinam com a descrição.

**Passo 1. Peça a nota.** Se a mensagem não trouxer os dados, responda curto, por exemplo:
> "Vamos emitir! Me mande o print da conversa, o orçamento/OS ou digite: **CPF/CNPJ do cliente, descrição do serviço e valor**. Se tiver retenção, nº de pedido ou outra data de competência, mande junto."

Se os dados já vieram (texto, print de WhatsApp, PDF, foto de OS), **não pergunte de novo**: extraia tudo e pergunte só o que faltar.

**Passo 2. Conheça a empresa emitente** (só na primeira nota da conversa): regime (Simples Nacional / Presumido / Real / MEI), município e, se for SN, a alíquota efetiva. Se a pessoa não souber, leia no portal depois do login.

**Passo 3. Proponha a parametrização (seção 3)** com uma justificativa curta para cada código:
- cTribNac + Código Complementar Municipal
- NBS
- IBS/CBS (Sim/Não), CST, cClassTrib e IndOp
- ISS e retenções
Siga com a recomendação, a menos que a pessoa corrija.

**Passo 4. Preencha no navegador (seção 4).** Use o Claude in Chrome. O login é feito pela pessoa.

**Passo 5. Mostre a conferência (seção 5)** e pergunte **"Posso emitir?"**. Emita só depois do "sim".

**Passo 6. Entregue:** baixe o XML (e o DANFS-e, se pedido) e informe nº da nota, chave, valor e tomador.

Seja breve. A pessoa quer a nota certa, não um relatório.

## 1. Regras inegociáveis

1. **O login é sempre da pessoa.** Nunca digite senha nem escolha certificado. Para login com **certificado digital**, use o **Claude in Chrome** (o navegador interno do app dá erro 403). Login com senha ou gov.br funciona nos dois navegadores.
2. **Antes de clicar em "Emitir NFS-e", mostre o resumo final e espere um "sim" explícito.** A emissão não se desfaz; depois só é possível cancelar ou substituir.
3. Captcha (hCaptcha): se aparecer, quem resolve é a pessoa. Peça e aguarde.
4. Nunca invente CNPJ, valor ou descrição. Se faltar dado obrigatório, pergunte.
5. Baixar arquivos (XML/PDF) é um download: diga o nome do arquivo e peça permissão uma vez.

## 2. Dados mínimos a coletar

Se a pessoa já mandou um print, PDF, orçamento, OS ou texto, **extraia tudo dele primeiro** e pergunte só o que faltar.

| Obrigatório | Opcional (pergunte só se fizer sentido) |
|---|---|
| CPF/CNPJ do tomador (ou "consumidor não identificado") | Data de competência (padrão: hoje) |
| Descrição do serviço prestado | Retenção de ISS / INSS / IR / PIS-COFINS-CSLL (comum quando o tomador é PJ grande ou órgão público) |
| Valor do serviço | Nº do pedido, OS ou contrato (B2B) |
| | Local da prestação, se for diferente do município do prestador |
| | Compra governamental? (tomador é órgão público) |
| | Descontos |

Dados da **empresa emitente** (pergunte uma vez por sessão; quando possível, leia do próprio portal em "Meus dados" ou "Exibir detalhes do emitente"):
- Regime: **Simples Nacional** (e qual regime de apuração), **Lucro Presumido/Real**, ou MEI
- Município do prestador
- Se for SN: a alíquota efetiva do Simples (para o campo "Valor aproximado dos tributos")

## 3. Motor de decisão (da descrição até os códigos)

Faça isto **antes** de abrir o navegador e mostre o resultado para a pessoa validar.

### 3.1 Código de Tributação Nacional (cTribNac)
É o item da lista da LC 116/2003 no formato `II.SS.DD`. Escolha pela atividade real descrita, não pelo CNAE de forma automática. Exemplos:
- Manutenção ou conserto de máquinas, ar-condicionado, equipamentos → `14.01.01`
- Instalação e montagem de aparelhos e máquinas → `14.06.01`
- Desenvolvimento de software → `01.03.01` / `01.04.01`
- Consultoria → `17.01.01`
- Limpeza e conservação de imóveis → `07.10.01`
- Obras e construção civil → `07.02.01` (abre o bloco Obra)
Se houver duas leituras possíveis, apresente as duas e recomende uma.

### 3.2 Código Complementar Municipal
É uma lista **de cada município**, que aparece depois do cTribNac. Dentro dela, escolha a opção mais específica para a descrição. Exemplo: Campo Grande/MS, `14.01.01` → `.053 Manutenção de sistemas centrais de ar condicionado, ventilação e refrigeração`, ou `.011 Manutenção de máquinas de refrigeração e ventilação de uso industrial e comercial`. Leia a lista na tela e justifique a escolha.

### 3.3 NBS (Nomenclatura Brasileira de Serviços)
Use o código de 9 dígitos que corresponde ao cTribNac e ao bem ou serviço. Exemplos:
- Manutenção de equipamentos de uso comercial → `120016000`; de uso industrial → `120015000`; eletrodomésticos → `120018100`
- Software sob encomenda/manutenção → família `1150…`
- Construção → família `1010…`
- Manutenção elétrica (troca de disjuntor, circuito, fiação) → `101061100` (instalação de fiação elétrica e componentes). Em Campo Grande/MS, o complementar de `14.01.01` é `.054 MANUTENCAO ELETRICA`.
- Na lista da NBS, pesquise por palavra (ex.: "elétric") e leia as opções antes de escolher.

### 3.4 Preencher IBS/CBS? (decisão por regime e competência)
| Situação | Resposta em "Preencher as informações IBS/CBS?" |
|---|---|
| Competência **≥ 01/01/2027** (qualquer regime) | **Sim**, obrigatório |
| Competência em 2026, **Simples Nacional/MEI** | **Não**, recomendado. As alíquotas de teste não se aplicam ao SN em 2026 |
| Competência em 2026, **regime normal** | **Sim**, recomendado (CBS 0,9% + IBS 0,1% de teste) |
Se a pessoa disser que a empresa não precisa preencher, respeite e registre isso no resumo.

### 3.5 CST e cClassTrib (quando IBS/CBS = Sim)
- Serviço comum, tributado normalmente → **CST 000 / cClassTrib 000001** (tributação integral). Se o prestador for autônomo pessoa física → 000006.
- Redução de alíquota (saúde, educação, profissões regulamentadas etc.) → CST **200** com o cClassTrib `2000xx` do caso.
- Isenção → **400**. Imunidade/não incidência → **410**. Diferimento → **510/515**. Suspensão → **550**.
- A lista de cClassTrib é **filtrada pelo CST**, então escolha o CST primeiro.
- Em caso de dúvida entre o regime padrão e um regime diferenciado, use 000/000001 e avise a pessoa para confirmar com o contador.

### 3.6 Indicador da Operação (IndOp) — define onde o IBS/CBS é devido
| Tipo de serviço | IndOp |
|---|---|
| Serviço físico sobre **bem móvel** (manutenção, conserto, ar-condicionado, máquinas) feito **no estabelecimento do prestador** | `050101` |
| Idem, feito **no local do cliente** | `050102` (exige o endereço do local; sem ele dá erro) |
| Serviço sobre **bem imóvel** (obra, reforma, limpeza predial, jardinagem) | `020201` |
| Administração/intermediação de imóvel | `020301` |
| Serviço sobre a **pessoa** (saúde, estética, aula presencial) no estabelecimento do prestador / em outro local | `030101` / `030102` |
| Eventos e feiras | `040101` |
| Transporte de passageiros / de carga | `060101` / `070101` |
| **Demais serviços** onerosos (consultoria, software, marketing, contabilidade, serviços remotos) | `100301` (domicílio do adquirente) |
Regra prática: quando o serviço é feito no local do cliente e o cliente fica no mesmo município do prestador, `050101` costuma ser aceito e evita erro. Se o sistema disser "Não foi possível determinar o município de incidência do IBS/CBS", confira se o tomador foi informado e se o IndOp combina com os endereços.

### 3.7 Valores e retenções
- **Simples Nacional:** o ISSQN fica travado (é apurado no DAS). Informe só a retenção, se houver. Em "Valor aproximado dos tributos", escolha **"Informar alíquota do Simples Nacional"** e digite a alíquota efetiva.
- **Regime normal:** informe a alíquota de ISS do município, o CST de PIS/COFINS (normalmente `01`) e as retenções.
- **PIS/COFINS (regra da casa):** se a empresa emitente for **contribuinte** de PIS/COFINS (Lucro Presumido/Real), parametrize o CST e as retenções de PIS/COFINS/CSLL conforme a necessidade da nota. Se for **Simples Nacional**, deixe "00 - Nenhum" e "0 - PIS/COFINS/CSLL Não Retidos" (é o padrão que o portal grava).
- Retenções federais (IRRF 1,5%, PIS/COFINS/CSLL 4,65%, INSS 11%) só quando a lei exigir. Em caso de dúvida, pergunte.

## 4. Execução no navegador (passo a passo)

Comece em `https://www.nfse.gov.br/EmissorNacional/Dashboard` → **Nova NFS-e**. As etapas são **Pessoas → Serviço → Valores → Emitir**. Cada "Avançar" grava um rascunho.

**Como interagir com a página (importante):**
- Os selects usam um componente com busca. **Abra a lista, digite o código, clique na opção.** Nunca defina o valor por JavaScript: o portal não dispara os cálculos (município de incidência, listas dependentes) e a nota falha.
- Os radio buttons são estilizados. Clique no rótulo ou no círculo e confira por screenshot.
- Depois de cada etapa, leia o texto da página para achar mensagens de validação ("Campo obrigatório").
- Alterar **Pessoas** depois de avançar apaga Serviço e Valores (o sistema pede confirmação).

**Pessoas:** competência → Preencher IBS/CBS (3.4; **responda antes**, porque "Prestador/Fornecedor" fica desabilitado até isso) → "Prestador/Fornecedor" → regime de apuração do SN, se aparecer → Compra governamental (Não, salvo órgão público) → Tomador: Brasil + CNPJ/CPF (nome e endereço são preenchidos sozinhos; confira) → Destinatário é o próprio adquirente: Sim → Intermediário: não informado → Avançar.

**Serviço:** País/Município da prestação (confira a UF) → cTribNac → Código complementar municipal → Imunidade/exportação: Não → NBS → CST → cClassTrib → IndOp → confirme que apareceu **"Município de incidência do IBS/CBS"** → Descrição → Nº do pedido/OS, se houver → Avançar.

**Valores:** Valor → descontos → retenção ISS (Não/Sim) → Ajuste de BC: Não → Outros tributos/retenções, se houver → Valor aproximado dos tributos → Avançar.

**Emitir (conferência):** leia a tela inteira e monte o resumo da seção 5. **Pare e peça confirmação.**

Só depois do "sim": clique em **Emitir NFS-e**, aguarde, anote o número e a chave de acesso.

Com **IBS/CBS = Não**, os campos Compra governamental, Destinatário, CST, cClassTrib e IndOp ficam **desabilitados**. Isso é esperado, não erro: pule-os. A NBS continua obrigatória.

**Pós-emissão:** a própria tela de sucesso tem os botões **Baixar XML** e **Baixar DANFSe** (também em Notas → NFS-e Emitidas → menu ⋮). **Cada download abre um hCaptcha ("Validação de usuário")**: peça para a pessoa resolver, um por arquivo, e depois confira na pasta Downloads (nome = chave de acesso + `.xml`/`.pdf`). Informe onde o arquivo foi salvo.

## 5. Resumo para confirmação (modelo)

```
CONFERÊNCIA DA NFS-e — confirme antes de emitir
Competência: 15/12/2026        Emitente: <razão social> (<regime>)
Tomador: <CNPJ> – <razão social> – <município/UF>
Serviço: <cTribNac> + <complementar> – <descrição curta>
NBS: <código> – <texto>
IBS/CBS: <Sim/Não>  CST <xxx> / cClassTrib <xxxxxx>  IndOp <xxxxxx>
Município incidência ISS: <..>   IBS/CBS: <..>
Valor: R$ <..>   Retenções: <..>   Líquido: R$ <..>
Prévia IBS/CBS: CBS R$ <..> (<%>)  IBS R$ <..> (<%>)
Por que esses códigos: <1–3 linhas>
Pontos de atenção: <ex.: confirmar retenção com o cliente>
Posso emitir? (sim/não)
```

## 6. Erros conhecidos

| Mensagem/sintoma | Causa provável | Solução |
|---|---|---|
| 403 Access denied no login | Certificado no navegador interno | Usar o Claude in Chrome, ou gov.br/senha |
| "Não foi possível determinar o município de incidência do IBS/CBS" | Tomador não informado, IndOp incompatível, ou select preenchido por script | Informar o tomador, revisar o IndOp, selecionar pela interface |
| Campo obrigatório em Compra governamental/Destinatário | Radios não marcados | Marcar Não/Sim |
| "O valor do serviço deve ser maior ou igual ao somatório…" | Valor vazio ou descontos/retenções maiores que o valor | Corrigir os valores |
| Município errado (ex.: Campo Grande do Piauí) | Homônimos na busca | Digitar "Cidade/UF" e conferir |
| Clicou em Baixar XML/DANFSe e nada chegou em Downloads | Abriu a janela "Validação de usuário" (hCaptcha) | A pessoa resolve o captcha e clica em Confirmar; repetir para cada arquivo |
| "Prestador/Fornecedor" não marca | Campo desabilitado até responder "Preencher IBS/CBS?" | Responder IBS/CBS primeiro |
| Sessão expirada | 20 minutos sem atividade | A pessoa faz login de novo; o rascunho continua em "Rascunhos" |

---

## ANEXO A — Mapeamento completo das telas do Emissor Nacional

Mapeado em 15/12/2026 no Portal Contribuinte, versão 1.8.0.0, com uma empresa do Simples Nacional (ME/EPP) de Campo Grande/MS.
O fluxo foi percorrido até a tela de conferência, sem clicar em "Emitir NFS-e".

---

### 0. Acesso

| Forma de login | Funciona no navegador interno do Claude? | Funciona no Chrome (Claude in Chrome)? |
|---|---|---|
| CPF/CNPJ + senha | Sim | Sim |
| gov.br (prata/ouro) | Sim | Sim |
| Certificado digital (A1/A3) | **Não**: erro `403 – Access is denied` em `certificado.nfse.gov.br` | **Sim**, porque usa o certificado instalado no Windows |

- O login é sempre feito pela pessoa. O Claude não digita senha nem escolhe certificado.
- A sessão dura 20 minutos, e o contador é renovado a cada ação.
- Página inicial: `https://www.nfse.gov.br/EmissorNacional/Dashboard`. Ela mostra Rascunhos, as últimas NFS-e, os dados da empresa e o Acesso Rápido.

### 1. Iniciar uma nota

Clique em **Nova NFS-e** (ícone de documento com "+" verde), que abre `/EmissorNacional/DPS/Pessoas`.
O assistente tem 4 etapas: **Pessoas → Serviço → Valores → Emitir NFS-e**.
Cada "Avançar" grava um **rascunho**, que aparece no Dashboard.

> Se você voltar e alterar a etapa Pessoas, o sistema pergunta *"Os dados já informados para os passos subsequentes serão perdidos. Deseja continuar?"*. Ao confirmar, Serviço e Valores precisam ser preenchidos de novo.

---

### 2. Etapa PESSOAS

#### Informações gerais
| Campo | Observação |
|---|---|
| Data de Competência* | dd/mm/aaaa. Ao preencher, aparece o aviso: IBS/CBS **permitido** a partir de 01/01/2026 e **obrigatório** a partir de 01/01/2027 |
| **Preencher as informações IBS/CBS?*** (Sim/Não) | Novo campo da reforma. Só aparece se a competência for ≥ 01/01/2026 |
| Você irá emitir esta NFS-e como?* | Prestador/Fornecedor · Tomador/Adquirente · Intermediário |
| Informar série e número da DPS | Opcional (checkbox) |

#### Emitente
Município e CNPJ/Razão Social vêm preenchidos. A opção no Simples Nacional também vem preenchida (ex.: "Optante – ME/EPP").
- **Regime de Apuração dos Tributos no Simples Nacional*** (aparece só para optantes):
  1. Tributos federais e municipal pelo Simples Nacional (o caso mais comum)
  2. Federais pelo SN e ISSQN pela NFS-e (legislação municipal)
  3. Federais e municipal pela NFS-e

#### Compras governamentais (novo, reforma)
- A operação é compra governamental?* Sim/Não. Se "Sim", aparece o **Tipo de ente**: União, Estado, DF ou Município.

#### Tomador/Adquirente
- Localização*: **Brasil** · Exterior · **Tomador não informado**
- Brasil: CPF/CNPJ* (ao digitar o CNPJ, o sistema **busca a razão social e o endereço sozinho**), Indicador Municipal, Nome*, Telefone, E-mail, Endereço (CEP*, Bairro*, Logradouro*, Número*, Complemento)
- Exterior: NIF (ou motivo: Dispensado / Não exigência), país e endereço

#### Destinatário (novo, reforma)
- **"Para fins de apuração do IBS/CBS, o destinatário é o próprio adquirente?"*** Sim/Não. Se "Não", aparece um bloco igual ao do tomador para o destinatário.

#### Intermediário
- Brasil · Exterior · **Intermediário não informado**

---

### 3. Etapa SERVIÇO

Os campos dependem uns dos outros. Preencha **nesta ordem**:

| # | Campo | Como funciona |
|---|---|---|
| 1 | País* / Município* do local da prestação | Lista com busca. ⚠ "Campo Grande" aparece em PI, AL, MS e RN, então confira a UF |
| 2 | **Código de Tributação Nacional*** (item da LC 116) | Busca por código (ex.: `14.01.01`) |
| 3 | **Código Complementar Municipal*** | Lista **própria de cada município**, carregada a partir do item 2. Em Campo Grande/MS é obrigatória (ex.: `14.01.01.053 – Manutenção de sistemas centrais de ar condicionado…`) |
| 4 | Imunidade, exportação ou não incidência do ISSQN?* | Não/Sim. Com "Sim" aparece o motivo (2 Imunidade, 3 Exportação, 4 Não incidência) e o tipo de imunidade |
| — | Município de incidência do ISSQN | Calculado automaticamente |
| 5 | **Item da NBS*** (novo) | Nomenclatura Brasileira de Serviços, com 918 itens. Ex.: `120016000 – manutenção e reparação de maquinários e equipamentos de uso comercial` |
| 6 | **Código de Situação Tributária (CST IBS/CBS)*** (novo) | 000, 010, 011, 200, 220, 221, 222, 400, 410, 510, 515, 550, 800, 811, 820, 830 |
| 7 | **Código de Classificação Tributária (cClassTrib)*** (novo) | A lista é **filtrada pelo CST**. Com CST 000 sobram 000001 a 000006 |
| 8 | **Código indicador da operação (IndOp)*** (novo) | Só é liberado quando o cClassTrib exige o grupo IBS/CBS. Define o **local de incidência do IBS/CBS** |
| — | **Município de incidência do IBS/CBS** | Calculado automaticamente a partir do IndOp e das pessoas |
| 9 | Descrição do Serviço* | Até 2000 caracteres |
| 10 | Informações complementares | Doc. responsabilidade técnica, Documento de referência, Informações complementares, **Nº do pedido/OS (B2B)** |

Blocos que aparecem só em alguns casos: Obra (código CNO/CEI e endereço), Evento (datas e local), Imóvel, Comércio Exterior (modo de prestação, vínculo, moeda, mecanismos de fomento, movimentação temporária de bens).

#### Erros encontrados e como resolver
- **"Não foi possível determinar o município de incidência do IBS/CBS"** apareceu em duas situações:
  1. com **Tomador não informado**. A solução foi informar o tomador (CNPJ e endereço);
  2. quando os selects foram preenchidos por script. A página usa componentes "Chosen" com eventos próprios, então **cada lista tem que ser aberta, pesquisada e clicada**. Em automação, nunca defina o valor do select direto.
- Com o IndOp `050102` (local diverso do estabelecimento), o município também não foi encontrado sem um endereço de prestação. Com `050101` (estabelecimento do fornecedor) e tomador informado, o sistema calculou "Campo Grande/MS".

---

### 4. Etapa VALORES (Tributação)

| Bloco | Campos |
|---|---|
| Valores | Valor da operação/serviço* · Desconto incondicionado · Desconto condicionado |
| ISSQN | Tributação (Operação tributável, Imunidade, Exportação, Não incidência) · Regime especial · Exigibilidade suspensa? · **Retenção do ISSQN?** (Não / Tomador / Intermediário) · Benefício municipal? · Alíquota, BC e valor. **Para o Simples Nacional esses campos ficam travados**, exceto retenção |
| **IBS/CBS** | Mostra o CST e o cClassTrib escolhidos em Serviço. Em casos especiais aparecem CST/cClassTrib "Regular" e **Código de Crédito Presumido** (01–13) |
| **Ajuste da BC do ISSQN e/ou IBS/CBS** | Não/Sim, mais o valor de ajuste da BC IBS/CBS de comércio exterior |
| Outros tributos | CST PIS/COFINS (00 a 99) · Tipo de retenção PIS/COFINS/CSLL (0, 3–9) · IRRF · Contribuições sociais retidas · CP retida |
| Valor aproximado dos tributos* | 1) Valores em R$ (Federal/Estadual/Municipal) · 2) Percentuais configurados · 3) Não informar (nem sempre aparece) · **4) Alíquota do Simples Nacional (%)** |

---

### 5. Etapa EMITIR NFS-e (conferência)

Resumo de Pessoas, Serviço e Valores, cada um com um botão **Editar**, mais a **Prévia dos valores**:
- ISSQN calculado
- **IBS/CBS calculado**. Exemplo com R$ 100,00, CST 000 e cClassTrib 000001 em 12/2026: **CBS 0,90% = R$ 0,90 · IBS Estadual 0,10% = R$ 0,10 · IBS Municipal 0,00%**. São as alíquotas de teste de 2026
- PIS/COFINS, retenções e **valor líquido**

Botão final: **"Emitir NFS-e"** (`#btnProsseguir`). Essa ação **não se desfaz**: depois só é possível cancelar ou substituir a nota.
A página carrega o script do hCaptcha. Na tela de conferência ele não apareceu, mas se surgir um captcha, **quem resolve é a pessoa**.

### 6. Depois da emissão: baixar o XML

Abra **Notas → NFS-e Emitidas** (`/EmissorNacional/Notas/Emitidas`). Dá para filtrar por CPF/CNPJ e período de emissão.
Colunas: Emissão · Competência · Emitida para · Município emissor · Valor · Situação · menu (⋮).
Opções do menu de cada nota:
- Visualizar
- Substituir
- Cancelar NFS-e
- **Download XML** (`/Notas/Download/NFSe/{chave}`)
- **Download DANFS-e** (PDF) (`/Notas/Download/DANFSe/{chave}`)

---

### 7. Obrigatoriedade do IBS/CBS (o que o sistema diz e o que a legislação diz)

- **No sistema:** o preenchimento é opcional para competência entre 01/01/2026 e 31/12/2026 e **obrigatório para competência a partir de 01/01/2027**.
- **Simples Nacional (ME/EPP):** as alíquotas de teste de 2026 **não se aplicam**, e as regras de IBS/CBS do SN só valem a partir de **01/01/2027** (Res. CGSN 191/2026). Algumas fontes citam 01/03/2027 para parte das hipóteses, então vale confirmar no Ato Conjunto RFB/CGIBS nº 7/2026 ou na NT 009.
  → **Para competência 2026 de empresa do Simples, o caminho mais seguro é responder "Não" em "Preencher as informações IBS/CBS?".**
- **Regime normal (Lucro Presumido/Real):** em 2026 o destaque é recomendado (CBS 0,9% e IBS 0,1% de teste, compensáveis). A partir de 2027 é obrigatório para todos.
- MEI segue um fluxo próprio no Emissor Nacional, que não foi mapeado aqui.
