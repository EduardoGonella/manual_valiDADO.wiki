## 2 - Arquitetura<br><br>
<br>

### Como o Framework funciona por dentro? 

<br>

O **ValiDADO** funciona como um inspetor de qualidade de dados através de um fluxo sequencial. Em primeira instância, o usuário define as regras e critérios que a informação deve seguir. Posteriormente, o framework estabelece conexão com o banco de dados, consulta as tabelas selecionadas e o validador confere os registros com base nas regras estabelecidas. Cada inconsistência identificada é registrada em um objeto de erro e, por fim, o framework retorna essa relação organizada de problemas, oferecendo opcionalmente um dashboard para visualização dos resultados.<br><br><hr>
<br>
### Fluxo de funcionamento<br><br>
USUÁRIO DEFINE AS REGRAS<br>
↓<br>
FRAMEWORK ESTABELECE CONEXÃO COM O BANCO<br>
↓<br>
FRAMEWORK CONSULTA AS TABELAS SELECIONADAS<br>
↓<br>
VALIDADOR VERIFICA OS DADOS COM BASE NAS REGRAS<br>
↓<br>
INCONSISTÊNCIAS SÃO REGISTRADAS EM OBJETOS ERRO<br>
↓<br>
FRAMEWORK RETORNA OS RESULTADOS<br>
↓<br>
(OPCIONAL) DASHBOARD APRESENTA AS INCONSISTÊNCIAS<br><br>
