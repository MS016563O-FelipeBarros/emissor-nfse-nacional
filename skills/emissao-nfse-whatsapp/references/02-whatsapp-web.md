# Referência 02: Monitoramento no WhatsApp Web

**Objetivo:** a cada execução, achar os **pedidos novos** nas conversas do `mapa-clientes.md`, descartar os já atendidos e montar a **fila de emissão**.

---

## Passo 1: Prepare o navegador

1. `tabs_context_mcp` no Claude in Chrome.
2. Se já existir uma aba do WhatsApp Web no grupo de abas do Claude, **reutilize essa aba**. Se não existir, abra **uma** aba em `https://web.whatsapp.com`.
   - ⚠ **Nunca** abra uma segunda aba do WhatsApp Web. Isso derruba a sessão ("Desconectando" → "erro no banco de dados do navegador" → QR code).
3. Espere carregar (5 a 10 s). Se aparecer o **QR code**, pare e peça para a pessoa escanear **nessa aba** (celular → Aparelhos conectados → Conectar aparelho, com "Continuar conectado" marcado). No modo agendado, só avise e encerre.

## Passo 2: Percorra as conversas do mapa

Para cada cliente em `mapa-clientes.md`:
1. Clique na busca de conversas (topo da coluna da esquerda) → selecione o texto anterior → digite o **termo de busca** do mapa.
2. Clique no resultado cujo nome bate com o **nome exato** do mapa.
3. Leia as mensagens **desde a última execução** (ou de hoje e ontem, se não houver registro). Use screenshot para ver e `find`/`get_page_text` para ler o texto.
4. Identifique os pedidos usando o **gatilho** e o **formato** anotados para esse cliente no mapa.

## Passo 3: Extraia os dados do pedido

| Dado | Onde procurar |
|---|---|
| Tomador (CPF/CNPJ, nome, endereço) | texto · **foto/print citado** (clique para abrir) · PDF anexo · "mesmo da última", procurando o pedido anterior |
| Descrição | texto do pedido |
| Valor | texto ou anexo |
| Código sugerido pelo cliente | ex.: "COD SERVIÇO 14.01". Use como ponto de partida e confira |
| Extras | retenção, nº do pedido/OS, competência, local da prestação |

- **Foto que não abre** ("Não foi possível…", "Sincronizando mensagens mais antigas"): espere 5 a 10 s e tente de novo. Se continuar sem abrir, deixe o pedido na fila com "falta CNPJ do tomador" e pergunte à pessoa.
- **Áudio:** use a transcrição se o WhatsApp mostrar. Se não houver, pergunte à pessoa. Nunca adivinhe o conteúdo.
- **Só leia.** Não clique em "Limpar conversa", "Exportar", reações, nem na caixa de mensagem.

## Passo 4: Anti-duplicidade

O pedido está **ATENDIDO** se qualquer uma das condições abaixo for verdadeira:
1. Depois dele há a **confirmação do escritório** registrada no mapa ("já emitimos", envio do PDF/XML); **ou**
2. No Emissor Nacional (Notas → NFS-e Emitidas), existe nota para o **mesmo tomador**, com o **mesmo valor**, emitida **a partir da data do pedido**.

Pedido atendido entra no resumo como "já atendido" e **não é emitido**. Em caso de dúvida (ex.: mesmo valor, tomador diferente), pergunte.

## Passo 5: Resumo da varredura

Mostre o resumo (modelo na referência 04, §3) com **todos** os clientes, inclusive os que não têm pedido novo.
- **0 pendentes:** encerre.
- **Pendentes:** confirme o **CNPJ logado** no Emissor ("LOGADO COMO" no topo) contra o CNPJ emitente do cliente. Se for diferente, peça para a pessoa trocar o login. Em seguida, siga para a **referência 03**, um pedido por vez.

## Modo agendado

- Faça os passos 1 a 5 e, para cada pendente, siga a referência 03 **até a tela de conferência**. **Não clique em Emitir.**
- Termine com o aviso da referência 04, §6.
- Se a sessão do Emissor expirar (20 min) ou o WhatsApp pedir QR, avise e encerre. O rascunho fica em "Rascunhos".

## Erros conhecidos

| Sintoma | Causa | O que fazer |
|---|---|---|
| "Desconectando" e depois o QR code / "erro no banco de dados do navegador" | Duas abas do WhatsApp Web | A pessoa escaneia o QR na aba do Claude; daí em diante, uma aba só |
| QR code na aba do Claude, mas a pessoa diz que já conectou | Ela conectou em outra janela, perfil ou no app desktop | Pedir para escanear **na aba do grupo "Claude"** do Chrome |
| "Não foi possível…" ao clicar na mensagem citada | Histórico ainda sincronizando | Esperar e tentar de novo; se persistir, pedir o dado |
| Conversa não aparece na busca | Nome mudou ou termo errado | Tentar trechos menores; perguntar e atualizar o mapa |
| Busca mostra "Mensagens" em vez de "Conversas" | O termo apareceu dentro de mensagens | Clicar no resultado da seção **Conversas** |
