1.- en src/config/db.ts password le faltaba una "s".
2.- en los controllers de profesores al crear profesor el nombre para llamar a la funcion es crarProfesor
3-. en calificaciones controller la fila 67, al final le faltaba el contador inicie en 0
4.- en model cursos la linea 10 al hacer get estaba la llamada a la tabla curso y es cursos
5.- en controllers cursos, al buscar un curso por su id, en el if(curso), deberia de ser if(!curso) recien darnos el error
6.- en models cursos en la funcion delete falto pasar a la base de datos el WHERE id = $1
7.- en models calificaciones el orden de envio de datos para crear una calificacion estaba mal en profesor_id y estudiante_id.
8.- en models calificaciones en actualizar calificacion la variable nota estaba con || y no mostraba opcional.
9.- en models estudiantes estaban ordenados por la edad, y no por el comando que mandaba el order by id.
10.-en models estudiantes al llamar un estudiante por id desde la base de datos lo llamaba por un di y no por un id.
11.-en controllers estudiantes en put estaba llamando al body.curso_id y no al params.id
12.-en controllers profesores el delete esta mal
13.-en middlewares validate al tener en !resultado.success el error es con issues al final
14.-en models profesores el comando a enviar a la db faltaba el atributo telefono y una posicion mas "$3"
15.-en schemas calificaciones la maxima nota era de 99, y es de 100
