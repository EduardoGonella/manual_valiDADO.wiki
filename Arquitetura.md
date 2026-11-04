Aqui está a arquitetura do framework


2 - Arquitetura — Como o Framework funciona por dentro? 

O ValiDADO funciona como um inspetor de qualidade de dados através de um fluxo sequencial. Em primeira instância, o usuário define as regras e critérios que a informação deve seguir. Posteriormente, o framework estabelece conexão com o banco de dados, consulta as tabelas selecionadas e o validador confere os registros com base nas regras estabelecidas. Cada inconsistência identificada é registrada em um objeto de erro e, por fim, o framework retorna essa relação organizada de problemas, oferecendo opcionalmente um dashboard para visualização dos resultados.
Fluxo de funcionamento
USUÁRIO DEFINE AS REGRAS
↓
FRAMEWORK ESTABELECE CONEXÃO COM O BANCO
↓
FRAMEWORK CONSULTA AS TABELAS SELECIONADAS
↓
VALIDADOR VERIFICA OS DADOS COM BASE NAS REGRAS
↓
INCONSISTÊNCIAS SÃO REGISTRADAS EM OBJETOS ERRO
↓
FRAMEWORK RETORNA OS RESULTADOS
↓
(OPCIONAL) DASHBOARD APRESENTA AS INCONSISTÊNCIAS
