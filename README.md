-------------------  ## PROJETO DE DADOS CHURN DE CLIENTES EM UM APLICATIVO DE COMIDA  ## --------------------


SELECT 
dc.*,
fc."DataUltimaTransacao"
FROM
	db_churn.dim_clientes dc 
	LEFT JOIN db_churn.fato_churn fc
	ON dc."ClientId" = fc."ClientId"