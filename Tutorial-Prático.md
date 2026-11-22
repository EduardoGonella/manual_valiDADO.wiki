<html>
<body>
<!--StartFragment--><h1><span>4. Tutorial Prático</span></h1><h2><span>Meu primeiro projeto com ValiDADO</span></h2><p><span>Nesta seção, vamos demonstrar como utilizar o framework ValiDADO para identificar inconsistências em um banco de dados MySQL. Para isso, criaremos uma tabela de usuários com alguns registros, incluindo um campo vazio, e aplicaremos uma regra para identificá-lo.</span></p><p><span>Ao final do exemplo, será possível visualizar quais registros apresentam inconsistências e qual é a gravidade do problema encontrado.</span></p><h3><span>1. Preparando o banco de dados</span></h3><p><span>Primeiramente, crie um banco de dados para o exemplo:</span></p><pre><code><span>CREATE DATABASE validado_tutorial;
USE validado_tutorial;</span></code></pre><p><span>Em seguida, crie uma tabela chamada </span><code><span>usuarios</span></code><span>:</span></p><pre><code><span>CREATE TABLE usuarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NULL
);</span></code></pre><p><span>Insira alguns registros para testar o framework:</span></p><pre><code><span>INSERT INTO usuarios (nome) VALUES
('Eduardo'),
(NULL),
('Gabriely');</span></code></pre><p><span>Observe que o segundo registro possui um valor nulo no campo </span><code><span>nome</span></code><span>. Essa será a inconsistência que queremos identificar.</span></p><h3><span>2. Configurando a conexão</span></h3><p><span>Antes de executar o exemplo, abra o arquivo:</span></p><p><code><span>util/config.php</span></code></p><p><span>Configure as informações de conexão com o banco de dados criado anteriormente:</span></p><pre><code><span>&lt;?php

define("DB_HOST", "localhost");
define("DB_NAME", "validado_tutorial");
define("DB_USER", "root");
define("DB_PASSWORD", "");</span></code></pre><p><span>Altere os valores de acordo com as configurações do seu ambiente MySQL.</span></p><h3><span>3. Criando o primeiro código</span></h3><p><span>Na pasta principal do projeto, crie um arquivo chamado </span><code><span>exemplo.php</span></code><span>.</span></p><p><span>Adicione o seguinte código:</span></p><pre><code><span>&lt;?php

require_once(__DIR__ . "/fwk/ValiDADO.php");

// Cria uma instância do framework
$validado = new ValiDADO();

// Define a regra de consistência
$validado-&gt;definirRegras("not null", "alta");

// Executa a validação
$resultados = $validado-&gt;validar("usuarios", "nome");

// Exibe os resultados
echo "&lt;pre&gt;";
print_r($resultados);
echo "&lt;/pre&gt;";

?&gt;</span></code></pre><h3><span>4. Entendendo o código</span></h3><p><span>Cada parte do código possui uma função específica:</span></p><ul><li><p><strong><span>require_once():</span></strong><span> importa o arquivo principal do framework, permitindo utilizar a classe </span><code><span>ValiDADO</span></code><span>.</span></p></li><li><p><strong><span>new ValiDADO():</span></strong><span> cria uma instância do framework, inicializando seus componentes de regras e acesso aos dados.</span></p></li><li><p><strong><span>definirRegras("not null", "alta"):</span></strong><span> estabelece a regra de que o campo não deve possuir valores nulos e define a gravidade da inconsistência como alta.</span></p></li><li><p><strong><span>validar("usuarios", "nome"):</span></strong><span> inicia a análise da coluna </span><code><span>nome</span></code><span>, pertencente à tabela </span><code><span>usuarios</span></code><span>.</span></p></li><li><p><strong><span>print_r():</span></strong><span> apresenta os resultados retornados pelo framework, permitindo visualizar os registros que apresentaram inconsistências.</span></p></li></ul><p><span>O método </span><code><span>validar()</span></code><span> retorna uma lista de inconsistências identificadas durante a análise.</span></p><h3><span>5. Resultado esperado</span></h3><p><span>Ao executar o arquivo, o framework deverá identificar que o registro de ID 2 possui um valor nulo na coluna </span><code><span>nome</span></code><span>.</span></p><p><span>O resultado será semelhante a:</span></p><pre><code><span>Array
(
    [0] =&gt; Array
        (
            [2] =&gt; Campo nulo
            [gravidade] =&gt; alta
        )
)</span></code></pre><p><span>Isso significa que:</span></p><ul><li><p><span>O registro identificado possui ID 2.</span></p></li><li><p><span>A inconsistência encontrada foi um campo nulo.</span></p></li><li><p><span>A gravidade atribuída à inconsistência foi alta.</span></p></li></ul><p><span>Os outros dois registros não aparecem no resultado porque não apresentam o problema analisado.</span></p><h3><span>6. Erros comuns e soluções</span></h3><p><span>Durante a execução, alguns problemas podem ocorrer:</span></p>
Problema | Possível solução
-- | --
Erro ao conectar ao banco | Confira as credenciais e o nome do banco no arquivo util/config.php.
Banco de dados inexistente | Verifique se o banco foi criado corretamente.
Tabela não encontrada | Confira se a tabela usuarios existe no banco configurado.
Coluna não encontrada | Verifique se o nome da coluna informado em validar() está correto.
Erro ao incluir o framework | Confira se o caminho fwk/ValiDADO.php está correto em relação ao arquivo exemplo.php.
Erro relacionado ao PDO | Verifique se as extensões PDO e pdo_mysql estão habilitadas no PHP.

<p><strong><span>Importante:</span></strong><span> as tabelas utilizadas pelo ValiDADO precisam possuir uma coluna chamada </span><code><span>id</span></code><span>, pois o framework utiliza esse identificador para localizar os registros que apresentam inconsistências.</span></p><h3><span>7. Conclusão</span></h3><p><span>Com esse exemplo, foi possível utilizar o ValiDADO para estabelecer uma conexão com um banco de dados, configurar uma regra de consistência, executar uma validação e identificar um registro com dados inconsistentes.</span></p><p><span>Esse é o fluxo básico de utilização do framework. A partir dele, o usuário pode explorar outras regras disponíveis, como identificação de valores duplicados, verificação de intervalos, validação de chaves estrangeiras e correções automáticas.</span></p><!--EndFragment-->
</body>
</html>