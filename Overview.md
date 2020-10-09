# esusnotifica

O pacote R **esusnotifica** inclui a função genérica **clean_esus** que executa uma série de instruções de curadoria dos dados do e-SUS Notifica. 

O público-alvo do pacote **esusnotifica** abarca gestores e técnicos das Secretarias Estaduais e Municipais de Saúde e do Ministério da Saúde.

Informações adicionais estão disponíveis em https://datasus.saude.gov.br/notifica/.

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

Esta função tem um único argumento que indica o data frame contendo os dados do e-SUS Notifica.

## Notas

A função **clean_esus** realiza a curadoria dos dados do e-SUS Notifica por meio dos códigos R disponíveis neste [link](https://github.com/ronaldoalves-ms/esusnotifica/blob/master/R/clean_esus.R). 

Esta função tem como objetivo principal preparar os dados do e-SUS Notifica para análises de vigilância em saúde.

O Ministério da Saúde disponibiliza publicamente os dados anonimizados do e-SUS Notifica através do [openDataSUS](https://opendatasus.saude.gov.br/dataset/casos-nacionais).

