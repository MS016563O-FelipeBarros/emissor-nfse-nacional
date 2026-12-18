# Passo 3: Dia a dia

## Como dar o start

Com o Chrome aberto e o Emissor logado na aba do grupo do Claude, mande uma frase simples:

```text
Tem pedido de nota no WhatsApp?
```

Também funcionam: `analisa meu WhatsApp`, `emite minha nota`, `cancela a nota 123`. Para pedidos mais completos, use os [prompts prontos](../prompts/).

## O que acontece em cada pedido

1. **Busca.** O Claude lê as conversas do mapa desde a última vez e lista os pedidos: pendente, já atendido ou possível pedido.
2. **Anti-duplicidade.** Se o pedido já foi respondido ou já existe nota igual, ele não emite de novo.
3. **Validador de CNAE.** Confere se o serviço cabe nas atividades do CNPJ de quem emite e sugere o código, a NBS e a descrição.
4. **Ficha.** Mostra de onde veio cada dado, com o aviso fiscal. Se faltar algo, pergunta antes de abrir o Emissor.
5. **Preenchimento.** Preenche o Emissor Nacional e para na tela de conferência.
6. **Seu "sim".** Ele pergunta **"Posso emitir?"** e só emite depois da sua resposta.
7. **Download.** Deixa o PDF e o XML prontos para baixar. **Cada arquivo pede um captcha**, que você resolve.
8. **Devolução.** Se você quiser, envia o PDF na conversa de origem com "Bom dia! Segue a nota conforme solicitado." Ele mostra antes e só envia com o seu "sim".

## Resultados do validador

| Resultado | O que significa |
|---|---|
| ✅ Compatível | O serviço cabe no CNPJ. Segue |
| ⚠ Código trocado | O serviço é da área da empresa, mas o código pedido está errado. O Claude mostra o certo |
| ⛔ Fora das atividades | O serviço não está no CNPJ. O Claude para e pergunta como seguir |
| ⛔ Profissão regulamentada | Exige registro em conselho (OAB, CRM, CRC…) e a empresa não é do ramo |
| ⚠ MEI fora da lista | Risco de desenquadramento do MEI |

## Verificação automática (opcional)

Peça ao Claude para olhar o WhatsApp sozinho **3 a 5 vezes ao dia**. Nesse modo, ele prepara as notas até a conferência e **não emite**: deixa o aviso "N notas prontas para conferência", e você volta para dar o "sim". Cada verificação gasta uso do seu plano.

## Cancelar uma nota

```text
Cancela a nota número <n>.
```

O Claude mostra a nota exata (número, data, valor e chave), pergunta o motivo e só cancela com o seu "sim". Cancelamento não tem volta.

## Problemas comuns

| Aconteceu | Faça |
|---|---|
| A janela do WhatsApp ficou toda cinza | Espere uns segundos. Se continuar, feche o app pelo X e abra de novo |
| O Claude não acha as conversas do mapa | O app e o WhatsApp Web podem estar em contas diferentes. Diga qual usar |
| "Sincronizando mensagens mais antigas" | Abra o WhatsApp no celular e espere |
| O WhatsApp Web pediu QR code de novo | Havia duas abas abertas. Escaneie na aba do Claude e feche a outra |
| O Emissor caiu no login | Entre de novo **na aba do grupo do Claude**. O rascunho fica salvo |
| `403 Access denied` no Emissor | Use o Chrome com a extensão, não o navegador interno do app |
| Cliquei em baixar e nada chegou | O captcha está aberto esperando você |
| Cliquei em Emitir e a nota não aparece | Peça ao Claude para conferir em **NFS-e Emitidas** |
