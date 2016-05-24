**GENERAL:**

- [x] Modificar y mover el readme.md
- [x] Duplicar los datos del estático a Spring

**ALUMNO:**

- [x] Petición POST para crear una nueva META (Tras el formulario de meta, esta meta se le asignara como META actual)
- [x] Petición DELETE para borrar la META actual
- [x] Petición PUT para modificar una tarea

**ENTRENADOR:**

- [x] Petición GET para obtener todos los alumnos de un profesor
- [ ] Petición POST para asignar una nueva TAREA
- [x] Petición PUT para modificar una TAREA
- [ ] Petición POST y PUT para la DIETA

**COMÚN:**

- [x] Petición POST para crear un nuevo COMENTARIO
- [ ] Petición PUT para modificar la contraseña (Mirar como estan formulados los get/set con @JSONProperty)
- [ ] Petición PUT para modificar el correo

**NOTA:** Un alumno tiene una META y una lista de METAS (las completadas o canceladas). La meta individual sera la actual, la única meta con "active" a true.