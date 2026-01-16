## Tecnicas de pruebas de software:
- Las técnicas de prueba de software lo ayudan a diseñar mejores casos de prueba. Dado que no es posible realizar pruebas exhaustivas.

# 1 Analisis de valor Limite (Boundary)
- Condicion de entrada 1 - 10  
Pruebas:
0,1,2 y 9,10,11 




# 2 Partición de clases de equivalencia
- Condicion de entrada: 1 a 10 y 20 a 30
Pruebas:
--- a 0 (no válido) 
1 a 10 (válido) 
11 a 19 (no válido) 
20 a 30 (válido) 
31 a --- (no válido)

Seleccion de valores: -2, 3, 15, 25, 45




# 3 Pruebas basadas en tablas de decisiones
- Condicion de entrada: 
Tipo de usuario (Estudiante, profesor, miembro publico)
Tipo de libro (ficcion, no ficcion, referencia)
Estado del libro (disponible, prestado)

Tipo de Usuario	Tipo de Libro	        Estado del Libro	Acción Esperada
Estudiante	    Ficción	                Disponible	        Permitir Préstamo
Estudiante	    Ficción	                Prestado	        Denegar Préstamo
Estudiante	    No Ficción	            Disponible	        Permitir Préstamo
Estudiante	    No Ficción	            Prestado	        Denegar Préstamo
Estudiante	    Referencia	            Disponible	        Denegar Préstamo
Profesor	    Ficción	                Disponible	        Permitir Préstamo
Profesor	    Ficción	                Prestado	        Denegar Préstamo
Profesor	    No Ficción	            Disponible	        Permitir Préstamo
Profesor	    No Ficción	            Prestado	        Denegar Préstamo
Profesor	    Referencia	            Disponible	        Permitir Préstamo
Miembro Público	Ficción	                Disponible	        Permitir Préstamo
Miembro Público	Ficción	                Prestado	        Denegar Préstamo
Miembro Público	No Ficción	            Disponible	        Permitir Préstamo
Miembro Público	No Ficción	            Prestado	        Denegar Préstamo
Miembro Público	Referencia	            Disponible	        Denegar Préstamo

# 4 Transición de estado
- Cuando los cambios en las condiciones de entrada cambian el estado de la aplicacion.
Inicio se sesion:
Estado Inicial (AUT Desconectada)
Transición de Estado - Intento de Inicio de Sesión Exitoso
Transición de Estado - Intento de Inicio de Sesión Fallido
Transición de Estado - Cuenta bloqueda



# 5 Error al adivinar
- Se basa en la experiencia de los analistas y se basa en adivinar donde podria estar el error. 

