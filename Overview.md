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

## Como funciona?

A função **clean_esus** realiza tarefas sequenciais de limpeza e enriquecimento dos dados do e-SUS Notifica.

1. Tratamento padrão: 

  * Campos do tipo texto:
     + Remover acentuações.
     + Remover caracteres não alfabéticos.
     + Remover espaços excessivos no início, meio ou final do texto.
     + Transformar texto para maiúsculas.

  * Campos do tipo categórico:
     + Transformar categorias (n < 10) em valores numéricos.
     + Transformar nomes das UF de residência/notificação para siglas.

  * Campos do tipo data:
     + Transformar datas/tempos em formato AAAA-MM-DD (ISO 8601).
     + Transformar valores implausíveis em dados faltantes.
        - Data de nascimento < "1901-01-01".
        - Outras datas < "2020-01-01".

  * Campos do tipo numérico:


## Exemplo de aplicação

---- R Cloud

## Notas

+ A função **clean_esus** visa preparar os dados do e-SUS Notifica para análises de interesse da vigilância em saúde.

+ Maiores informações sobre o e-SUS Notifica estão disponíveis em https://datasus.saude.gov.br/notifica/.

+ O Ministério da Saúde disponibiliza os dados _anonimizados_ do e-SUS Notifica através do portal [openDataSUS](https://opendatasus.saude.gov.br/dataset/casos-nacionais).

