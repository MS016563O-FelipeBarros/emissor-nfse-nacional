# Passo 2: Primeiro uso, o mapeamento (uma vez só)

No mapeamento, o Claude aprende **quem você é**, **de onde vêm os pedidos de nota** e **o que cada empresa pode emitir**. Ele grava tudo num arquivo seu e, daí em diante, sabe onde procurar e como interpretar cada pedido.

Leva de 10 a 20 minutos. Depois, só se refaz para cliente novo.

## Como começar

Logo depois de instalar, o Claude já começa sozinho. Se não começar, mande:

```text
Quero configurar a emissão de notas pelo WhatsApp.
```

## O que o Claude vai perguntar e fazer

### 1. Quem é você

> **A)** Sou contador ou escritório e emito nota **em nome dos meus clientes**.
> **B)** Sou profissional, prestador ou pequeno comércio e emito nota **em meu próprio nome**.
> **C)** As duas coisas.
> E qual é a sua empresa?

| | A: contador | B: emite para si |
|---|---|---|
| Quem emite | Cada cliente do escritório | A sua empresa |
| Quem pede | O cliente do escritório | A sua equipe, você ou o seu cliente |
| Login no Emissor | Troca a cada cliente | Sempre o mesmo |

### 2. De onde vêm os pedidos

Você escolhe um jeito:

- mande um **print da lista de conversas** do WhatsApp com os grupos e contatos que pedem nota;
- digite os **nomes** das conversas;
- ou diga **"descobre você"**: o Claude procura conversas com pedidos nos últimos 60 dias e só mapeia o que você confirmar.

Se tiver, mande também **prints de 2 ou 3 pedidos** de cada cliente. O Claude pergunta ainda se você usa o app ou o WhatsApp Web e quem da sua equipe participa das conversas (as mensagens da equipe não são pedidos).

### 3. Como cada cliente pede

O Claude abre cada conversa, busca palavras como "emitir", "nota", "NF", "CNPJ" e "R$" e lê os últimos pedidos. Ele anota:

- quem pede e as palavras que usa, **mesmo escritas errado** ("emitr", "nota fical");
- se o pedido vem em texto, foto, print, PDF ou áudio;
- onde estão os dados do cliente que recebe a nota;
- como o pedido é confirmado depois ("já emitimos", envio do PDF).

> **Áudio:** o Claude não ouve áudio. Ele usa a transcrição do WhatsApp, se houver; se não houver, combina com você.

### 4. O que cada empresa pode emitir (CNAE)

Para cada empresa que emite, o Claude descobre o CNPJ, o regime (MEI, Simples, Presumido ou Real), o município, a forma de login e as **atividades registradas no CNPJ (CNAE)**. Ele pode ler isso numa consulta pública de CNPJ, mas pergunta antes.

Com isso, o Claude monta a lista de **códigos de serviço permitidos** para cada empresa. Em todo pedido, ele confere se o serviço cabe no CNPJ. Se não couber, ele para e explica antes de emitir.

### 5. Suas preferências

- Rodar só quando você pedir ou 3 a 5 vezes ao dia (cada verificação gasta uso do seu plano).
- Quem clica em **Emitir**: o Claude, depois do seu "sim", ou você.
- Depois de emitir: só avisar ou devolver a nota no WhatsApp, com a sua aprovação.
- A pasta onde o Chrome salva os PDFs e XMLs.

### 6. Validar e testar

O Claude mostra o resumo do mapa para você corrigir. Depois faz um **teste só de leitura**: lista os pedidos que encontraria agora, marcando cada um como pendente ou já atendido. **Nada é emitido nesse teste.**

## Onde fica o mapa

No arquivo `mapa-clientes.md`, em `Documentos\emissao-nfse\`, no seu computador. Ele tem dados dos seus clientes: **guarde só para você e não publique**.

Para incluir um cliente novo, diga: `tem cliente novo, mapeia a conversa X`.

---

Siga para o **[Passo 3: Dia a dia](3-dia-a-dia.md)**.
