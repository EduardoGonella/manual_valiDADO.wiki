<h1>Framework ValiDADO</h1>

<p>
  ValiDADO é um framework PHP que carrega os dados do banco de dados e permite aplicar validações sobre eles.
  Este guia prepara o ambiente e termina no momento em que o objeto <code>ValiDADO</code> é criado.
</p>

<h2>Requisitos</h2>

<ul>
  <li>PHP 7.4 ou superior;</li>
  <li>MySQL ou MariaDB;</li>
  <li>PDO e a extensão <code>pdo_mysql</code> habilitados no PHP.</li>
</ul>

<p>
  O projeto não usa Composer: as classes necessárias são incluídas pelos próprios arquivos PHP.
</p>

<h2>Instalação</h2>

<ol>
  <li>
    Instale e inicie o Apache e o MySQL/MariaDB.
    No Windows, você pode usar o XAMPP.
  </li>
  <li>
    Coloque a pasta do projeto no diretório servido pelo Apache.
    Por exemplo:
    <pre><code class="language-text">C:\xampp\htdocs\fwkvalidado</code></pre>
  </li>
  <li>
    Tenha disponível o banco de dados MySQL/MariaDB cujas tabelas você deseja validar.
    O framework funciona com o banco de sua escolha e não depende de nenhum banco específico.
  </li>
</ol>

<h2>Configuração da conexão</h2>

<p>
  Abra <code>util/config.php</code> e informe os dados de acesso ao banco que será validado:
</p>

<pre><code class="language-php">define("DB_HOST", "localhost");
define("DB_NAME", "seu_banco");
define("DB_USER", "root");
define("DB_PASSWORD", "");</code></pre>

<p>
  Altere host, nome do banco, usuário e senha conforme a sua configuração local.
  O valor de <code>DB_NAME</code> deve ser o nome do banco que o framework vai consultar.
</p>

<h2>Criar o objeto <code>ValiDADO</code></h2>

<p>
  Crie um arquivo PHP na pasta do projeto, por exemplo <code>exemplo.php</code>, com este conteúdo:
</p>

<pre><code class="language-php">&lt;?php

require_once(__DIR__ . "/fwk/ValiDADO.php");

$validado = new ValiDADO();</code></pre>

<p>
  Abra o arquivo pelo servidor local, por exemplo em <code>http://localhost/fwkvalidado/exemplo.php</code>.
  Se a conexão estiver configurada e o banco estiver disponível, a linha <code>new ValiDADO()</code> cria o objeto.
</p>

<p>
  Ao ser construído, <code>ValiDADO</code> instancia as classes de regras e acesso a dados e carrega os registros do banco configurado.
  Por isso, o banco e suas tabelas precisam estar disponíveis antes de criar o objeto.
</p>