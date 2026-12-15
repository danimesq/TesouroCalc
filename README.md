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
