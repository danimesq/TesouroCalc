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

## PWA e uso offline

O projeto também pode ser instalado como aplicativo (PWA) quando publicado em HTTPS, por exemplo pelo GitHub Pages. Abra o site uma primeira vez com internet para o service worker armazenar o app shell. Depois disso, a calculadora e o catálogo local ficam disponíveis sem conexão.

- `manifest.webmanifest`: nome, cores, modo standalone e ícone do aplicativo.
- `sw.js`: cache versionado dos arquivos locais; não intercepta links nem páginas externas.
- `icons/icon.svg`: ícone vetorial do aplicativo.

No Android/Chrome, use o botão **Instalar aplicativo** quando aparecer ou o menu do navegador > **Instalar app / Adicionar à tela inicial**. O primeiro acesso precisa de conexão. As configurações continuam no `localStorage` do navegador e os arquivos JSON continuam sendo exportados/importados manualmente. O cache offline não sincroniza dados entre dispositivos.

Ao publicar alterações futuras, incremente o sufixo de `CACHE_NAME` em `sw.js` para invalidar o cache antigo.

## Diagnóstico e instalação no Android

A página inclui um diagnóstico opcional: abra o endereço do app com `?pwa-debug=1` para verificar HTTPS, carregamento do manifesto, resposta e decodificação dos ícones PNG, escopo e Service Worker. O evento de instalação depende também das decisões e critérios do navegador; a ausência do evento não deve ser interpretada isoladamente como prova de erro.

## Domínio e instalação

O manifesto usa caminhos relativos (`./`) para que `id`, `start_url`, `scope` e ícones acompanhem a origem em que este aplicativo for publicado, inclusive em subpastas de domínios personalizados. Para instalação PWA, abra a página por HTTPS; HTTP comum não é um contexto seguro e não permite Service Workers.
