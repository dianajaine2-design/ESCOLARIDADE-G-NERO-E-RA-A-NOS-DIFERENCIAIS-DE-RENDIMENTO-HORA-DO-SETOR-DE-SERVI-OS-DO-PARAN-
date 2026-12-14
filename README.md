# Escolaridade, gênero e raça nos diferenciais de rendimento-hora do setor de serviços do Paraná (2019–2025): uma análise pela decomposição de Oaxaca-Blinder

Material de replicação da monografia de Diana Jaíne Dias de Moraes (Ciências Econômicas, UNIOESTE, campus de Francisco Beltrão). O repositório reúne o documento R Markdown que reproduz as tabelas, os gráficos e os quadros de resultados da monografia: estatísticas descritivas, regressões M1 a M6 (com o modelo M5 de interação tripla entre escolaridade, sexo e raça/cor) e a decomposição de Oaxaca-Blinder, nos Modelos Base e Ampliado, com intervalos por pesos replicados do IBGE.

## O que há aqui

| Arquivo | Conteúdo |
|---|---|
| `TCC_modelo_replicacao.Rmd` | Documento R Markdown completo (leitura dos microdados, base analítica, análises e exportação dos resultados). |
| `README.md` | Estas instruções. |

Os microdados do IBGE e a planilha de deflatores **não** estão no repositório (tamanho e licença de redistribuição); devem ser baixados do site do IBGE, conforme abaixo.

## Dados necessários (IBGE)

Coloque todos os arquivos em uma mesma pasta de dados:

1. **Microdados da PNAD Contínua, 4º trimestre de 2019 a 2025**: sete arquivos de texto de largura fixa, `PNADC_042019.txt`, …, `PNADC_042025.txt` (descompactados).
2. **Dicionário/leiaute**: `input_PNADC_trimestral.txt`.
3. **Planilha trimestral de deflatores da PNAD Contínua**, coluna *Habitual* (preços médios de abril–junho de 2026). Nome esperado: `deflator_PNADC_2026_trimestral_040506.xls`; outro nome ou local pode ser informado em `TCC_ARQUIVO_DEFLATOR`.

Se o arquivo `pnad_uf_2019_2025.rds` já existir na pasta de dados, ele é lido diretamente. Se não existir, o próprio documento o constrói a partir dos microdados (seção 2.1.1): filtra o Paraná (UF 41), mantém as variáveis usadas e os 200 pesos replicados (`V1028001` a `V1028200`) e empilha os sete anos.

## Como executar

1. Instale o R, o RStudio e os pacotes: `tidyverse`, `haven`, `scales`, `readxl`, `knitr`, `survey`, `digest` e `MASS`.
2. Defina a pasta de dados antes de executar (ou deixe os arquivos na pasta atual ou em uma subpasta `dados_pnad`):

   ```r
   Sys.setenv(TCC_PASTA_DADOS = "C:/caminho/da/pasta")
   ```

3. Abra `TCC_modelo_replicacao.Rmd` e use *Knit* (HTML), ou execute os blocos em ordem. Para rodar bloco a bloco, comece sempre do início do documento.

Variáveis de ambiente opcionais:

| Variável | Função |
|---|---|
| `TCC_PASTA_DADOS` | Pasta com o RDS e/ou com os microdados e a planilha de deflatores. |
| `TCC_PASTA_MICRODADOS` | Pasta com os `PNADC_04AAAA.txt` e o `input_PNADC_trimestral.txt`, se diferente da pasta de dados. |
| `TCC_REFAZER_RDS` | `1` para refazer o RDS mesmo que ele já exista. |
| `TCC_ARQUIVO_DEFLATOR` | Caminho completo da planilha de deflatores. |

## Saídas

Todos os arquivos são gravados na subpasta `resultados_R12`, criada dentro da pasta de dados. O arquivo `correspondencia_Rmd_monografia.csv`, exportado pelo próprio relatório, relaciona cada saída à tabela, ao gráfico ou ao quadro correspondente da monografia (Quadro B1 do Apêndice B). Exemplos: `tabela4_oaxaca_geral.csv` (Tabela 14), `tabela_oaxaca_periodos_pandemia.csv` (Tabela 15), `tabela5_oaxaca_por_ano.csv` (Apêndice C) e `quadro4_verificacao_hipoteses.csv` (Quadro 6). Também são gerados `manifesto_entradas_sha256.csv` (somas de verificação dos arquivos de entrada) e `sessionInfo_R12.txt` (versões do R e dos pacotes).

## Observações

- Os resultados dependem da versão dos microdados e da planilha de deflatores. Reponderações ou revisões do IBGE alteram os números.
- A numeração interna das tabelas do relatório é anterior à da monografia; use o arquivo de correspondência.
- As análises são descritivas e condicionais; o componente não explicado não é medida direta de discriminação.

## Como citar

MORAES, Diana Jaíne Dias de. *Escolaridade, gênero e raça nos diferenciais de rendimento-hora do setor de serviços do Paraná (2019–2025): uma análise pela decomposição de Oaxaca-Blinder*. 2026. Monografia (Graduação em Ciências Econômicas) – Universidade Estadual do Oeste do Paraná, Francisco Beltrão, 2026.

Fonte dos dados: IBGE. *Pesquisa Nacional por Amostra de Domicílios Contínua (PNAD Contínua)*, microdados trimestrais.
