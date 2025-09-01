---
materia: "{{MATERIA}}"
tipo: "nota-clase"
fecha: "{{FECHA}}"
semana: "{{SEMANA}}"
tema: "{{TEMA}}"
docente: "{{DOCENTE}}"
tags: [nota-clase, {{MATERIA}}, semana-{{SEMANA}}]
estado:
  revisada: false
  completada: false
  tiempo_estudio: 0
  conceptos_clave: []
  dudas_pendientes: []
  tareas_relacionadas: []
---

```button
name 🏠 Volver a Materia
type link
action [[{{MATERIA}}]]
color blue
```

```button
name 📝 Otra Nota de Clase
type command
action Templater: Create new note from template
params: "Template-Nota-Clase", {{MATERIA}}, {{FECHA}}
color green
```

# Nota de Clase - {{MATERIA}}

## 📅 **Información de la Clase**

- **Fecha**: {{FECHA}}
- **Semana**: {{SEMANA}}
- **Tema Principal**: {{TEMA}}
- **Docente**: {{DOCENTE}}
- **Duración**: [Duración de la clase]
- **Modalidad**: [Presencial/Virtual/Híbrida]

---

## 🎯 **Objetivos de la Sesión**

### 📋 Objetivos de Aprendizaje
- [ ]
- [ ]
- [ ]
- [ ]

### 🔍 Puntos Clave a Cubrir
- [ ]
- [ ]
- [ ]
- [ ]

---

## 📝 **Contenido de la Clase**

### 📖 Temas Desarrollados

#### 1. [Tema 1]
**Conceptos Principales:**
- 
- 
- 

**Definiciones:**
- 
- 
- 

**Ejemplos:**
- 
- 
- 

#### 2. [Tema 2]
**Conceptos Principales:**
- 
- 
- 

**Definiciones:**
- 
- 
- 

**Ejemplos:**
- 
- 
- 

#### 3. [Tema 3]
**Conceptos Principales:**
- 
- 
- 

**Definiciones:**
- 
- 
- 

**Ejemplos:**
- 
- 
- 

---

## 💡 **Ideas y Conceptos Importantes**

### 🧠 Conceptos Clave
```dataview
TABLE WITHOUT ID
  concepto AS "Concepto",
  definicion AS "Definición",
  ejemplo AS "Ejemplo",
  importancia AS "Importancia"
FROM [[{{MATERIA}}]]
WHERE contains(file.name, "conceptos_clave")
```

### 🔗 Relaciones con Otros Temas
- **Conexión con [tema anterior]**: [Describir relación]
- **Conexión con [tema paralelo]**: [Describir relación]
- **Conexión con [tema futuro]**: [Describir relación]
- **Aplicación práctica**: [Cómo se aplica esto]

---

## 📊 **Ejemplos y Ejercicios**

### 💻 Ejemplos Desarrollados en Clase
#### Ejemplo 1: [Título del ejemplo]
**Problema:**
```
[Código o descripción del problema]
```

**Solución:**
```
[Código o descripción de la solución]
```

**Explicación:**
[Explicación detallada del ejemplo]

#### Ejemplo 2: [Título del ejemplo]
**Problema:**
```
[Código o descripción del problema]
```

**Solución:**
```
[Código o descripción de la solución]
```

**Explicación:**
[Explicación detallada del ejemplo]

### 📝 Ejercicios Propuestos
1. **[Ejercicio 1]**
   - **Dificultad**: [Fácil/Medio/Difícil]
   - **Tiempo estimado**: [minutos]
   - **Conceptos aplicados**: [Lista de conceptos]

2. **[Ejercicio 2]**
   - **Dificultad**: [Fácil/Medio/Difícil]
   - **Tiempo estimado**: [minutos]
   - **Conceptos aplicados**: [Lista de conceptos]

3. **[Ejercicio 3]**
   - **Dificultad**: [Fácil/Medio/Difícil]
   - **Tiempo estimado**: [minutos]
   - **Conceptos aplicados**: [Lista de conceptos]

---

## ❓ **Dudas y Preguntas**

### 🤔 Dudas Surgidas Durante la Clase
- [Duda 1] - [Estado: pendiente/resuelta]
- [Duda 2] - [Estado: pendiente/resuelta]
- [Duda 3] - [Estado: pendiente/resuelta]

### 📝 Preguntas para Investigar
- [Pregunta 1] - [Prioridad: alta/media/baja]
- [Pregunta 2] - [Prioridad: alta/media/baja]
- [Pregunta 3] - [Prioridad: alta/media/baja]

### 🔍 Fuentes para Consultar
- [Libro/Artículo/Recurso 1]
- [Libro/Artículo/Recurso 2]
- [Libro/Artículo/Recurso 3]

---

## 📋 **Tareas y Entregas**

### 📅 Tareas Asignadas
```dataview
TABLE WITHOUT ID
  tarea AS "Tarea",
  fecha_entrega AS "Fecha de Entrega",
  prioridad AS "Prioridad",
  estado AS "Estado"
FROM [[{{MATERIA}}]]
WHERE contains(file.name, "tareas_relacionadas")
```

### 🎯 Próximos Pasos
- [ ] Revisar apuntes de la clase
- [ ] Completar ejercicios propuestos
- [ ] Investigar dudas pendientes
- [ ] Preparar material para próxima clase
- [ ] [Otra acción relevante]

---

## 🔗 **Conexiones con Otras Materias**

### 📚 Relaciones Interdisciplinarias
- **[[Materia Relacionada 1]]**: [Explicar conexión]
- **[[Materia Relacionada 2]]**: [Explicar conexión]
- **[[Materia Relacionada 3]]**: [Explicar conexión]

### 🔄 Aplicaciones Prácticas
- **Proyecto actual**: [Cómo aplicar esto en proyectos]
- **Trabajo futuro**: [Relevancia para carrera profesional]
- **Investigación**: [Posibles líneas de investigación]

---

## 📈 **Autoevaluación y Reflexión**

### 🎯 Nivel de Comprensión
- **Conceptos básicos**: [1-5] donde 5 es excelente
- **Aplicaciones prácticas**: [1-5] donde 5 es excelente
- **Relaciones con otros temas**: [1-5] donde 5 es excelente
- **Capacidad para explicar**: [1-5] donde 5 es excelente

### 💭 Reflexiones Personales
**Lo que aprendí hoy:**
[Reflexión sobre los aprendizajes principales]

**Lo que necesito reforzar:**
[Áreas que necesitan más estudio o práctica]

**Ideas para aplicar esto:**
[Cómo pueden aplicarse estos conocimientos]

---

## 📎 **Recursos Adicionales**

### 📚 Material Complementario
- **Diapositivas**: [Enlace a presentaciones]
- **Videos**: [Enlaces a videos relevantes]
- **Artículos**: [Enlaces a artículos de interés]
- **Documentación**: [Enlaces a documentación oficial]

### 💻 Código y Archivos
```python
# Ejemplo de código relacionado
[código de ejemplo]
```

### 🎨 Diagramas y Esquemas
```button
name 🎨 Crear Diagrama
type link
action [[Universidad/Recursos/Herramientas/Excalidraw]]
color purple
```

---

## 🔄 **Acciones Rápidas**

```button
name ✅ Marcar como Revisada
type command
action obsidian: search
color green
```

```button
name 📝 Añadir Tarea
type command
action obsidian: new-note
color orange
```

```button
name 🔍 Buscar Conceptos Relacionados
type command
action obsidian: search
action params query:{{TEMA}}
color yellow
```

```button
name 📊 Ver Progreso de Materia
type link
action [[{{MATERIA}}]]
color blue
```

---

## 📝 **Notas Adicionales**

### 🎯 Puntos para Recordar
- [Punto importante 1]
- [Punto importante 2]
- [Punto importante 3]

### 💡 Ideas para Proyectos
- [Idea de proyecto 1]
- [Idea de proyecto 2]
- [Idea de proyecto 3]

### 🤝 Colaboración y Estudio en Grupo
- **Compañeros de estudio**: [Nombres]
- **Temas para discutir**: [Lista de temas]
- **Fechas de reunión**: [Fechas propuestas]

---

*Nota creada: {{date:YYYY-MM-DD HH:mm}}*
*Última actualización: {{date:YYYY-MM-DD HH:mm}}*