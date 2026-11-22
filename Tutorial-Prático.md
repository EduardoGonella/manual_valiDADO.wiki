<h2>Meu primeiro projeto com ValiDADO</h2>

<p>
  Neste tutorial, vamos utilizar o ValiDADO para identificar campos nulos em uma tabela de usuários de um banco de dados MySQL.
  Ao final, será possível visualizar os registros que apresentam inconsistências e suas respectivas gravidades.
</p>

<h2>Preparando o banco de dados</h2>

<p>
  Primeiramente, crie um banco de dados para o exemplo:
</p>

<pre><code class="language-sql">CREATE DATABASE validado_tutorial;
USE validado_tutorial;

CREATE TABLE usuarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100)
);

INSERT INTO usuarios (nome) VALUES
('Eduardo'),
(NULL),
('Gabriely'),
(NULL);</code></pre>

<p>
  Foi criada uma tabela <code>usuarios</code> com quatro registros.
  Dois deles possuem o campo <code>nome</code> nulo, que será a inconsistência identificada pelo framework.
</p>

<h2>Configurando a conexão</h2>

<p>
  Antes de executar o exemplo, configure o arquivo <code>util/config.php</code> com as informações de acesso ao banco de dados:
</p>

<pre><code class="language-php">&lt;?php

define("DB_HOST", "localhost");
define("DB_NAME", "validado_tutorial");
define("DB_USER", "root");
define("DB_PASSWORD", "");</code></pre>

<p>
  Altere os valores de acordo com as configurações do seu ambiente MySQL.
</p>

<h2>Criando o primeiro código</h2>

<p>
  Na pasta principal do projeto, crie um arquivo PHP chamado <code>exemplo.php</code>, com o seguinte conteúdo:
</p>

<pre><code class="language-php">&lt;?php

require_once(__DIR__ . "/fwk/ValiDADO.php");

// Cria uma instância do framework
$validado = new ValiDADO();

// Define a regra de validação
$validado->definirRegras("not null", "alta");

// Executa a validação
$resultado = $validado->validar("usuarios", "nome");

// Exibe os resultados
echo "&lt;pre&gt;";
print_r($resultado);
echo "&lt;/pre&gt;";

?&gt;</code></pre>

<h2>Entendendo o código</h2>

<p>
  Cada parte do código possui uma função específica dentro do funcionamento do framework:
</p>

<ul>
  <li><code>require_once()</code>: importa o arquivo principal <code>ValiDADO.php</code>, disponibilizando a classe e suas dependências.</li>
  <li><code>new ValiDADO()</code>: cria uma instância do framework, inicializando os objetos <code>Regras</code> e <code>DAO</code>.</li>
  <li><code>definirRegras("not null", "alta")</code>: define a regra de validação como <code>not null</code> e estabelece a gravidade dos erros como alta.</li>
  <li><code>validar("usuarios", "nome")</code>: executa a validação da coluna <code>nome</code> na tabela <code>usuarios</code>.</li>
  <li><code>print_r()</code>: apresenta a lista de inconsistências retornada pelo framework.</li>
</ul>

<h3>Parâmetros de definirRegras()</h3>

<p>
  O método <code>definirRegras()</code> recebe quatro parâmetros:
</p>

<pre><code class="language-php">definirRegras($tipo, $gravidade, $condicao, $correcao);</code></pre>

<ul>
  <li><strong>tipo:</strong> identifica qual regra será aplicada.</li>
  <li><strong>gravidade:</strong> determina o nível de gravidade da inconsistência.</li>
  <li><strong>condicao:</strong> recebe parâmetros adicionais necessários para determinadas regras.</li>
  <li><strong>correcao:</strong> define se haverá uma correção automática dos dados. Seu valor padrão é <code>false</code>.</li>
</ul>

<p>
  Neste exemplo, utilizamos apenas os dois primeiros parâmetros, mantendo os valores padrão dos demais.
</p>

<h2>Resultado esperado</h2>

<p>
  Após executar o arquivo <code>exemplo.php</code>, o ValiDADO deverá identificar os dois registros que possuem valores nulos na coluna <code>nome</code>.
</p>

<p>O retorno será semelhante a:</p>

<pre><code class="language-text">Array
(
    [0] =&gt; Array
        (
            [2] =&gt; Campo nulo
            [gravidade] =&gt; alta
        )

    [1] =&gt; Array
        (
            [4] =&gt; Campo nulo
            [gravidade] =&gt; alta
        )
)</code></pre>

<p><strong>Interpretando o resultado:</strong></p>

<ul>
  <li>O primeiro erro corresponde ao registro de ID 2.</li>
  <li>O segundo erro corresponde ao registro de ID 4.</li>
  <li>Ambos apresentam a inconsistência "Campo nulo".</li>
  <li>A gravidade dos dois problemas foi definida como <code>alta</code>.</li>
</ul>

<p>
  Os registros de ID 1 e 3 não aparecem porque não apresentam a inconsistência analisada.
</p>

<h2>Erros comuns e soluções</h2>

<p>
  Durante a execução do exemplo, alguns problemas podem acontecer:
</p>

<table>
  <thead>
    <tr>
      <th>Problema</th>
      <th>Possível solução</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Erro de conexão com o banco</td>
      <td>Verifique as credenciais e as configurações de conexão.</td>
    </tr>
    <tr>
      <td>Banco de dados não encontrado</td>
      <td>Confira se <code>validado_tutorial</code> foi criado corretamente.</td>
    </tr>
    <tr>
      <td>Tabela não encontrada</td>
      <td>Verifique se a tabela <code>usuarios</code> existe no banco configurado.</td>
    </tr>
    <tr>
      <td>Coluna não encontrada</td>
      <td>Confira se o atributo <code>nome</code> está escrito corretamente.</td>
    </tr>
    <tr>
      <td>Erro ao importar o framework</td>
      <td>Verifique o caminho utilizado no <code>require_once()</code>.</td>
    </tr>
    <tr>
      <td>Erro relacionado ao PDO</td>
      <td>Confira se as extensões <code>PDO</code> e <code>pdo_mysql</code> estão habilitadas no PHP.</td>
    </tr>
  </tbody>
</table>

<p>
  <strong>Importante:</strong> as tabelas utilizadas pelo framework precisam possuir uma coluna chamada <code>id</code>, pois ela é utilizada para identificar os registros que apresentam inconsistências.
</p>

<h2>Conclusão</h2>

<p>
  Neste primeiro exemplo, utilizamos o ValiDADO para identificar valores nulos em uma tabela de usuários.
  Foi possível configurar uma regra, executar a validação e receber um relatório contendo os registros problemáticos e suas respectivas gravidades.
</p>

<p>
  O mesmo procedimento pode ser aplicado às demais regras implementadas no framework, como <code>intervalo</code>, <code>unique</code>, <code>fk</code>, <code>minlen</code>, <code>maxlen</code>, <code>validType</code>, <code>normCase</code> e <code>trim</code>.
</p>