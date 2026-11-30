<h2>Vale a pena utilizar o ValiDADO?</h2>

<p>
  Após analisar e testar o ValiDADO, podemos concluir que o framework é uma ferramenta útil para identificar e tratar inconsistências em bancos de dados relacionais MySQL e MariaDB.
  Sua proposta é facilitar a verificação da qualidade dos dados, permitindo que o usuário escolha quais regras deseja aplicar, defina a gravidade dos problemas encontrados e simule as correções antes de aplicá-las.
</p>

<h2>Pontos fortes</h2>

<ul>
  <li>
    <strong>Regras personalizáveis:</strong> permite selecionar diferentes tipos de validação, como valores nulos (<code>not null</code>), duplicados (<code>unique</code>), intervalos inválidos (<code>intervalo</code>), chaves estrangeiras inexistentes (<code>fk</code>), tamanho mínimo e máximo de texto (<code>minlen</code> e <code>maxlen</code>), tipos de dados (<code>validType</code>) e espaços desnecessários (<code>trim</code>).
  </li>
  <li>
    <strong>Facilidade de utilização:</strong> possui uma estrutura simples, com métodos como <code>definirRegras()</code> e <code>validar()</code>, facilitando a utilização do framework.
  </li>
  <li>
    <strong>Retorno padronizado:</strong> todas as regras devolvem a mesma estrutura para cada registro problemático, com tabela, campo, identificador, regra, valor original, valor corrigido e gravidade, o que facilita o tratamento dos resultados.
  </li>
  <li>
    <strong>Gravidade definida pelo usuário:</strong> cada regra recebe o nível de gravidade que o desenvolvedor considerar adequado.
  </li>
  <li>
    <strong>Simulação das correções:</strong> o método <code>simular()</code> mostra como os valores ficariam após a aplicação das regras (<code>trim</code>, <code>normCase</code>, <code>minlen</code> e <code>maxlen</code>), encadeando várias regras em sequência sem alterar o banco de dados.
  </li>
  <li>
    <strong>Correção em lote com transação:</strong> o método <code>corrigirAll()</code> aplica as correções dentro de uma transação, confirmando as alterações em caso de sucesso e desfazendo tudo se ocorrer algum erro.
  </li>
  <li>
    <strong>Dashboard em HTML:</strong> gera tabelas com os registros inconsistentes, o valor original e o valor simulado, facilitando a visualização dos problemas.
  </li>
  <li>
    <strong>Segurança nas correções:</strong> os nomes de tabela e coluna são validados por expressão regular e os valores são enviados com <code>bindValue</code>, reduzindo o risco de SQL Injection.
  </li>
  <li>
    <strong>Integração com MySQL:</strong> utiliza PDO para acessar bancos de dados MySQL e MariaDB e descobre as tabelas automaticamente, sem exigir o mapeamento manual da estrutura.
  </li>
  <li>
    <strong>Flexibilidade:</strong> permite configurar condições específicas para determinadas regras, como limites de valores, quantidade mínima ou máxima de caracteres e normalização de textos.
  </li>
</ul>

<h2>Pontos fracos</h2>

<ul>
  <li>
    <strong>Dependência do PHP e MySQL:</strong> sua utilização está limitada ao ambiente PHP e aos bancos de dados compatíveis com a implementação atual, já que o framework utiliza o comando <code>SHOW TABLES</code>. Ele também depende de um arquivo de conexão (<code>util/Connection.php</code>) que fica fora da pasta do framework.
  </li>
  <li>
    <strong>Necessidade de configuração:</strong> o usuário precisa configurar corretamente a conexão com o banco de dados e conhecer a estrutura das tabelas que deseja validar.
  </li>
  <li>
    <strong>Identificação por ID:</strong> as tabelas precisam possuir uma coluna chamada <code>id</code>, pois o framework utiliza esse campo para identificar e corrigir os registros.
  </li>
  <li>
    <strong>Banco inteiro carregado na memória:</strong> ao ser criado, o framework executa um <code>SELECT *</code> em todas as tabelas. Isso funciona bem em bases pequenas, mas pode causar lentidão ou consumo excessivo de memória em bancos com muitos registros.
  </li>
  <li>
    <strong>Validação de uma regra por vez:</strong> o método <code>definirRegras()</code> acumula as regras para a simulação, mas o método <code>validar()</code> utiliza apenas a última regra definida, exigindo que o usuário chame <code>definirRegras()</code> novamente antes de cada validação.
  </li>
  <li>
    <strong>Regra desconhecida sem aviso:</strong> se o tipo da regra for digitado incorretamente, o método <code>validar()</code> retorna <code>null</code> em vez de informar o erro.
  </li>
  <li>
    <strong>Limitações na simulação:</strong> apenas as regras <code>trim</code>, <code>normCase</code>, <code>minlen</code> e <code>maxlen</code> possuem simulação. Nas demais, o valor corrigido aparece em branco no dashboard. Além disso, <code>normCase</code> só pode ser usada na simulação, e não no método <code>validar()</code>.
  </li>
  <li>
    <strong>Correções que alteram o dado original:</strong> a simulação de <code>minlen</code> completa o texto com a letra "X" e a de <code>maxlen</code> corta o texto, o que pode descaracterizar a informação e exige revisão antes da aplicação.
  </li>
  <li>
    <strong>Tratamento de valores nulos:</strong> as regras <code>intervalo</code>, <code>unique</code> e <code>fk</code> ignoram valores nulos, mas <code>minlen</code>, <code>maxlen</code> e <code>validType</code> não, o que pode gerar resultados diferentes entre as regras e avisos em versões recentes do PHP.
  </li>
  <li>
    <strong>Dashboard sem tratamento de HTML:</strong> os valores do banco são escritos diretamente no arquivo HTML. Caso algum dado contenha tags ou scripts, eles serão interpretados pelo navegador. O arquivo também acumula resultados até que <code>limparDashboard()</code> seja chamado.
  </li>
  <li>
    <strong>Necessidade de testes adicionais:</strong> mesmo com a simulação e a transação, as correções modificam diretamente os registros do banco de dados. O desfazer automático depende de tabelas com suporte a transações (como InnoDB), por isso é importante fazer backup e verificar os resultados antes de utilizá-las em ambientes de produção.
  </li>
</ul>

<h2>Quando vale a pena utilizar?</h2>

<p>
  O ValiDADO é indicado principalmente para projetos de pequeno e médio porte desenvolvidos em PHP que utilizam bancos de dados MySQL ou MariaDB, com tabelas que possuam a coluna <code>id</code>, e que precisam identificar problemas na qualidade das informações armazenadas.
</p>

<p>
  Pode ser utilizado em sistemas de cadastro, gerenciamento de usuários, controle de produtos e outras aplicações que necessitam verificar se os dados seguem determinadas regras de consistência.
</p>

<p>
  Também pode ser interessante para auditar a qualidade dos dados antes de uma migração ou da geração de relatórios, e para fazer a limpeza de informações com revisão prévia, utilizando a simulação e o dashboard, evitando verificações completamente manuais.
</p>

<p>
  Entretanto, para sistemas que utilizam outros bancos de dados, outras linguagens de programação, tabelas sem a coluna <code>id</code> ou bancos com grande volume de registros, será necessário adaptar o framework. O uso direto em produção, sem testes e sem backup, também não é recomendado.
</p>

<h2>Conclusão da equipe</h2>

<p>
  Em nossa avaliação, o ValiDADO apresenta uma proposta interessante e funcional para o tratamento de inconsistências em bancos de dados.
  Seu principal diferencial é reunir diferentes regras de validação em uma estrutura simples, com simulação das correções e aplicação em lote com transação, o que torna o processo mais seguro do que alterar os registros manualmente.
</p>

<p>
  Apesar de apresentar limitações que podem ser aprimoradas, como a validação de uma regra por vez, a necessidade da coluna <code>id</code> e o carregamento completo do banco na memória, consideramos que o framework cumpre sua proposta principal e pode contribuir para a melhoria da qualidade dos dados.
</p>

<p>
  Portanto, consideramos que vale a pena utilizar o ValiDADO em projetos PHP de pequeno e médio porte que necessitam de uma ferramenta de validação de dados integrada ao MySQL, especialmente quando existe a necessidade de identificar e corrigir inconsistências de maneira organizada e com revisão antes de alterar o banco de dados.
</p>