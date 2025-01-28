# Introdução

A versão inicial do sistema foi desenvolvida com base nos conceitos de DAO (Data Access Object) e VO (Value Object), o que resultou em sua ampla utilização no projeto. Com o passar do tempo e a necessidade de evolução, estamos implementando melhorias para aprimorar o sistema, mantendo compatibilidade com a abordagem original. Essa evolução, chamada de "DAO 2.0", busca trazer modernização sem a necessidade de uma reformulação completa.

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

## Contador de Registros

Nesta seção, veremos como utilizar o DAO para contar o número de registros em uma tabela fictícia. Este exemplo demonstra como obter a contagem de registros diretamente do banco de dados.

### Exemplo de Código

```php
require_once __DIR__ . '/library/amaengine/amaengine.class.php';

use sysaengine\dao;

// Instanciando a classe para a tabela imaginária
$imaginaria = new dao(
    'public',                      // Schema
    'imaginaria',                  // Nome da tabela
    ['descricao' => 'Jaspion'],    // propriedade a ser injetada no where
    true                           // Where automático
);

// Obtendo a contagem de registros
$totalRegistros = $imaginaria->count('descricao = ? AND ativo');

// Exibindo a contagem de registros
var_dump($totalRegistros);
```

### Explicação do Código

1. O método `count` é utilizado para obter o número de registros que correspondem aos critérios do *where*.
2. No exemplo acima, a contagem será feita com base nos registros em que `descricao = 'Jaspion'` e `ativo = true`.
3. O segundo parâmetro do método `count` permite passar valores para os *placeholders* no *where*.

---

## Validando se Existe Registro(s)

Aqui, validaremos se há registros na tabela que atendem a uma condição específica. Esse processo é útil para evitar operações desnecessárias quando nenhum registro corresponde ao critério.

### Exemplo de Código

```php
require_once __DIR__ . '/library/amaengine/amaengine.class.php';

use sysaengine\dao;

// Instanciando a classe para a tabela imaginária
$imaginaria = new dao(
    'public',                     // Schema
    'imaginaria',                 // Nome da tabela
    ['descricao' => 'Jaspion'],   // Propriedade a ser injetada no where
    true                          // Where automático
);

// Validando se existe registro
$existeRegistro = $imaginaria->exists('descricao = ?');

// Exibindo o resultado
var_dump($existeRegistro); // Retorna true ou false
```

### Explicação do Código

1. O método `exists` verifica se há ao menos um registro que atenda ao critério informado no *where*.
2. O retorno é um booleano (`true` ou `false`), indicando se o registro existe ou não.

---

## Retornando o Statement do Select

Nesta seção, retornaremos o *statement* de um *select*, permitindo manipular diretamente o resultado da consulta. Isso é útil para casos em que precisamos de mais controle sobre os dados.

### Exemplo de Código

```php
require_once __DIR__ . '/library/amaengine/amaengine.class.php';

use sysaengine\dao;

// Instanciando a classe para a tabela imaginária
$imaginaria = new dao(
    'public',                     // Schema
    'imaginaria',                 // Nome da tabela
    ['descricao' => 'Jaspion'],   // Propriedade a ser inejtada no where
    true                          // Where automático
);

// Obtendo o statement do select
$statement = $imaginaria->selectStatement('*', 'descricao = ?');

// Iterando pelos resultados
while ($linha = $statement->fetch(PDO::FETCH_ASSOC)) {
    var_dump($linha);
}
```

### Explicação do Código

1. O método `selectStatement` retorna o *statement* da consulta, permitindo acesso direto aos métodos do PDO, como `fetch` e `fetchAll`.
2. No exemplo acima, a consulta seleciona todos os campos onde `descricao = 'Jaspion'`.
3. A iteração permite trabalhar com cada linha do resultado individualmente.

---

## Update customizado
Agora é possível fazer updates ao invés de somente utilizar o conceito de upsert.

```php
require_once __DIR__ . '/library/amaengine/amaengine.class.php';

use sysaengine\dao;

// Instanciando a classe para a tabela imaginária
$imaginaria = new dao(
    'public',                // Schema
    'imaginaria',            // Nome da tabela
    [
         'status' => false,
         'descricao' => 'Jaspion'
    ]                       // propriedade a ser injetada no where
);

// Obtendo o statement do select
$imaginaria->update('status = ?', 'descricao = ?');
```

### Explicação do Código

1. O método `update` retorna o *statement* ou false se o update falhar.
2. No exemplo acima, o update alterar o status pra false onde a descrição for Jaspion

---

## Insert
Outra novidade é a possibilidade de fazer insert sem o uso do conceito de upsert.

```php
require_once __DIR__ . '/library/amaengine/amaengine.class.php';

use sysaengine\dao;

// Instanciando a classe para a tabela imaginária
$imaginaria = new dao(
    'public',                // Schema
    'imaginaria',            // Nome da tabela
    [
         'status' => true,
         'descricao' => 'Jiraya'
    ]                      // propriedade a ser injetada no where
);

// Obtendo o statement do select
$imaginaria->insert();
```

### Explicação do Código

1. O método `insert` retorna o *statement* ou false se o insert falhar.
2. No exemplo acima, insere um novo registro com o Status true pra série Jiraya

---

## Upsert - Save
O save agora utiliza somente a primary key como validação, para fazer insert ou update se faz necessário o preenchimento de toda a primary key
para update, ou deixar a primary key incomplete ou inexistente para insert.

### Exemplo atualizando o status para false da série Jiraya

```php
require_once __DIR__ . '/library/amaengine/amaengine.class.php';

use sysaengine\dao;

// Instanciando a classe para a tabela imaginária
$imaginaria = new dao(
    'public',                // Schema
    'imaginaria',            // Nome da tabela
    [
         'status' =>    false,
         'descricao' => 'Jiraya',
         'id' => 2
    ]                       // propriedade a ser injetada no where
);

// Obtendo o statement do select
$imaginaria->save();
```

### Exemplo criar um novo registro para a série Power Rangers com o status true
```php
require_once __DIR__ . '/library/amaengine/amaengine.class.php';

use sysaengine\dao;

// Instanciando a classe para a tabela imaginária
$imaginaria = new dao(
    'public',                // Schema
    'imaginaria',            // Nome da tabela
    [
         'status' =>    true,
         'descricao' => 'Power Rangers
    ]                       // propriedade a ser injetada no where                 
);

// Obtendo o statement do select
$imaginaria->save();
```