# T3 — Análise de Dados do SIASUS para Apoio à Gestão Municipal de Saúde (Ijuí/RS)

## Visão geral

O projeto transforma os registros do **SIASUS/DATASUS** em indicadores para apoiar o planejamento da Secretaria Municipal de Saúde de Ijuí. O fluxo utilizado é:

**DATASUS → MySQL → Python/Pandas → gráficos → interpretação dos resultados.**

A análise está organizada nas seis questões do enunciado: volume e perfil dos procedimentos; produção por estabelecimento; perfil demográfico e epidemiológico; fluxos regionais; recursos financeiros; e áreas críticas.

> **Resumo para apresentação:** na competência analisada, junho de 2026, a base contém 60.282 registros na VIEW `dbsia2.pa_ijui`, 364.022 unidades aprovadas e R$ 5.436.537,16 em valores aprovados. Os gráficos mostram maior volume na Coordenadoria Regional de Saúde, maior participação feminina nas quantidades produzidas por faixa etária e grande quantidade de registros sem CID informado. Ijuí também recebe um volume expressivo de pacientes de outros municípios.

## 1. Fonte, período e recorte

- **Fonte:** SIASUS/DATASUS — arquivo de produção ambulatorial do Rio Grande do Sul (`PARS`) e tabelas auxiliares CADGERRS, CID-10, MUNICÍPIO, PROCEDIMENTO/SIGTAP, CBO, RL e MICRO.
- **Competência carregada:** **06/2026** (`pa_mvm = 202606`), arquivo `PARS2606`.
- **Períodos derivados:** bimestre `2026B3` e trimestre `2026T2`.
- **Recorte municipal:** `pa_ufmun = '431020'` (Ijuí/RS), pela VIEW `dbsia2.pa_ijui`.
- **Volume:** 60.282 linhas, 364.022 unidades aprovadas e R$ 5.436.537,16 aprovados.
- **Equipe:** Christian Radiske, Otávio Gnoatto e Gabriel Mariani.

**Limitação temporal:** somente junho de 2026 está carregado. Assim, os agrupamentos mensal, bimestral e trimestral podem ser calculados sobre os registros disponíveis, mas não representam séries completas de dois ou três meses. Não é possível afirmar tendência, crescimento, queda ou sazonalidade.

## 2. Estrutura do projeto e execução

| Arquivo | Finalidade |
|---|---|
| `analise_siasus_ijui.py` | Código principal: conexão com MySQL, preparação, seis análises e gráficos. |
| `T3_SIASUS_Analise_Guiada.ipynb` | Notebook para acompanhar a execução por etapas. |
| `05_analises_siasus_ijui.sql` | Consultas SQL das análises e VIEW auxiliar de áreas críticas. |
| `ROTEIRO_APRESENTACAO.md` | Explicação curta para apresentar o projeto ao professor. |
| `requirements.txt` | Bibliotecas necessárias para executar o Python. |

### Requisitos

- MySQL 8.x com o banco `dbsia2` carregado e a VIEW `dbsia2.pa_ijui` criada.
- Python 3.10 ou superior.
- Colunas utilizadas pelo código disponíveis na VIEW: `Ano`, `Mes`, `Estabelecimento`, `Procedimento`, `Ocupacao`, `pa_qtdpro`, `pa_qtdapr`, `pa_valpro`, `pa_valapr`, `pa_idade`, `pa_sexo`, `pa_cidpri`, `Diagnostico` e `MunicipioPaciente`.

### Como executar

1. Execute os scripts de criação, carga e preparação do banco de dados.
2. Abra `05_analises_siasus_ijui.sql` no MySQL Workbench e execute as consultas na ordem.
3. No terminal, dentro da pasta do projeto, instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

4. Execute o código principal:

   ```bash
   python analise_siasus_ijui.py
   ```

5. Informe usuário e senha do MySQL quando solicitado. O programa utiliza `localhost` e o banco `dbsia2`. Os gráficos são salvos na pasta `graficos`.

Para acompanhar pelo Jupyter, abra `T3_SIASUS_Analise_Guiada.ipynb` e execute as células na ordem. O arquivo `.py` deve permanecer na mesma pasta do notebook.

> O projeto de análise utiliza a VIEW `pa_ijui`; ele não substitui os scripts anteriores de criação, importação e carga dos dados do SIASUS.

## 3. Análises e comparação dos resultados

Os valores abaixo foram transcritos dos gráficos e dos resultados fornecidos para a competência 06/2026. **Quantidade produzida/aprovada representa unidades registradas no SIASUS, não necessariamente pessoas únicas.**

### Análise 1 — Volume e perfil dos procedimentos

**O que foi analisado:** quantidade de registros, períodos disponíveis, procedimentos e ocupações com maior produção aprovada.

- A VIEW contém **60.282 registros**. O total geral informado é de **364.022 unidades aprovadas**.
- A competência disponível é junho de 2026. O bimestre `2026B3` e o trimestre `2026T2` são identificadores de agrupamento, mas a base não contém outros meses para completar esses períodos ou comparar a evolução temporal.
- Entre os procedimentos do gráfico, destacam-se:

| Procedimento | Quantidade aprovada |
|---|---:|
| Consulta de profissionais de nível superior na atenção especializada (exceto médico) | 17.215 |
| Formoterol 12 mcg + budesonida 400 mcg | 15.000 |
| Gabapentina 300 mg | 15.000 |
| Consulta médica em atenção especializada | 14.653 |
| Azatioprina 50 mg | 9.490 |

- Por ocupação, o maior volume aparece em **Farmacêutico (190.202)**, seguido de farmacêutico analista clínico (34.903), enfermeiro (31.849) e biomédico (29.923). O volume elevado de farmacêuticos deve ser interpretado considerando registros de dispensação e atividades farmacêuticas; não significa 190.202 consultas médicas.

**Comparação e interpretação:** os procedimentos especializados e os registros relacionados a medicamentos aparecem entre os maiores volumes. Isso indica que a produção ambulatorial não é formada apenas por consultas: também inclui exames, procedimentos e dispensações. A leitura deve considerar o tipo de procedimento e a ocupação, sem interpretar cada unidade como uma pessoa atendida.

**Observação sobre o gráfico:** embora os títulos indiquem “10 procedimentos” e “10 ocupações”, as imagens exibem mais categorias. Recomenda-se ajustar os títulos para refletir a quantidade efetivamente mostrada (por exemplo, “30 principais...”) ou limitar os gráficos a dez barras.

### Análise 2 — Produção por estabelecimento de saúde

**O que foi analisado:** ranking dos 20 estabelecimentos com maior quantidade produzida, comparando produção apresentada e quantidade aprovada.

| Estabelecimento | Produzido | Aprovado |
|---|---:|---:|
| 17 Coordenadoria Regional de Saúde | 248.321 | 189.163 |
| Hospital de Clínicas Ijuí | 46.164 | 38.173 |
| CISA | 32.727 | 26.364 |
| Posto Central — Secretaria Municipal de Saúde de Ijuí | 30.187 | 26.077 |
| Laboratório de Análises Clínicas UNILAB | 27.552 | 27.552 |
| Unidade de Pronto Atendimento Dr. Martin Cesar Agnoletto | 22.958 | 19.917 |
| HEMOVITA | 8.082 | 8.082 |
| Hospital Bom Pastor Ijuí | 7.651 | 2.543 |
| CAPS do Bosque | 6.410 | 4.456 |
| CER III UNIR | 3.773 | 3.773 |
| CAPS Infantil Caramelo | 3.661 | 3.077 |
| CAPS Colmeia | 3.009 | 2.987 |
| APAE Ijuí | 2.695 | 2.546 |
| Centro Auditivo PROAUDI | 2.680 | 2.677 |
| SAE — Serviço de Atendimento Especializado | 1.774 | 1.687 |
| Laboratório Mallmann | 1.346 | 1.346 |
| Laboratório Osvaldo Cruz | 1.224 | 1.224 |
| Centro de Especialidades Odontológicas SMS Ijuí | 1.111 | 1.111 |
| Centro de Especialidades Odontológicas Regional CISA | 539 | 539 |
| SAMU 192 SB46 Ijuí | 358 | 358 |

**Comparação e interpretação:** a Coordenadoria Regional de Saúde lidera com 248.321 unidades produzidas e 189.163 aprovadas. Seu volume produzido é aproximadamente 5,4 vezes o do Hospital de Clínicas, segundo colocado. O HCI aparece em segundo lugar, seguido por CISA e Posto Central. UNILAB, HEMOVITA e CER III apresentam quantidades produzidas e aprovadas iguais no gráfico. Entre os exemplos com maior diferença em quantidade estão a Coordenadoria Regional (59.158), o Hospital de Clínicas (7.991), o CISA (6.363) e o Hospital Bom Pastor (5.108).

A diferença entre produzido e aprovado deve ser investigada por estabelecimento. O ranking representa unidades de produção, e não valores financeiros nem número de pacientes únicos.

### Análise 3 — Perfil demográfico e epidemiológico

**O que foi analisado:** distribuição das quantidades produzidas por sexo e faixa etária, além dos principais diagnósticos CID registrados.

**Distribuição por sexo e idade — quantidades exibidas no gráfico:**

| Faixa etária | Masculino | Feminino | Total |
|---|---:|---:|---:|
| 0–14 anos | 7.503 | 4.908 | 12.411 |
| 15–29 anos | 9.362 | 11.973 | 21.335 |
| 30–44 anos | 21.209 | 20.508 | 41.717 |
| 45–59 anos | 31.079 | 45.273 | 76.352 |
| 60–74 anos | 45.879 | 56.558 | 102.437 |
| 75 anos ou mais | 22.334 | 28.448 | 50.782 |
| **Total das barras** | **137.366** | **167.668** | **305.034** |

- No gráfico, as quantidades femininas representam aproximadamente **55,0%** e as masculinas **45,0%** do total exibido.
- A faixa de **60 a 74 anos** apresenta o maior volume: 102.437 unidades (33,6% das barras). Em seguida aparecem 45–59 anos, com 76.352 (25,0%), e 75 anos ou mais, com 50.782 (16,6%).
- A partir da faixa de 45–59 anos, o volume feminino é superior ao masculino. Na faixa de 30–44 anos, os valores são próximos, com pequena predominância masculina.

**Principais diagnósticos CID — quantidade produzida no gráfico:**

| Diagnóstico | Quantidade |
|---|---:|
| CID não informado (0000) | 186.311 |
| J45.0 — Asma predominante alérgica | 40.009 |
| R52.2 — Outra dor crônica | 22.118 |
| G20 — Doença de Parkinson | 14.556 |
| J44.0 — Doença pulmonar obstrutiva crônica com infecção respiratória aguda | 11.391 |
| J44.8 — Outras formas especificadas de DPOC | 10.396 |
| Z94.0 — Rim transplantado | 9.345 |
| F20.0 — Esquizofrenia paranoide | 9.225 |

**Comparação e interpretação:** a maior concentração por faixa etária está entre 60 e 74 anos, o que indica maior volume de produção direcionado à população idosa. As quantidades femininas superam as masculinas no total do gráfico. Entre os diagnósticos informados, aparecem asma, dor crônica, Parkinson e doenças pulmonares. Entretanto, **CID não informado (186.311)** lidera amplamente o ranking e não é uma doença: é ausência de informação diagnóstica. Por isso, a distribuição das doenças deve ser interpretada com cautela e acompanhada de uma ação para melhorar o preenchimento do CID.

> Os gráficos de sexo/faixa etária e CID usam a quantidade produzida (`pa_qtdpro`). O total de 305.034 corresponde à soma das barras demográficas exibidas e não deve ser confundido com as 364.022 unidades aprovadas informadas para a VIEW.

### Análise 4 — Fluxos regionais e acesso

**O que foi analisado:** município de residência dos pacientes atendidos em Ijuí, participação de moradores de outros municípios e estabelecimentos que recebem pacientes de fora.

- Considerando somente os municípios válidos, **58,8%** das unidades aprovadas são de moradores de outros municípios: 135.738 de 230.659.
- **36,6%** das unidades aprovadas estão associadas a município não informado ou inválido. Esses registros foram separados e não foram classificados como pacientes de fora.
- Entre os municípios de origem, destacam-se Panambi (33.634 unidades), Crissiumal (13.193), Catuípe (8.373), Santo Augusto (8.220) e Condor (8.118).
- Os serviços com maior participação de pacientes de fora incluem Centro Auditivo PROAUDI (81%), Hospital de Clínicas (69%), Coordenadoria Regional (61%), Hospital Bom Pastor (53%) e CER III (45%). Posto Central (0,4%) e CAPS do Bosque (1,5%) atendem majoritariamente moradores de Ijuí.

**Comparação e interpretação:** os resultados reforçam o papel de Ijuí como polo regional, principalmente nos serviços especializados e de referência. Como 36,6% das unidades aprovadas estão ligadas a município inválido ou não informado, a proporção de pacientes de fora é uma estimativa calculada apenas sobre os registros válidos.

### Análise 5 — Recursos financeiros

**Definições:** produzido = valor apresentado (`pa_valpro`); aprovado = valor aprovado pelo SUS (`pa_valapr`). Gasto médio = valor aprovado dividido pela quantidade aprovada.

| Indicador | Resultado |
|---|---:|
| Valor produzido | R$ 5.557.640,99 |
| Valor aprovado | R$ 5.436.537,16 |
| Diferença líquida | R$ 121.103,83 (2,18% do produzido) |
| Gasto médio por unidade aprovada | R$ 14,93 |

- O Hospital de Clínicas concentra 58,6% do valor aprovado (aproximadamente R$ 3,19 milhões) e apresenta a maior diferença absoluta, de cerca de R$ 94,9 mil.
- CISA (24,6% do valor produzido; diferença de aproximadamente R$ 59,1 mil) e Posto Central (12,7%; aproximadamente R$ 33,7 mil) apresentam percentuais relevantes de valores não aprovados.
- No Hospital Bom Pastor, o valor aprovado (R$ 250,5 mil) supera o produzido (R$ 178,5 mil) em cerca de R$ 72 mil. Por isso, a diferença líquida municipal esconde diferenças maiores entre estabelecimentos.
- Os dez procedimentos de maior valor aprovado somam aproximadamente R$ 2,03 milhões (37,3% do total). A hemodiálise representa cerca de R$ 399,7 mil; três medicamentos de alto custo — omalizumabe, mepolizumabe e eltrombopague — somam aproximadamente R$ 653,7 mil.

**Comparação e interpretação:** 97,8% do valor produzido foi aprovado. A diferença municipal é relativamente pequena em termos líquidos, mas varia entre estabelecimentos. A análise deve observar tanto a diferença em reais quanto o percentual de não aprovação, pois um valor aprovado maior em um estabelecimento pode compensar diferenças negativas de outros.

### Análise 6 — Áreas críticas

**Oncologia**

- Foram identificadas **782 unidades**: 595 de quimioterapia e 187 de radioterapia.
- A oncologia representa cerca de **0,2% das unidades**, mas concentra **26,9% do valor aprovado** (R$ 1.464.705,77).
- Nos resultados fornecidos, todo o valor apresentado para esses procedimentos foi aprovado. Entre os maiores valores aparecem quimioterapia de mieloma múltiplo, radioterapia de mama e radioterapia de próstata.

**Saúde mental**

- Foram registradas **13.232 unidades produzidas** e **11.231 aprovadas** em atendimentos classificados como saúde mental: 15,1% das unidades produzidas não foram aprovadas.
- Psicólogo clínico aparece com 3.855 unidades (aproximadamente 34% dos atendimentos); psiquiatra, com 1.457; assistente social, com 1.220; e terapeuta ocupacional, com 1.201.
- A dispensação de medicamentos é analisada separadamente: 25.572 unidades, para não confundir entrega de medicamentos com atendimentos clínicos.

**Atenção básica e doenças crônicas**

- Foram identificados procedimentos como consultas na atenção primária, aferição de pressão, glicemia capilar e curativos.
- O Posto Central produziu 26.077 unidades no total, mas boa parte está associada à atenção especializada; por isso, o estabelecimento não foi classificado automaticamente como atenção básica.
- Os registros de hipertensão e diabetes (CID I10–I15 e E10–E14) somaram **2.626 unidades aprovadas**; aproximadamente 98% aparecem na Coordenadoria Regional, principalmente associados à dispensação.

**Comparação e interpretação:** a oncologia concentra grande parte dos recursos financeiros mesmo com pequena participação no volume de unidades. Na saúde mental, existe diferença entre quantidade produzida e aprovada. Já a atenção básica aparece de forma limitada no SIASUS; os dados não representam toda a produção das UBS e ESF.

## 4. Tratamento e qualidade dos dados

| Situação | Decisão adotada |
|---|---|
| Município vazio, nulo ou `Invalido` | Classificado como “Não informado/inválido” e separado dos moradores de outros municípios. |
| Variação de grafia de Ijuí (`Ijui`, `IJUÍ`) | Comparação normalizada, sem diferenciar acentos e maiúsculas/minúsculas. |
| Linhas idênticas | Mantidas, sem exclusão automática, pois a VIEW não contém todas as colunas da tabela original para identificar lançamentos diferentes. |
| Sexo e idade | Valores ausentes ou fora dos padrões são sinalizados; não são tratados como categorias válidas. |
| CID ausente | Contabilizado como não informado. Para afirmar que um código é inexistente, é preciso validá-lo contra a tabela oficial CID-10. |
| Saúde mental | CID F, ocupação de psiquiatra/psicólogo ou procedimento de saúde mental; dispensação farmacêutica fica separada. |
| Atenção básica | Identificada por procedimentos característicos, evitando classificar todo o Posto Central como atenção básica. |
| Áreas críticas | Triagem por texto, ocupação e CID. Um registro pode aparecer em mais de uma área; os totais não devem ser somados entre áreas. |

### Por que os possíveis duplicados foram mantidos?

A VIEW apresenta 20.773 linhas idênticas (34,5% das 60.282). A decisão foi mantê-las porque a VIEW mostra apenas 17 das 62 colunas da tabela `pars`. Campos como documento de origem, número de autorização e CNS podem distinguir lançamentos que parecem iguais na VIEW. A remoção das linhas reduziria os totais em 19.946 unidades aprovadas (5,5%) e R$ 326.164,40 (6,0%). Sem uma chave que identifique o lançamento, não é possível afirmar que essas linhas sejam erros de carga.

## 5. Limitações que devem ser mencionadas

1. A base contém apenas junho de 2026; não permite concluir tendências temporais ou sazonalidade.
2. O município do paciente está inválido ou não informado em 36,6% das unidades aprovadas. A análise de origem considera apenas municípios válidos.
3. O SIASUS registra apenas parte da atenção básica. UBS e ESF têm produção registrada principalmente no e-SUS APS/SISAB; portanto, essa análise é parcial.
4. A classificação das áreas críticas usa palavras-chave e deve ser validada com a SIGTAP e com a gestão municipal.
5. O ranking de diagnósticos é afetado pelo elevado volume de CID não informado.
6. Quantidades registradas não equivalem necessariamente a pessoas únicas atendidas.
7. O valor médio depende dos tipos de procedimentos realizados; procedimentos de alto custo podem elevar a média.

## 6. Conclusões e recomendações para a gestão

Os resultados mostram que Ijuí exerce função de polo regional, que a Coordenadoria Regional concentra o maior volume de produção e que os atendimentos se concentram nas faixas etárias mais avançadas. Também há concentração de recursos na oncologia e diferenças entre valores e quantidades apresentados e aprovados. Ao mesmo tempo, o volume de CID e municípios não informados limita a precisão de parte das análises.

Recomenda-se:

1. Melhorar o preenchimento do município de residência e revisar a tabela de municípios utilizada na carga.
2. Utilizar os dados de origem dos pacientes para discutir pactuação regional e financiamento dos serviços de referência.
3. Investigar diferenças entre produção e aprovação, priorizando Hospital de Clínicas, CISA, Posto Central e Hospital Bom Pastor.
4. Acompanhar produção, custos e demanda de oncologia, que concentra parcela expressiva dos recursos aprovados.
5. Verificar as causas da não aprovação de 15,1% das unidades classificadas como atendimentos de saúde mental.
6. Complementar a análise de atenção básica e doenças crônicas com dados do SISAB/e-SUS APS.
7. Carregar outras competências para permitir análise de evolução mensal, bimestral e trimestral.

## 7. Roteiro rápido para explicar ao professor

1. **Banco:** os dados do SIASUS foram organizados no MySQL e disponibilizados na VIEW `pa_ijui`.
2. **Python:** o Pandas acessa essa VIEW, organiza os dados, verifica ausências e prepara os indicadores.
3. **Análises:** foram respondidas as seis questões do enunciado, desde o volume de procedimentos até as áreas críticas.
4. **Gráficos:** os gráficos facilitam a comparação entre períodos, estabelecimentos, sexo, faixa etária, diagnósticos e valores.
5. **Resultado:** a análise transforma registros administrativos em informações que podem apoiar o planejamento da Secretaria Municipal de Saúde.

**Mensagem final:** os dados mostram onde está concentrada a produção, quem utiliza os serviços e quais áreas merecem atenção. As conclusões devem respeitar as limitações da competência analisada e da qualidade dos registros.
