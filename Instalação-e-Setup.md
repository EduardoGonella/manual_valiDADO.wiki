<h2>Requisitos</h2>

<ul>
  <li>PHP 7.4 ou superior;</li>
  <li>MySQL ou MariaDB;</li>
  <li>PDO e a extensão <code>pdo_mysql</code> habilitados no PHP.</li>
</ul>

<p>
  Não depende de um servidor web específico: você pode usar o ambiente PHP de sua preferência.
</p>

<h2>Instalação</h2>

<ol>
  <li>
    Coloque a pasta do projeto no local de onde o seu ambiente PHP executa os arquivos.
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
  Execute o arquivo no seu ambiente PHP, seja pelo navegador, seja pela linha de comando.
  Se a conexão estiver configurada e o banco estiver disponível, a linha <code>new ValiDADO()</code> cria o objeto.
</p>

<p>
  Ao ser construído, <code>ValiDADO</code> instancia as classes de regras e acesso a dados e carrega os registros do banco configurado.
  Por isso, o banco e suas tabelas precisam estar disponíveis antes de criar o objeto.
</p>