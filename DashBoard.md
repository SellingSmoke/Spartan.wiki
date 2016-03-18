# DashBoard

## META
- id: NUM
- tipo: NUM (1 - Adelgazar X Kg, 2 - Ganar X Kg, 3 - Correr X Km en Y minutos, 4 - Levantar X peso en Y modalidad)
- campoMeta1: NUM (Parametro X)
- campoMeta2: NUM (Parametro Y)
- tareas: ARRAY

#### EJEMPLO META

 ``{"id": 3, ``

  ``"tipo": 3,``

  ``"campoMeta1": 30, ``

  ``"campoMeta2": 120, ``

  ``"tareas": []}``

## TAREA
- id: NUM
- nombre: STRING
- alumno: STRING 
- descripcion: TEXT
- tipo: NUM (1 para anaeróbicas, 2 para aeróbicas)
- completado: BOOLEAN
- objetivo1: NUM (Repeticiones/Distancia que te manda el entrenador)
- formato1: STRING   (["repeticiones", "Km", "metros"])
- resultado1: NUM (Repeticiones/Distancia que hace el alumno)
- objetivo2: NUM (Peso/ Tiempo que te fija el entrenador)
- formato2: STRING   (["Kg", "horas", "minuto"])
- resultado2: NUM (Peso/ Tiempo que cumple el alumno)
- comentarios: ARRAY 

#### EJEMPLO TAREA

 ``{"id": 1, ``

  ``"nombre": "Tarea 1",``

  ``"alumno": "Michel", ``

  ``"descripcion": "Esta tarea hay que hacera asi", ``
  ``"tipo":1, ``

  ``"objetivo1": 15, "formato1": "repeticiones", "resultado1": 10, ``

  ``"objetivo2": 40, "formato2": "kg", "resultado2": 35, ``

  ``"comentarios": []}``