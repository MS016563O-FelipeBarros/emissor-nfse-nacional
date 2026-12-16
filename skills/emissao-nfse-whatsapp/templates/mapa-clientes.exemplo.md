# Mapa de clientes e pedidos de nota

> Copie este arquivo para `mapa-clientes.md` (na pasta raiz da skill). O Claude preenche o mapa na **Fase 1** e o lê em toda execução.
> O `mapa-clientes.md` tem dados dos seus clientes e **fica fora do Git**, bloqueado pelo `.gitignore`.

## Equipe do escritório
- Participantes dos grupos (mensagens deles não são pedidos): <Nome 1>, <Nome 2>

## Clientes

| Cliente (emitente) | CNPJ emitente | Regime / alíquota SN | Município | Canal | Termo de busca | Nome exato da conversa | Como pede | Gatilho | Tomador vem em | Confirmação do escritório | Códigos usuais | Observações |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Empresa Exemplo | 00.000.000/0001-00 | Simples ME/EPP, 6% | Campo Grande/MS | Grupo | `Exemplo` | Contabilidade Empresa Exemplo | texto + foto | "Emitir NF" | foto citada | "já emitimos" | 14.01.01 + .054; NBS 101061100 | histórico parcial |
| Profissional Exemplo | 000.000.000-00 | — | — | Mensagem direta | `Profissional` | Profissional Exemplo | áudio | — | texto | envia PDF | — | pedir transcrição |

## Preferências
- Modo: sob demanda | agendado a cada __ min, das __h às __h, dias __
- Depois de emitir: só avisar | rascunhar resposta no grupo para aprovação
- Última execução: <dd/mm/aaaa hh:mm>

## Regras da casa
- PIS/COFINS: contribuinte (Presumido/Real) → parametrizar conforme a nota; Simples → "00 - Nenhum" / "0 - Não retidos".
- Retenção de ISS: padrão Não quando prestador e tomador estão no mesmo município; perguntar se o tomador for órgão público ou grande empresa.
