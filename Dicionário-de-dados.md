Dicionário de dados do e-SUS Notifica (API)								
Status	Posição	Associação	Tamanho	Variável			Categorias	
				Natureza	Código	Descrição	Nível	Descrição
PARTE 1 - Identificação e Controle								
Público	1	0	12	Texto	numeroNotificacao	Identificador único em formato AAUF00NNNNNN	-	-
Open	2	0	2	Categórica	estadoNotificacao	Estado de notificação	11	Rondônia
							12	Acre
							13	Amazonas
							14	Roraima
							15	Pará
							16	Amapá
							17	Tocantins
							21	Maranhão
							22	Piauí
							23	Ceará
							24	Rio Grande do Norte
							25	Paraíba
							26	Pernambuco
							27	Alagoas
							28	Sergipe
							29	Bahia
							31	Minas Gerais
							32	Espírito Santo
							33	Rio de Janeiro
							35	São Paulo
							41	Paraná
							42	Santa Catarina
							43	Rio Grande do Sul
							50	Mato Grosso do Sul
							51	Mato Grosso
							52	Goiás
							53	Distrito Federal
Público	3	0	6	Categórica	municipioNotificacao	Município de notificação	-	TABELA - MUNICÍPIOS
Incluir	4	0	1	Categórica	TEM CPF?	SUMIU! - é importante?	1	Sim
							0	Não
Público	5	estrangeiro	1	Categórica	estrangeiro	É estrangeiro?	1	Sim
							0	Não
Open	6	0	1	Categórica	profissionalSaude	É profissional de saúde?	1	Sim
							0	Não
Open	7	0	1	Categórica	profissionalSeguranca	É profissional de segurança?	1	Sim
							0	Não
Open	8	0	???	Categórica	cbo	Classificação Brasileira de Ocupações (código/nome)	-	TABELAS - CBO
Interno	9	0	11	Numérica	cpf	Número do cadastro de pessoa física	-	-
Interno	10	0	14	Numérica	cns	Número do cartão nacional de saúde	-	-
Interno	11	0	-	Texto	nomeCompleto	Nome completo	-	-
Interno	12	0	-	Texto	nomeMae	Nome da mãe	-	-
Open	13	0	8	Data	dataNascimento	Data de nascimento em formato ISO 8601 (AAAAMMDD)	-	-
Open	14	estrangeiro	???	Categórica	paisOrigem	Se estrangeiro, qual o país de origem?	-	CRIAR TABELA - PAÍSES
Open	15	0	1	Categórica	sexo	Sexo	1	Masculino
							2	Feminino
Open	16	raca	1	Categórica	racaCor	Raça ou cor da pele	1	Branca
							2	Parda
							3	Preta
							4	Amarela
							5	Indígena
							9	Ignorado
Público	16	raca	-	Categórica	etnia	Se indígena, qual é a etnia?	-	TABELA - ETNIA
Interno	17	0	???	Texto	passaporte	Passaporte	-	-
Interno	18	0	8	Numérica	cep	Código de endereçamento postal	-	-
Open	19	0	2	Categórica	estado	Estado de residência	11	Rondônia
							12	Acre
							13	Amazonas
							14	Roraima
							15	Pará
							16	Amapá
							17	Tocantins
							21	Maranhão
							22	Piauí
							23	Ceará
							24	Rio Grande do Norte
							25	Paraíba
							26	Pernambuco
							27	Alagoas
							28	Sergipe
							29	Bahia
							31	Minas Gerais
							32	Espírito Santo
							33	Rio de Janeiro
							35	São Paulo
							41	Paraná
							42	Santa Catarina
							43	Rio Grande do Sul
							50	Mato Grosso do Sul
							51	Mato Grosso
							52	Goiás
							53	Distrito Federal
Open	20	0	6	Categórica	municipio	Municipio de residência	-	TABELA - MUNICÍPIOS
Interno	21	0	-	Texto	logradouro	Logradouro do endereço	-	-
Interno	22	0	-	Numérica	numero	Número do endereço	-	-
Interno	23	0	-	Texto	bairro	Bairro do endereço	-	-
Interno	24	0	-	Texto	complemento	Complemento do endereço	-	-
Interno	25	0	11	Numérica	telefoneContato	Telefone de contato	-	-
Interno	26	0	11	Numérica	telefone	Telefone celular	-	-
PARTE 2 - Dados Clínicos e Epidemiológicos								
Open	27	0	8	Data	dataNotificacao	Data de notificação em formato ISO 8601 (AAAAMMDD)	-	-
Open	28	0	8	Data	dataInicioSintomas	Data do início dos sintomas em formato ISO 8601 (AAAAMMDD)	-	-
Open	29	sintomas	1	Lista	sintomas	Lista de sintomas autodeclaradas	-	Assintomático
							-	Febre
							-	Dor de garganta
							-	Dispnéia
							-	Tosse
							-	Coriza
							-	Dor de cabeça
							-	Distúrbios gustatórios
							-	Distúrbios olfativos
							-	Outros
Público	29	sintomas	-	Texto	outrosSintomas	Outros sintomas que não os pré-estabelecidos	-	-
Open	30	0	1	Lista	condicoes	Lista de condições autodeclaradas	-	Doenças respiratórias crônicas descompensadas
							-	Doenças renais crônicas em estágio avançado (graus 3, 4 e 5)
							-	Portador de doenças cromossômicas ou estado de fragilidade imunológica
							-	Doenças cardíacas crônicas
							-	Diabetes
							-	Imunossupressão
							-	Gestante
							-	Puérpera (até 45 dias do parto)
							-	Obesidade
Open	31	PCR/Rápido	1	Categórica	estadoTeste	Estado do teste	1	Solicitado
							2	Coletado
							3	Concluído
							4	Exame não solicitado
Open	32	0	1	Categórica	tipoTeste	Tipo de teste	1	RT-PCR
							2	Teste rápido - anticorpo
							3	Teste rápido - antígeno
							4	Teste sorológico
							4	Enzimaimunoensaio - ELISA
							4	Eletroquimioluminescência - ECLIA
							4	Quimioluminescência - CLIA
Open	33	PCR/Rápido	8	Data	dataTeste	Data do teste (PCR/Rápido) em formato ISO 8601 (AAAAMMDD)	-	-
Open	34	Sorológico	8	Data	dataTesteSorologico	Data do teste (Sorológico) em formato ISO 8601 (AAAAMMDD)	-	-
Open	35	PCR/Rápido	1	Categórica	resultadoTeste	Resultado do teste	1	Positivo
							2	Negativo
							9	Inconclusivo ou indeterminado
Open	36	Sorológico	1	Lista	tipoTesteSorologico	Tipo de teste sorológico	-	IgA
							-	IgG
							-	IgM
							-	Anticorpos totais
Open	37	Sorológico	1	Categórica	resultadoTesteSorologicoIgA	Resultado do teste sorológico IgA	1	Positivo
							2	Negativo
							9	Inconclusivo ou indeterminado
Open	38	Sorológico	1	Categórica	resultadoTesteSorologicoIgG	Resultado do teste sorológico IgG	1	Positivo
							2	Negativo
							9	Inconclusivo ou indeterminado
Open	39	Sorológico	1	Categórica	resultadoTesteSorologicoIgM	Resultado do teste sorológico IgM	1	Positivo
							2	Negativo
							9	Inconclusivo ou indeterminado
Open	40	Sorológico	1	Categórica	resultadoTesteSorologicoTotais	Resultado do teste sorológico Totais	1	Positivo
							2	Negativo
							9	Inconclusivo ou indeterminado
PARTE 3 - Encerramento								
Open	41	Evolução	1	Categórica	evolucaoCaso	Evolução do caso	1	Cura
							2	Óbito
							3	Em Tratamento Domiciliar
							4	Internado
							5	Internado em UTI
							6	Ignorado
							9	Cancelado
Open	42	0	1	Categórica	classificacaoFinal	Classificação final do caso	1	Confirmado Laboratorial
							2	Confirmado clínico-epidemiológico
							3	Confirmado clínico-imagem
							4	Confirmado por critério clínico
							5	Síndrome gripal não especificada
							6	Descartado
Open	43	Evolução	8	Data	dataEncerramento	Data de encerramento do caso em formato ISO 8601 (AAAAMMDD)	-	-
PARTE 4 - Variáveis Derivadas								
Público	44	0	2	Numérica	semEpiSintomas	Semana epidemiológica da data do início dos sintomas	-	-
Público	45	0	1	Categórica	regiao	Região de residência	1	Norte
							2	Nordeste
							3	Sudeste
							4	Sul
							5	Centro-Oeste
Open	46	0	3	Numérica	idade	Idade (em anos) relativa a data do início dos sintomas	-	-
Público	47	0	2	Categórica	faixaEtaria	Faixa-etária com intervalo de 5 anos	1	00-04
							2	05-09
							3	10-14
							4	15-19
							5	20-24
							6	25-29
							7	30-34
							8	35-39
							9	40-44
							10	45-49
							11	50-54
							12	55-59
							13	60-64
							14	65-69
							15	70-74
							16	75-79
							17	80-84
							18	85-89
							19	90-94
							20	95-99
							21	100+
Público	48	0	1	Categórica	sintoma00	Assintomático	1	Sim
							0	Não
Público	48	0	1	Categórica	sintoma01	Febre	1	Sim
							0	Não
Público	48	0	1	Categórica	sintoma02	Dor de garganta	1	Sim
							0	Não
Público	48	0	1	Categórica	sintoma03	Dispnéia	1	Sim
							0	Não
Público	48	0	1	Categórica	sintoma04	Tosse	1	Sim
							0	Não
Público	48	0	1	Categórica	sintoma05	Coriza	1	Sim
							0	Não
Público	48	0	1	Categórica	sintoma06	Dor de cabeça	1	Sim
							0	Não
Público	48	0	1	Categórica	sintoma07	Distúrbios gustatórios	1	Sim
							0	Não
Público	48	0	1	Categórica	sintoma08	Distúrbios olfativos	1	Sim
							0	Não
Público	48	0	1	Categórica	sintoma09	Outros sintomas que não os pré-estabelecidos	1	Sim
							0	Não
Público	49	0	1	Categórica	condicao01	Doenças respiratórias crônicas descompensadas	1	Sim
							0	Não
Público	49	0	1	Categórica	condicao02	Doenças renais crônicas em estágio avançado (graus 3, 4 e 5)	1	Sim
							0	Não
Público	49	0	1	Categórica	condicao03	Portador de doenças cromossômicas ou estado de fragilidade imunológica	1	Sim
							0	Não
Público	49	0	1	Categórica	condicao04	Doenças cardíacas crônicas	1	Sim
							0	Não
Público	49	0	1	Categórica	condicao05	Diabetes	1	Sim
							0	Não
Público	49	0	1	Categórica	condicao06	Imunossupressão	1	Sim
							0	Não
Público	49	0	1	Categórica	condicao07	Gestante	1	Sim
							0	Não
Público	49	0	1	Categórica	condicao08	Puérpera (até 45 dias do parto)	1	Sim
							0	Não
Público	49	0	1	Categórica	condicao09	Obesidade	1	Sim
							0	Não
Público	50	0	1	Categórica	tipoTesteSorologico01	IgA	1	Sim
							0	Não
Público	50	0	1	Categórica	tipoTesteSorologico02	IgG	1	Sim
							0	Não
Público	50	0	1	Categórica	tipoTesteSorologico03	IgM	1	Sim
							0	Não
Público	50	0	1	Categórica	tipoTesteSorologico04	Anticorpos totais	1	Sim
							0	Não
