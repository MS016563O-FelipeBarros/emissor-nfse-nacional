# Exemplo 01: Manutenção elétrica (Simples Nacional, Campo Grande/MS)

> Caso real emitido em 15/12/2026, com nomes e CNPJs anonimizados.

## Pedido recebido (WhatsApp)

```
[print com os dados do tomador: CNPJ, razão social, endereço]
Emitir Nfe
COD SERVIÇO: 14.01
DESCRIÇÃO: Substituição circuito elétrico
Troca de disjuntor
VALOR: R$450,00
```

## Emitente
- Empresa de manutenção, **Simples Nacional (ME/EPP)**, Campo Grande/MS
- Regime de apuração: tributos federais e municipal pelo Simples Nacional
- Alíquota efetiva do SN: **6%**

## Parametrização escolhida

| Campo | Valor | Por quê |
|---|---|---|
| Competência | 15/12/2026 | Data do pedido |
| Preencher IBS/CBS? | **Não** | Simples Nacional em 2026 |
| Tomador | 00.000.000/0001-00 (drogaria, Campo Grande/MS) | O portal preencheu o endereço a partir do CNPJ |
| Local da prestação | Campo Grande/MS | Mesmo município (cuidado com os homônimos em PI/AL/RN) |
| Código de Tributação Nacional | **14.01.01** | Indicado pelo cliente (conserto e manutenção de equipamentos) |
| Complementar municipal | **14.01.01.054: Manutenção elétrica** | A opção mais específica da lista de Campo Grande |
| NBS | **101061100**: instalação de fiação elétrica e componentes | Disjuntor e circuito são componentes da instalação elétrica |
| CST / cClassTrib / IndOp | (desabilitados) | IBS/CBS = Não |
| Valor | R$ 450,00 | |
| Retenção de ISS | Não | Prestador e tomador no mesmo município |
| PIS/COFINS | 00 - Nenhum / 0 - Não retidos | Simples Nacional |
| Valor aproximado dos tributos | Alíquota do Simples: 6,00% | |

## Resultado
- Município de incidência do ISS: Campo Grande/MS
- Valor líquido: R$ 450,00
- Download do XML e do PDF: **um captcha por arquivo**

## Ponto de atenção registrado
Para serviço na instalação elétrica de um imóvel, alguns contadores usam o item **7.05** (reparação e conservação de edificações) em vez do 14.01. O código indicado pelo cliente foi mantido, e a alternativa foi avisada no resumo.
