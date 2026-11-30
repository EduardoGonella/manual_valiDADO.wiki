<h3>Como o Framework funciona por dentro?</h3>

<p>
  O <strong>ValiDADO</strong> funciona como um inspetor de qualidade de dados através de um fluxo sequencial.
  Em primeira instância, o usuário define as regras e critérios que a informação deve seguir.
  Posteriormente, o framework estabelece conexão com o banco de dados, consulta uma tabela selecionada e o validador confere os registros com base nas regras estabelecidas.
  Cada inconsistência identificada é registrada em um array associativo de erros e, por fim, o framework retorna essa relação organizada de problemas, oferecendo opcionalmente um dashboard para visualização dos resultados.
</p>

<hr>

<h3>Fluxo de funcionamento</h3>

<ol>
  <li>Criação da instância da classe valiDADO</li>
  <li>Framework estabelece conexão com o banco</li>
  <li>Usuário usa o método <code>definirRegras()</code> para selecionar as regras</li>
  <li>Usuário usa o método <code>validar($tabela, $atributo)</code> para começar a análise</li>
  <li>Validador verifica os dados com base nas regras</li>
  <li>Inconsistências são registradas em um array associativo de erros</li>
  <li>Framework retorna os resultados</li>
  <li>(Opcional) Dashboard apresenta as inconsistências</li>
</ol>

<hr>

<h3>Conceitos importantes</h3>

<ol>
  <li>
    <strong>Acesso aos dados:</strong>
    Conexão PDO consulta as tabelas.
  </li>
  <li>
    <strong>Regras configuráveis:</strong>
    Usuário escolhe as regras a serem aplicadas em cada coluna. Cada regra é determinada por uma instância da classe Regra.
  </li>
  <li>
    <strong>Coordenação das validações:</strong>
    O ValiDADO analisa cada registro da coluna, aplicando as regras e registrando os erros encontrados.
  </li>
</ol>