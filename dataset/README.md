# Busca e Salvamento

Este conjunto de dados traz a quantidade de registros de ocorrências de busca e salvamento atendidas pelo CBMMG desde janeiro de 2018, atualizada mensalmente. As ocorrências estão agregadas por ano, mês, natureza, município e unidade do CBMMG. O conjunto abrange as seguintes classes de naturezas da [Diretriz Integrada de Ações e Operações (DIAO)](https://diao.sids.mg.gov.br/ii-tipicas-bm):

| Classe | Descrição |
|--------|-----------|
| S01 | Salvamento aquático |
| S02 | Mergulho autônomo |
| S03 | Salvamento em altura |
| S04 | Salvamento terrestre típico |
| S05 | Salvamento terrestre – acidente de trânsito com vítima |
| S06 | Salvamento terrestre – diversos |
| S07 | Salvamento terrestre – PP/QBRN (produtos perigosos e agentes químicos, biológicos, radiológicos e nucleares) |

## Recorte: ocorrências de pronta resposta

Este conjunto reúne as ocorrências classificadas como de **pronta resposta**[^1], ocorrências de urgência e emergência típicas de bombeiro, em que a população ou outro órgão aciona o CBMMG e uma guarnição é enviada para o atendimento. O critério de pronta resposta, definido em 2022, foi aplicado a todo o período da base, inclusive aos anos de 2018 a 2021.

## Fonte dos dados

Os dados foram extraídos da Base Integrada de Segurança Pública (BISP), módulo Registro de Eventos de Defesa Social (REDS), um sistema integrado de registro de ocorrências de Minas Gerais.

## Estrutura do arquivo

- **Formato:** CSV
- **Codificação:** UTF-8 (com BOM)
- **Separador:** ponto e vírgula (`;`)
- **Cabeçalho:** uma linha

Os dados são agregados: cada linha corresponde a uma combinação de ano, mês, natureza, município e unidade, e a coluna `quantidade_ocorrencias` traz o total dessa combinação. Combinações sem nenhuma ocorrência não aparecem no arquivo. Se um município não tem linha em determinado mês, nenhuma ocorrência foi registrada ali naquele mês.

| Coluna | Descrição |
|--------|-----------|
| `ano` | Ano do fato |
| `mes` | Mês do fato, de 1 a 12, sem zero à esquerda |
| `natureza_codigo` | Código da natureza da ocorrência conforme a DIAO (ex.: S04007) |
| `natureza_descricao` | Descrição da natureza, em maiúsculas e sem acentos, conforme vigente na data do registro |
| `cdmunicipioibge6` | Código IBGE do município com 6 dígitos (sem o dígito verificador) |
| `dsmunicipiouf` | Nome do município seguido da sigla da UF (ex.: Abaeté-MG) |
| `rmbh` | Indica se o município pertence à Região Metropolitana de Belo Horizonte: S (sim) ou N (não) |
| `nome_unidade` | Unidade do CBMMG responsável pelo registro, com a nomenclatura da estrutura organizacional da época |
| `quantidade_ocorrencias` | Quantidade de registros REDS na combinação da linha |

## Período e atualização

Os dados começam em janeiro de 2018 e são atualizados mensalmente, com defasagem de um a três meses em relação ao mês corrente.

O REDS permite registrar hoje um fato ocorrido em data anterior, e alguns registros só são fechados dias depois do atendimento. Por isso, o último mês disponível pode estar incompleto, e os números dos meses mais recentes podem mudar entre uma atualização e outra. Esses meses ficam completos nas atualizações seguintes.

## Mudanças na tabela de naturezas

A tabela de naturezas da DIAO passou por revisões ao longo do período coberto. A descrição de cada linha é a que estava em vigor quando a ocorrência foi registrada. Por isso, um mesmo código pode aparecer com mais de uma descrição, e algumas naturezas só existem a partir de determinada data. Para séries históricas, recomenda-se observar o código e a descrição juntos.

### a) Revisão de dezembro de 2020 (em vigor a partir de 2021)

Criação da classe **S07 – Salvamento terrestre – PP/QBRN**, com as naturezas:

| Código | Descrição |
|--------|-----------|
| S07001 | Vazamento de GLP/gás natural (cozinha) |
| S07002 | Vazamento de combustível em local de abastecimento/similar |
| S07003 | Vazamento de fluido em cilindros/vasos de pressão |
| S07004 | Vazamento de produto QBRN |
| S07005 | Ameaça de bomba |
| S07006 | Acidente com agente biológico/bacteriológico |
| S07007 | Acidente com agente infeccioso (resíduo hospitalar) |
| S07008 | Acidente com agente químico |
| S07009 | Acidente com agente radiológico |
| S07010 | Acidente com agente nuclear |

As naturezas S07001 a S07005 têm a mesma descrição das naturezas O03003 a O03007, da classe O03 (Perigo de explosão/incêndio). A partir de 2021, esses atendimentos passaram a ser registrados na classe S07. Para comparar essas ocorrências ao longo de todo o período, é preciso considerar os dois códigos. Os dados de 2018 a 2020 estão no conjunto **Explosão e Incêndio**.

Outras naturezas criadas:

| Código | Descrição |
|--------|-----------|
| S03016 | Salvamento de praticante de paraglider, asa-delta e assemelhados |
| S04018 | Busca de cadáver com uso de cães |
| S04019 | Realização de cinoterapia |
| S04020 | Pessoa ou animal preso no interior do veículo |
| S04021 | Recuperação de bens em local de difícil acesso |
| S06011 | Corte de árvore caída sobre veículo |

Naturezas que tiveram o escopo ampliado:

| Código | Descrição antiga (período) | Descrição atual |
|--------|----------------------------|-----------------|
| S04003 | Acidente com maquinário agrícola (2018–2021) | Acidente com maquinário |
| S04005 | Deslizamento / soterramento (2018–2021) | Deslizamento/soterramento/corrida de massa |
| S04013 | Busca e recuperação de cadáver em terra (2018–2021) | Busca e recuperação de cadáver em terra/edificações |
| S04014 | Salvamento de pessoa com dedo estrangulado por anel (2018–2021) | Salvamento de pessoa com objeto preso ao corpo |

Nesses casos, a série a partir de 2021 inclui situações que antes eram registradas em outras naturezas. Por isso, o crescimento observado não corresponde necessariamente a um aumento real das ocorrências.

### b) Busca com cães em deslizamento ou soterramento

A natureza S04017 – Busca com cães de vítima em deslizamento/soterramento não consta mais na DIAO. Essas buscas passaram a ser registradas em S04016, que hoje abrange deslizamento, soterramento e estruturas colapsadas.

### c) Uso do código de classe em 2018 e 2019

Em 2018 e 2019 há registros com o código S01000 (Busca/salvamento afogamento), que é o código da própria classe S01, sem natureza específica.

### d) Descrições na base e no site da DIAO

Algumas descrições do REDS diferem da redação atual do site da DIAO. Por exemplo, S03015 aparece na base como "Salvamento de suicida" e no site como "Salvamento em altura em tentativa de suicídio". Prevalece o código da natureza.

### e) Naturezas com poucos registros

Algumas naturezas podem ter poucos ou nenhum registro em determinados anos. Isso reflete a raridade desses eventos e não é falha na extração.

---

[^1]: **Ocorrências de pronta resposta:** conforme a Resolução CBMMG nº 1.086, de 8 de novembro de 2022, são as naturezas de ocorrências típicas de bombeiro previstas na DIAO, excluídas as terminadas em `.999`. Elas abrangem incêndio e explosão (O01, O02, O03 e O04), P03001 e P03002, busca e salvamento (S01 a S07) e atendimento pré-hospitalar (V01 a V04). Este conjunto de dados contempla as classes S01 a S07.
