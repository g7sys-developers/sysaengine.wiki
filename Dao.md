# Introdução

A versão inicial do sistema foi desenvolvida com base nos conceitos de DAO (Data Access Object) e VO (Value Object), o que resultou em sua ampla utilização no projeto. Com o passar do tempo e a necessidade de evolução, estamos implementando melhorias para aprimorar o sistema, mantendo compatibilidade com a abordagem original. Essa evolução, chamada de "DAO 2.0", busca trazer modernização sem a necessidade de uma reformulação completa.

Aqui está uma versão reescrita e organizada para o GitHub Wiki:

---

# Instanciando a Classe

O sistema DAO foi desenvolvido com base no antigo **AmaEngine** para o sistema atual. Em vez de utilizar o autoload na pasta `vendor`, o AmaEngine é responsável por gerenciar o carregamento dos pacotes do projeto. 

Abaixo, vamos demonstrar como realizar um *select* simples em uma tabela fictícia.

## Select Simples

Nesta seção, faremos um *select* para buscar a série "Jaspion" dentro de uma tabela imaginária chamada `imaginaria`.

### Parâmetros da Classe `dao`

Ao instanciar a classe `dao`, fornecemos os seguintes parâmetros:
1. **Schema da tabela**: O esquema no PostgreSQL onde a tabela está localizada.
2. **Nome do objeto**: Neste caso, a tabela `imaginaria`.
3. **Propriedades**: Um array contendo as propriedades que serão armazenadas no VO (Value Object).
4. **Tipo de WHERE**: Define se o filtro será manual ou automático. Use `true` para where manual.

### Exemplo de Código

```php
require_once __DIR__ . '/library/amaengine/amaengine.class.php';

use sysaengine\dao;

// Instanciando a classe para a tabela imaginária
$imaginaria = new dao(
    'public',                // Schema
    'imaginaria',            // Nome da tabela
    ['descricao' => 'Jaspion'], // Propriedades
    true                     // Where manual
);

// Realizando um SELECT simples
$resultados = $imaginaria->select('*', 'descricao = ?');

// Exibindo os resultados
var_dump($resultados);
```

### Explicação do Código

1. O **schema** é definido como `public`.
2. A tabela alvo é `imaginaria`.
3. A propriedade a ser filtrada é `descricao`, com o valor "Jaspion".
4. O filtro `WHERE` é construído manualmente através do parâmetro `'descricao = ?'`.

Esse exemplo mostra como integrar a classe DAO utilizando o AmaEngine para realizar operações no banco de dados de forma eficiente e estruturada.

--- 

Se precisar de mais ajustes, estou à disposição!