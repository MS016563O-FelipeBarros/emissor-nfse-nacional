# Changelog

## [2026-12-17.3] - 2026-12-18
Skill nova, num arquivo só, e repositório reorganizado por passos.

### Alterado
- A skill virou um arquivo único (`SKILL.md`): emissão, validador de CNAE, os dois canais do WhatsApp (app de computador e WhatsApp Web) e os prompts.
- Instalação mais simples: anexar o `SKILL.md` no chat do Claude, que grava a skill sozinho.
- Repositório organizado em `baixar/`, `passo-a-passo/`, `prompts/` e `skill/`, com a página inicial em 5 passos.

### Adicionado
- Perfis de uso: contador (emite pelos clientes) e profissional (emite as próprias notas).
- Validador de CNAE: confere se o serviço cabe no CNPJ antes de emitir.
- Leitura do WhatsApp instalado no computador, além do WhatsApp Web.
- Devolução do PDF no WhatsApp e cancelamento de nota, sempre com o "sim" da pessoa.

### Removido
- As pastas `docs/`, `exemplos/`, `skills/` e os prompts da versão 3.x. Continuam no histórico do Git.

## [3.1.0] - 2026-12-15
Publicação no GitHub.

### Adicionado
- `baixar/emissao-nfse-whatsapp.zip`: a skill pronta para enviar ao Claude.
- `docs/instalacao.md`: instalação do zero, com os links oficiais do app, da extensão Claude in Chrome e das skills.
- Seção "Veio do vídeo? Comece aqui" no README.

## [3.0.0] - 2026-12-15
Skill única e genérica, que serve para qualquer escritório.

### Alterado
- As duas skills viraram uma só, **`emissao-nfse-whatsapp`**, com três fases (Mapeamento → Monitoramento → Emissão) e as referências em `references/`.
- A lista fixa de clientes foi substituída pelo **mapeamento guiado**: o Claude pergunta de onde vêm os pedidos (print, nomes ou "descobre você"), varre o histórico e registra como cada cliente pede (texto, foto, PDF, áudio) no `mapa-clientes.md`.
- Prompts genéricos e renumerados: 01 configurar · 02 buscar e emitir · 03 agendado · 04 nota avulsa.

### Adicionado
- `references/04-modelos-de-mensagem.md`: perguntas, resumos, conferência e avisos prontos.
- `templates/mapa-clientes.exemplo.md`, com preferências e regras da casa.
- Tratamento de áudio (usa a transcrição do WhatsApp ou pergunta) e teste só de leitura ao fim do mapeamento.

## [2.0.0] - 2026-12-15
Pedidos de nota pelo WhatsApp.

### Adicionado
- Skill **`nfse-solicitacoes-whatsapp`**: lê os grupos dos clientes no WhatsApp Web (Claude in Chrome), reconhece pedidos, verifica duplicidade e delega a emissão para `emissor-nfse-nacional`.
- `clientes.exemplo.md` (modelo da lista de clientes); a lista real `clientes.md` fica fora do Git.
- Prompts `02-buscar-pedidos-whatsapp.md` (sob demanda) e `03-verificacao-agendada.md` (de X em X minutos; prepara a nota até a conferência e não emite sozinho).
- Erros conhecidos do WhatsApp Web: sessão derrubada por duas abas, QR code na aba errada, histórico ainda sincronizando.

### Alterado
- Estrutura: `skill/` passou a se chamar `skills/` (duas skills); prompts numerados (`01-`, `02-`, `03-`).
- README e manual atualizados para o fluxo do WhatsApp.

## [1.1.0] - 2026-12-15
Ajustes depois da primeira emissão real (manutenção elétrica, Simples Nacional, Campo Grande/MS).

### Adicionado
- Regra de PIS/COFINS: contribuinte parametriza conforme a nota; Simples fica com "00 - Nenhum" e "não retidos".
- NBS `101061100` e complementar `14.01.01.054` (Campo Grande/MS) para manutenção elétrica.
- Aviso de que cada download (XML/DANFS-e) abre um hCaptcha.
- Erros conhecidos: download que não chega e "Prestador/Fornecedor" desabilitado.

### Alterado
- Etapa Pessoas: responder "Preencher IBS/CBS?" antes de marcar Prestador.
- Com IBS/CBS = Não, os campos Compra governamental, Destinatário, CST, cClassTrib e IndOp ficam desabilitados (é o esperado).
- Pós-emissão: os botões de download já aparecem na tela de sucesso.

## [1.0.0] - 2026-12-15
- Primeira versão: mapeamento completo do Emissor Nacional (Portal Contribuinte 1.8.0.0), motor de decisão dos códigos e prompt de execução.
