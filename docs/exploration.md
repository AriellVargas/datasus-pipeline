## Exploração do SIH-RD, RS, jan/2025

**Data:** 13/11/2026 (atualizado em 16/11/2026)

## O que é o arquivo
- Arquivo: `RDRS2501.parquet`, 3,72 MB
- 66.998 linhas e 113 colunas
- Todas as colunas chegaram como texto (`object`), embora o dicionário da plataforma declare tipos como `int8` e `float8`
- O arquivo traz só as 113 colunas originais do SIH. As colunas `dt_*`, `def_*`, `int_*` e `res_*` do dicionário da plataforma são derivadas e não vêm nele

## Colunas que parecem importantes
- Ver a decisão em `decisions.md`

## Problemas de qualidade que notei
- Ano, mês e números vêm como texto
- Colunas com nomes que sugerem dado pessoal: `CPF_AUT`, `GESTOR_CPF`, `NUM_FILHOS`, `CNPJ_MANT`. Os dados são públicos e anonimizados quanto aos pacientes, mas preciso conferir o conteúdo dessas colunas antes de subir para o GitHub (Dia 3)
- `DT_INTER` registra internações de dezembro de 2024 ([preencher] linhas). Isso importa para o pipeline: filtrar por `DT_INTER` não dá o mesmo conjunto que o arquivo do mês. O arquivo é organizado por `ANO_CMPT` e `MES_CMPT` (mês de processamento), o que provavelmente explica a mistura

## Perguntas
- Resolvida: `DT_SAIDA - DT_INTER` é igual a `DIAS_PERM`? Ver Descobertas
- Aberta: significado dos códigos de `COBRANCA` (41, 42 e 43 em especial)
- Aberta: formato de `DT_INTER` e `DT_SAIDA` no arquivo cru

## Descobertas

### `DIAS_PERM` contra as datas
- Havia duas formas de medir a duração: a coluna `DIAS_PERM` ou a diferença `DT_SAIDA - DT_INTER`
- Das 66.998 linhas, 66.622 batem (99,4%) e 376 não batem (0,6%)
- Nas 376 linhas, `DIAS_PERM` é igual ao dia do mês de `DT_SAIDA` (20 para o dia 20, 30 para o dia 30, 31 para o dia 31...), em [preencher] das 376
- Hipótese (ainda não verificada): `DIAS_PERM` conta só os dias dentro do mês de processamento, em internações que cruzam a virada de mês

### `MORTE` x `COBRANCA`
Comparei `MORTE` com `COBRANCA` em jan/2025 (66.998 internações) para saber se as duas colunas carregavam a mesma informação sobre óbito. Usei `pd.crosstab` e conferi com `value_counts` nas linhas com `MORTE = 1`.

Resultado: `MORTE = 1` ocorre exatamente quando `COBRANCA` é 41, 42 ou 43 (3.269 + 64 + 121 = 3.454 internações), e esses códigos nunca aparecem com `MORTE = 0`. Não há nulos em nenhuma das duas colunas. As duas colunas concordam em todas as linhas.

## Como reproduzir
```python
pd.crosstab(df["MORTE"], df["COBRANCA"], dropna=False)
df.loc[df["MORTE"].isin([1, "1"]), "COBRANCA"].value_counts()
```
