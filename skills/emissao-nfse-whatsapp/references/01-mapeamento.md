# Referência 01: Mapeamento (configuração inicial)

**Objetivo:** descobrir **de onde** vêm os pedidos de nota e **como** cada cliente costuma pedir, para que nas próximas execuções o Claude saiba onde procurar e como interpretar cada pedido. O resultado é o arquivo `mapa-clientes.md`.

Essa configuração leva de 5 a 15 minutos e acontece uma vez. Depois, só é refeita para clientes novos.

---

## Passo 1: Pergunte de onde vêm os pedidos

Use a pergunta da referência 04 (§1). Aceite qualquer formato:
- **Print da lista de conversas** do WhatsApp com os grupos/contatos marcados
- **Fotos** ou **nomes digitados** ("Grupo Empresa A, Grupo Loja B, a Fulana no privado")
- "**Não sei, descobre você**": nesse caso, vá para o Passo 2b

Pergunte também, na mesma mensagem:
- Quem do escritório participa dos grupos (para separar mensagens **do cliente** das mensagens **da equipe**)
- Se algum cliente pede de **outro canal** (e-mail, ligação). Esses ficam fora do escopo, mas são anotados

## Passo 2: Localize cada conversa no WhatsApp Web

**2a. A pessoa informou os nomes ou mandou o print:**
1. Leia o print ou a foto e extraia os nomes exatos dos grupos/contatos.
2. No WhatsApp Web, para cada nome: clique na busca de conversas → digite um trecho → confira o resultado.
3. Se o nome não aparecer, tente trechos menores, sem acento, ou a primeira palavra. Se ainda assim não aparecer, pergunte à pessoa e siga com os demais.

**2b. A pessoa pediu para você descobrir:**
1. Use o filtro **Grupos** e a busca com termos como `nota`, `NF`, `NFS`, `emitir`, `nota fiscal`.
2. Liste os grupos e contatos que aparecem com pedidos de nota **nos últimos 60 dias**.
3. **Mostre a lista para a pessoa confirmar** antes de mapear. Não inclua nada que ela não confirmar.

## Passo 3: Varra cada conversa (análise do histórico)

Para cada conversa confirmada:
1. Abra a conversa e role para cima até cobrir **pelo menos os últimos 3 pedidos de nota** ou **60 dias**, o que vier primeiro.
   - Se aparecer "Sincronizando mensagens mais antigas" ou "Use o app para acessar o histórico completo", o WhatsApp Web ainda não tem o histórico antigo. Use o que estiver disponível e anote "histórico parcial".
2. Para cada pedido encontrado, anote:

| O que observar | Exemplos |
|---|---|
| **Quem pede** | o dono, uma secretária, o financeiro |
| **Gatilho** (como começa) | "Emitir NF", "Emitir Nfe", "preciso de uma nota", "faz a nota" |
| **Formato** | texto · print/foto com dados do tomador · PDF de orçamento/OS · **áudio** · mensagem encaminhada |
| **Onde estão os dados do tomador** | no texto · numa foto citada · numa nota anterior ("mesmo cliente da última") |
| **Descrição do serviço** | livre · com código ("COD SERVIÇO 14.01") · padrão repetido |
| **Valor** | "R$450,00" · "450" · num PDF |
| **Extras recorrentes** | retenção, nº de pedido/OS, data de competência diferente |
| **Como o escritório confirma** | "Boa tarde, já emitimos" · envia o PDF · envia o XML |
| **Tomadores frequentes** | os mesmos CNPJs aparecem sempre? |

3. **Áudios:** o Claude in Chrome **não ouve** áudio. Se o WhatsApp Web mostrar a transcrição do áudio, use-a. Se não mostrar, marque o cliente como "pede por áudio" e combine com a pessoa como tratar: ela transcreve, pede ao cliente por texto ou ativa a transcrição de áudios no WhatsApp do celular.
4. **Fotos:** clique para abrir em tamanho cheio e leia o CNPJ/CPF, a razão social e o endereço. Se não abrir ("Não foi possível…"), anote e peça o dado quando for emitir.

## Passo 4: Descubra os dados de cada empresa emitente

Para cada cliente (empresa que **emite** a nota):
- **CNPJ emitente** e **regime** (Simples Nacional + alíquota efetiva, Presumido, Real, MEI)
- **Município**
- **Serviços típicos** e os códigos já usados: se houver nota anterior no Emissor (Notas → NFS-e Emitidas → Visualizar), copie cTribNac, complementar e NBS como **ponto de partida**

Se a pessoa não souber, leia no Emissor depois do login ("Meus dados" / "Exibir detalhes do emitente").

## Passo 5: Escreva o `mapa-clientes.md` e mostre para a pessoa

1. Copie [`../templates/mapa-clientes.exemplo.md`](../templates/mapa-clientes.exemplo.md) para `mapa-clientes.md` (na pasta raiz da skill) e preencha.
2. Mostre um **resumo do mapa** (modelo na referência 04, §2) e pergunte se está certo.
3. Pergunte as **preferências** (modo sob demanda ou agendado; o que fazer depois de emitir) e anote.
4. Ajuste o que a pessoa corrigir e salve.

## Passo 6: Teste de leitura (sem emitir)

Com o mapa pronto, rode a **Fase 2** uma vez em modo "só leitura": liste os pedidos que você encontraria agora e o status de cada um (pendente ou já atendido). Isso valida o mapa. **Não emita nada nesse teste**, a menos que a pessoa peça.

---

## Exemplo de mapeamento (anonimizado)

```
Cliente A Manutenção (grupo "Contabilidade Cliente A")
  Quem pede: o dono
  Formato: texto + foto citada com os dados do tomador
  Gatilho: "Emitir Nfe"
  Exemplo: "Emitir Nfe / Substituição circuito elétrico / Troca de disjuntor / R$450,00"
  Confirmação do escritório: "Boa tarde, já emitimos"
  Emitente: Simples Nacional ME/EPP, Campo Grande/MS, alíquota 6%
  Códigos usuais: 14.01.01 + .054 (elétrica) ou .053 (ar-condicionado)
  Histórico: parcial (WhatsApp Web sincronizando)
```
