# esusnotifica

O pacote R **esusnotifica** inclui a função genérica **clean_esus** que executa uma série de instruções de curadoria dos dados do e-SUS Notifica. 

O público-alvo do pacote **esusnotifica** abarca gestores e técnicos das Secretarias Estaduais e Municipais de Saúde e do Ministério da Saúde.

## Como instalar?

Este pacote **em desenvolvimento** pode ser instalado no R executando os códigos abaixo:

```{r}
install.packages("devtools")
devtools::install_github("ronaldoalves-ms/esusnotifica")
```

## Como usar?

A função **clean_esus** é aplicada aos dados do e-SUS Notifica, conforme exemplo a seguir.

```r
library(esusnotifica)
dados_esus <- clean_esus(dados_esus)
```

Esta função possui um único argumento que indica o objeto data frame contendo os dados do e-SUS Notifica.

## Notas

+ Informações adicionais sobre o e-SUS Notifica estão disponíveis em https://datasus.saude.gov.br/notifica/.

+ A função **clean_esus** realiza diversas tarefas de limpeza e enriquecimento dos dados do e-SUS Notifica, usando os códigos R disponíveis neste [link](https://github.com/ronaldoalves-ms/esusnotifica/blob/master/R/clean_esus.R). Esta função tem o objetivo principal de preparar os dados do e-SUS Notifica para análises com fins de vigilância em saúde.

+ O Ministério da Saúde disponibiliza publicamente os dados anonimizados do e-SUS Notifica através do portal [openDataSUS](https://opendatasus.saude.gov.br/dataset/casos-nacionais).

