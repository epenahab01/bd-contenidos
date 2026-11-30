TEORIA

1. a) No, la instancia refuta k pero no confirma k. Es esperable que se registre otra "Lucía de Cáceres".
	1. LINEA(3, 'P2', 2) Se acepta al ser idéntica a la 5ª (En SQL no se aceptaría ya que es el modelo matemático)
	2. LINEA(3, 'P2', 1) Se rechaza. Viola la restricción de clave porque ya existe una clave primaria con ese mismo valor en la instancia
	3. PEDIDO(6, '2026...', 'C9', 'D2') Se rechaza. Viola la restricción de integridad referencial en id_cliente, que a su vez es FK que apunta a CLIENTE. 'C9' no pertenece a pi_ id_cliente(CLIENTE). 
	4. PEDIDO 4, id_rep = 'D2'. Se acepta 
	5. LINEA(1, 'P2' , 1) sustituir P2 por NULL.  Se rechaza porque si sustituimos la clave primaria por un valor NULL violamos la restricción de integridad de entidad.
	6. Borrar 'C1'. Política: borrado en cascada. Borrar 'C1' supone borrar PEDIDOS 1 y 3, que a su vez supone borrar LINEA 1, 2 y 5. 
	   Política: rechazar. No cambia nada.
	   Política: desvincular (SET NULL). En PEDIDOS 1 y 3 id_cliente = NULL. id_cliente en PEDIDO debe permitir NULL pero id_cliente no puede ser NULL porque no tiene el asterisco necesario que lo indique. 
	
	b) Diseñar en el modelo relacional
		Dada una relación N:M, creamos una nueva relación llamada relación puente, en este caso FAVORITO.
		FAVORITO(id_cliente -> CLIENTE, id_rest -> RESTAURANTE, fecha)
		PK es {id_cliente, id_rest} porque un cliente sólo puede marcar una vez cada restaurante.
		Restricción general / semántica / regla de negocio y por tanto no se puede expresar con PK y FK.

2- Álgebra relacional

1) $$\pi_{ciudad}(RESTAURANTE)$$
{(Cáceres), (Badajoz), (Mérida)} esquema: (nombre) card. 3

	2)


	3)
