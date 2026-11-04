

### Como o Framework funciona por dentro? 

<br>

O **ValiDADO** funciona como um inspetor de qualidade de dados através de um fluxo sequencial. Em primeira instância, o usuário define as regras e critérios que a informação deve seguir. Posteriormente, o framework estabelece conexão com o banco de dados, consulta as tabelas selecionadas e o validador confere os registros com base nas regras estabelecidas. Cada inconsistência identificada é registrada em um objeto de erro e, por fim, o framework retorna essa relação organizada de problemas, oferecendo opcionalmente um dashboard para visualização dos resultados.<br><br><hr>
<br>
<h3>Fluxo de funcionamento</h3>

Usuário define as regras
<br>↓<br>
Framework estabelece conexão com o banco
<br>↓<br>
Framework consulta as tabelas selecionadas
<br>↓<br>
Validador verifica os dados com base nas regras
<br>↓<br>
Inconsistências são registradas em objetos Erro
<br>↓<br>
Framework retorna os resultados
<br>↓<br>
(Opcional) Dashboard apresenta as inconsistências
