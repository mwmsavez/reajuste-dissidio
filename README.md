# Reajuste de Dissídio

Aplicativo Windows que calcula o reajuste anual de salário (dissídio) de cada funcionário pelas regras da convenção coletiva do sindicato, mostra o resultado para conferência e gera uma planilha Excel por empresa.

> Este repositório apresenta o projeto e não contém o código. O aplicativo é de uso interno de um escritório de contabilidade. Os exemplos usam dados fictícios.

## O problema

Cada sindicato define percentual, tabela para quem entrou durante o ano, piso, teto, arredondamento e quais aumentos já dados podem ser descontados. Aplicar isso à mão, empresa por empresa, é repetitivo e difícil de conferir.

## Como funciona

1. O analista seleciona a planilha de funcionários (`.xls` ou `.xlsx`) e o PDF de alterações salariais, exportados do sistema de folha.
2. Em **Ler e conferir**, o aplicativo calcula tudo sem gravar nada. Cada empresa aparece como pronta, pronta com aviso ou bloqueada, com os motivos e o resultado de cada pessoa.
3. Em **Gerar reajustes**, sai um Excel por empresa, com a planilha final, a memória de cálculo, os parâmetros e a auditoria dos aumentos descontados.

Casos como motivo de aumento não previsto e falta da data de admissão viram aviso. A decisão fica com o analista.

```mermaid
flowchart LR
    A[Planilha de funcionários] --> D[Leitura e cálculo]
    B[PDF de alterações salariais] --> D
    C[Regras da convenção em JSON] --> D
    D --> E[Conferência do analista]
    E --> F[Um Excel por empresa]
    F --> G[Cálculo do retroativo, em outro programa]
```

## Recursos

- Regras de 11 convenções em arquivos JSON: mudar uma regra não exige gerar o programa de novo
- Proporcionalidade, piso, teto, horistas (220 h), arredondamento e reajuste em duas etapas
- Desconto de aumentos lidos do PDF pela posição das palavras na página, porque o texto corrido sai embaralhado
- Unidade decidida por funcionário, porque o mesmo relatório mistura salário por hora e por mês
- Aviso, nas convenções que pedem, quando alguém passa a ganhar mais que um colega mais antigo na mesma função
- Aviso de jornada reduzida, quando a planilha traz os minutos por dia
- Histórico compartilhado, com trava de arquivo e cópia de recuperação
- Monitor de pasta opcional, que gera os relatórios sem a etapa de conferência
- Processamento local, sem internet e sem IA em execução

## Cálculo

`novo = base + máximo(0, % × mínimo(base, teto) − aumentos descontáveis)`

Depois vêm o piso e o arredondamento, quando a convenção pede. Exemplo com uma convenção fictícia de 5%, teto de R$ 8.000 e piso de R$ 1.900:

| Salário atual | Situação | Novo salário |
|---|---|---|
| R$ 3.000,00 | período completo | R$ 3.150,00 |
| R$ 3.000,00 | já teve R$ 50,00 de aumento | R$ 3.100,00 |
| R$ 10.000,00 | acima do teto | R$ 10.400,00 |
| R$ 1.800,00 | abaixo do piso | R$ 1.900,00 |

## Testes

São 62 testes automatizados, com dados fictícios: 39 conferem regras de cálculo das convenções e 23 cobrem PDF, planilha, relatório, histórico e monitor. O executável só é gerado se todos passarem.

## Uso

Em uso desde julho de 2026, primeiro só com o monitor de pasta e, desde outubro, com a janela de conferência. Até 30/11/2026, foram cerca de 1.280 funcionários de 63 empresas.

## Limitações

- O piso não é proporcional à jornada. Quando a planilha traz os minutos por dia, o aplicativo avisa, mas não ajusta.
- Em 4 das 11 convenções, o piso é todo conferido pela equipe. Em outras 2, parte dele.
- A leitura do PDF depende do layout de um relatório específico.
- Não lança valores na folha e não envia arquivos. Só funciona no Windows.

## Tecnologias

Python 3.14, tkinter, openpyxl, xlrd, pdfplumber, Pillow e PyInstaller.

## Como foi feito

O código e os testes foram escritos com IA (Claude Code), sob a minha direção. As regras vêm das convenções coletivas. As decisões sobre como aplicá-las foram minhas e do Departamento Pessoal que usa a ferramenta, parte delas por sugestão da IA. Também conferi as regras e os resultados.
