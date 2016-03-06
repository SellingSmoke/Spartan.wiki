# 1 Entidades - (EL QUÉ)

* `Usuario`
   * `Alumno`
   * `Entrenador` 
* `Ejercicio`
* `Dieta`
* `Publicación`
* `Comentario`

# 2 Funcionalidades - (EL PORQUÉ)

### 2.1 Mensajes Entrenador-Alumno

Contendrán texto plano, supondrá una rápida comunicación entre ambos y deben ser notificados con la mayor brevedad posible (al cargar otro modulo, se harán consultas con AJAX para recuperarlos en segundo plano.

Será bi-direccional e igual para ambos tipos de usuarios.

### 2.2 Ejercicios

Recurso que a su vez tendrá otros recursos:

#### GENERACIÓN DE RECURSO 
- El `Alumno` solicitará un `Ejercicio`, rellenará un breve formulario genérico que incluye selecciones, checkbox y texto plano. Esto generará el recurso `Ejercicio` y dentro de él, la petición. El objetivo es dar todos los datos posibles para que el entrenador elija el `Ejercicio` mas adecuado.

- El `Entrenador` recibirá dicha petición y añadirá los `Ejercicios` que vea convenientes (tablas, checkboxes, area de texto para indicaciones adicionales, etc).

**NOTA:** El entrenador podrá eliminar dicho recurso si ve que no es consistente (OPCIONAL)

#### CONSUMICIÓN DE RECURSO
- El `Alumno` recibirá el `Ejercicio` y podrá interactuar con él (leyéndolo, añadiendo un comentario, rellenando ciertos campos, checkeando actividades completadas, introduciendo tiempos o número de repeticiones, etc).
- El `Entrenador` podrá hacer un seguimiento de este recurso y de los datos que añada el alumno. 

**NOTA:** Ambos `Usuarios`, por lo tanto, tendrán numerosos recursos `Ejercicio`, que en el caso del usuario serán los suyos propios, mientras que en el entrenador tendrá los de varios alumnos. El recurso es el mismo en cada lado de la relación, lo que cambia es la interacción permitida con el mismo.

### ESQUEMA

- **META:** Objetivo que quieres alcanzar
- **RECURSOS:** Medio para alcanzar esa meta
- **FEEDBACK:**:Interacción con esos recursos (Rellenar campos, valida, etc)

### 2.3 Dietas
Recurso que puede estar asignado a un ejercicio (pero no depende de él).
**NOTA IMPORTANTE:** A primera vista va a resultar un recurso muy parecido a `Ejercicio`, pero al ser un formato muy concreto es importante que se tome como una entidad independiente.

#### GENERACIÓN DE RECURSO 
- El `Alumno` solicitará una `Dieta` a partir de un formulario
- El `Entrenador` recibirá dicha petición y generará una `Dietas` concreta para el alumno.

#### CONSUMICIÓN DE RECURSO
- El `Alumno` recibirá la `Dietas`, podrá verla y añadir algún comentario.
- El `Entrenador` podrá hacer un seguimiento de este recurso y de los comentarios del alumno. En función de esos comentarios podrá hacer cambios en dicha `Dietas`, los cuales serán notificados al alumno.

### 2.4 Noticias/Publicaciones (OPCIONAL)
Recurso que consistirá en un POST en el cual el `Entrenador` podrá publicar noticias (Eventos deportivos, competiciones, comunicados), los cuales, al contrario que los mensajes, aparecerán en un tablón que tendrán todos los `Alumnos` de ese `Entrenador`.

# 3 Implementación - (EL CÓMO)

### 3.1 Mensajes 

- **Modelo** -> `Mensaje`
- **Estructura de datos** -> Registro simple (atributos planos)
- **Relación con entidades** -> 1 `Usuario` tiene M `Mensajes` enviados y N `Mensajes` recibidos. Contiene el ID del `Usuario` emisor y del receptor.
- **Vista** -> (POR CONCRETAR)

### 3.2 Ejercicios

- **Modelo** -> `Ejercicio`
- **Estructura de datos** -> Registro complejo (otros objetos como atributos: listas de comentarios, imagenes, etc)
- **Relación con entidades** -> 1 `Alumno` tiene M ejercicios y 1 `Entrenador` tiene N `Ejercicios` (los cuales pueden ser de distintos `Alumnos` suyos). Un `Ejercicio` tendrá 1 ó 0 `Dietas`.
- **Vista** -> (POR CONCRETAR)

### 3.3 Dietas

- **Modelo** -> `Dietas`
- **Estructura de datos** -> Registro complejo (una matriz dias/horas, titulo, indicaciones como texto, etc).
- **Relación con entidades** -> 1 `Alumno` tiene M `Dietas` y 1 `Entrenador` tiene N `Dietas` (los cuales pueden ser de distintos `Alumnos` suyos). Una `Dietas` tendrá 1 ó 0 ejercicios.
- **Vista** -> (POR CONCRETAR)

### 3.4 Noticias/Publicaciones (OPCIONAL)

- **Modelo** -> `Publicación`
- **Estructura de datos** -> Registro simple (título, autor, fecha, contenido)
- **Relación con entidades** -> 1 `Entrenador` tiene M publicaciones
- **Vista** -> (POR CONCRETAR)

### 3.5 Alumno-Entrenador

- **Modelo** -> `Usuario`
- **Estructura de datos** -> Registro simple (nombre, peso, edad, tipo de usuario ..) Estos campos serán necesarios en función de que tipo de usuario seas. Lo ideal es implementar una herencia.
- **Relación con entidades** -> 1 `Entrenador` tendrá N `Alumnos` y 1 `Alumno` tendrá 1 `Entrenador` (esto es discutible)
- **Vista** -> Vista de perfil de `Usuario` básico con sus datos.

### 3.6 Comentarios

- **Modelo** -> `Comentario`
- **Estructura de datos** -> Registro simple (contenido, ID de que comenta)
- **Relación con entidades** -> Un `Ejercicio`, una `Dieta` o una `Publicación` tendrán N `Comentarios`. Esto se gestionará en la base de datos con una tabla intermedia entre ambas entidades (discutir con Enrique, podría hacerse con tres tablas de relaciones, una por entidad - IDEA FELIZ UTÓPICA QUE FUNCIONA EL RAILS)
- **Vista** -> Junto a la entidad en cuestión.