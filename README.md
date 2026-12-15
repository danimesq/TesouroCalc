# TesouroCalc

Calculadora de rendimento para RDB, com comparação matemática com CDB a 100% do CDI. O projeto também mantém um catálogo local de referências de preços.

## Rendimento acumulado × atualização do Nubank

A calculadora apresenta duas referências diferentes:

- **Rendimento acumulado até a data escolhida:** considera os dias úteis bancários até a própria data de referência.
- **Rendimento estimado já refletido no app:** considera os dias úteis somente até o último dia útil anterior à data de referência.

Essa segunda métrica modela o atraso normal de exibição informado pelo Nubank: o aplicativo costuma refletir o rendimento do dia útil anterior. Assim, fins de semana e feriados podem deixar o valor exibido temporariamente sem alteração, mesmo quando a projeção acumulada já considera outro dia útil.

A estimativa de exibição é uma aproximação. O horário de processamento, feriados locais ou extraordinários e as regras específicas de cada aplicação podem causar diferenças. Para conferir os valores efetivos, consulte os detalhes dos depósitos e o extrato do investimento no Nubank.

## Limitações

- O calendário considera feriados bancários nacionais cadastrados no código, não todos os feriados estaduais, municipais ou extraordinários.
- A taxa diária observada é uma aproximação informada pela pessoa usuária, não uma cotação consultada diretamente no banco.
- As projeções são brutas e não descontam IR, IOF ou eventuais condições específicas do produto.
- O cálculo não consulta o saldo nem o extrato do Nubank.

## Calculadora de resgate líquido

A seção **Calculadora de resgate líquido** oferece duas operações:

1. Informar o valor bruto que deseja resgatar e estimar quanto será recebido após IOF e IR.
2. Informar o valor líquido desejado e calcular o valor bruto necessário para alcançá-lo.

A estimativa usa as tabelas regressivas de renda fixa:

- **IOF:** tabela regressiva nos primeiros 29 dias da aplicação; alíquota zero a partir do 30º dia.
- **IR:** 22,5% até 180 dias; 20% de 181 a 360 dias; 17,5% de 361 a 720 dias; 15% acima de 720 dias.

Os impostos são estimados somente sobre a parcela de rendimento do resgate. O IOF é descontado primeiro, e o IR é calculado sobre o rendimento restante após o IOF.

**Limitação importante:** o simulador considera um único prazo de aplicação e distribui principal e rendimento proporcionalmente no resgate parcial. Se o saldo real vier de vários depósitos/RDBs com datas diferentes, o Nubank pode aplicar a tributação por lote, e o resultado efetivo será diferente. Confira o valor líquido apresentado pelo próprio aplicativo antes de confirmar o resgate.
