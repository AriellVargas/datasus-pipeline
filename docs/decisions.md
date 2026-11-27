# Decisões do projeto

## Porta do Postgres: 5433
- Motivo: a 5432 já estava em uso na minha máquina.

## Pasta de rascunhos: exploration/
- Motivo: manter ingestion/ só para o que roda de verdade.
- Nomes de arquivos, pastas, tabelas e código em inglês; textos de documentação em português.

## Fonte dos dados do PySUS (a decidir)
- Padrão: espelho em S3 (source='catalog'), arquivos em Parquet.
- Alternativa: source='origin' (servidor do DATASUS).

### Quais colunas do SIH-RD usar primeiro

**Data:** 13/11/2026

Atualizado em 16/11/2026: MORTE cortada (confirmado)

**Contexto:** A tabela traz 113 colunas, a maioria trazendo informações não essenciais para a história da internação.

**Opções consideradas:** Em uma primeira filtragem foram consideradas com informações mais relevantes para a história da internação as colunas: `N_AIH`, `dt_inter`,
`dt_saida`, `DIAS_PERM`, `def_idade_anos`, `def_sexo`, `def_raca_cor`, `res_MUNNOME`, `res_SIGLA_UF`, `DIAG_PRINC`, `def_diag_princ_cat`, `def_car_int`, 
`def_procedimento_realizado`, 
`def_complex`, `CNES`, `int_MUNNOME`, `def_nat_jur`, `UTI_MES_TO`, `def_cobranca`, `MORTE`, `VAL_TOT`

**Decisão:** Entretanto decidi responder as perguntas "quando, quem, onde, de quê, quanto tempo, quanto custou, como terminou?" e foram escolhidas as colunas:
`dt_inter`, `dt_saida`, `def_idade_anos`, `int_MUNNOME`, `def_diag_princ_cat`, `DIAS_PERM`, `VAL_TOT`, `def_cobranca`, `N_AIH`. Tomei a decisão de manter `DT_SAIDA`
(em vez de cortar) e calcular a duração a partir das datas, porque `DIAS_PERM` não é confiável para todas as linhas, o que foi constatado após investigação registrada
 em `docs/exploration.md`.
- `N_AIH` continua na lista como identificador de rastreabilidade, mas não serve como chave primária sozinha: apresentou 143 repetições em jan/2025. Chave
candidata: `N_AIH` + `DT_SAIDA` (+ `ANO_CMPT` e `MES_CMPT`), a validar com mais meses (Dia 10).

**Origem das colunas:** o arquivo `RDRS2501.parquet` contém só as 113 colunas originais do SIH. As colunas `dt_*`, `def_*`, `int_*` e `res_*` do dicionário da
plataforma são derivadas e não vêm no arquivo. A raw guarda os nomes originais; as derivadas escolhidas são reconstruídas na staging e nas tabelas de referência
(Dia 15): `dt_inter` e `dt_saida` a partir de `DT_INTER` e `DT_SAIDA`; `def_idade_anos` a partir de `IDADE` e `COD_IDADE`; `int_MUNNOME` a partir de `MUNIC_MOV` e 
uma tabela de municípios; `def_diag_princ_cat` a partir de `DIAG_PRINC` e a CID-10; `def_cobranca` a partir de `COBRANCA` e uma tabela de códigos. Esses mapeamentos 
são prováveis, não confirmados.

**Por quê:** Assim, `dt_inter` ajuda a responder a data de entrada, `def_idade_anos` a idade em anos, `int_MUNNOME`, qual o município do hospital, `def_diag_princ_cat`,
qual o diagnóstico principal (CID-10 por categoria), `DIAS_PERM` fica para comparação, mas a duração usada é calculada por `dt_saida` - `dt_inter`. `VAL_TOT` para 
dizer o valor total da AIH, `def_cobranca` para dizer o motivo de saída: alta, transferência, óbito etc. ou permanência, e `N_AIH` como identificador da internação, 
para não perder a rastreabilidade

**O que ficou de fora e por quê:** Tirei as outras porque, para as sete perguntas (quando, quem, onde, de quê, quanto tempo, quanto custou, como terminou),
cada uma já tinha uma coluna que respondia sozinha, e o resto só acrescentava detalhe. `def_sexo`, `def_raca_cor`, `res_MUNNOME` e `res_SIGLA_UF` enriquecem o "quem",
mas a idade já dá o essencial. `DIAG_PRINC` e `def_procedimento_realizado` repetem ou aprofundam o "de quê", e o código bruto é menos legível que a descrição. 
`def_car_int`, `def_complex`, `def_nat_jur`, `UTI_MES_TO` e `CNES` ajudam a dar contexto e nuance, mas não respondem diretamente a nenhuma das sete perguntas. 
`dt_saida` não foi cortada: inicialmente eu a considerava redundante, por supor que se deduzia de `dt_inter` mais `DIAS_PERM`, mas a investigação mostrou que em 376 
das 66.998 linhas (0,6%) `DIAS_PERM` difere da diferença entre as datas, então `dt_saida` é necessária para calcular a duração real. `MORTE`: cortada (confirmado). 
`MORTE` foi cortada porque é redundante: o óbito pode ser derivado de `COBRANCA` (41, 42 ou 43), e as duas concordam em todas as linhas de jan/2025. Mantemos 
`COBRANCA` porque, além de indicar se houve óbito, distingue o tipo de declaração de óbito. Evidência em exploration.md.

**Pendências:**
- Achar o significado dos códigos de `COBRANCA` (41, 42 e 43 em especial). O dicionário da plataforma descreve as colunas, mas não os valores de cada código.
- Conferir o formato de `DT_INTER` e `DT_SAIDA` no arquivo cru (`df["DT_INTER"].head()`) antes de converter para data.
- `N_AIH` não é único (143 repetições em jan/2025). Chave candidata: `N_AIH` + `DT_SAIDA`, a validar com mais meses (Dia 10). O tratamento dos repetidos é decidido no
Dia 19.
- Decidir o idioma dos nomes de colunas que eu crio (metadados e derivadas) antes do Dia 4
