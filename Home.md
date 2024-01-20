# Manual de utilização

A página de consulta é bem simples, ao carregar ela exibe todas as transferências recebidas via Pix do dia, ordenadas do mais recente ao mais antigo.

## Filtrar por data

É possível consultar transações de dia anteriores, bastando apenas informar a _**data inicial**_, _**data final**_ e clicar em `Filtrar`.

Dessa forma serão retornados os registros de transações do período solicitado, ordenadas de forma _ascendente_, ou seja, o mais antigo primeiro.

***

## Buscar por CPF/CNPJ ou E2EID

Também é possivel fazer buscas nos registros usando como critério o CPF/CNPJ do remente, ou o **E2EID**.

> **E2EID:** O identificador da transação ou End to End ID é utilizado para identificar um pagamento Pix realizado contemplando todo o mercado, ou seja, o End to End ID de cada transação é único e não se repetirá dentro do arranjo. 

>Quando for buscar pelo CPF ou CNPJ informar apenas números, não colocar pontos ou hífen, caso contrário a busca não irá retornar nenhum registro.

O campo de busca permite o uso do _wildcard_ (**%**) para refinar os resultados.

Ao informar o numero do CPF completo, `99988877766`, por exemplo, o sistema vai buscar no banco de dados os registros vinculados a esse CPF. Se for informado uma parte apenas, `999`, o sistema vai trazer os registros vinculados a um CPF ou CNPJ que começe com `999`.

Agora se for colocado `%999` no campo de busca, o sistema vai retornar os registros que contém `999` em **qualquer posição** do CPF ou CNPJ.

### Exemplos:

* Buscar pelo CPF/CNPJ **99988877766**:

|Valor|Pagador|Data e Hora| CPF/CNPJ|
| -- | -- | -- | -- |
|R$ 2,99|Jonh Doe|13/01/2024 14:35:24| **999.888.777-66** | 

* Buscar pelo CPF/CNPJ **999**:

|Valor|Pagador|Data e Hora| CPF/CNPJ|
| -- | -- | -- | -- |
|R$ 2,99|Jonh Doe|13/01/2024 14:35:24| **999**.888.777-66 | 
|R$ 142,90|Zé|15/01/2024 17:31:33| **999**.666.444-33 |

* Buscar pelo CPF/CNPJ **%999**:

|Valor|Pagador|Data e Hora| CPF/CNPJ|
| -- | -- | -- | -- |
|R$ 45,70|Loja Baratão Ltda.|12/01/2024 09:58:43| 11.**999**.888/7777-66 |
|R$ 2,99|Jonh Doe|13/01/2024 14:35:24| **999**.888.777-66 | 
|R$ 142,90|Zé|15/01/2024 17:31:33| **999**.666.444-33 |
|R$ 36,10|Maria|19/01/2024 12:13:07| 777.55**9.99**8-88 |

> ### **A lógica acima também se aplica nas buscas quando o critério é o E2EID!**

