---
materia: "{{NOMBRE_MATERIA}}"
codigo: "{{CODIGO}}"
docente: "{{PROFESOR}}"
año: "{{AÑO}}"
modulo: "{{MODULO}}"
tags: [materia, {{AÑO}}, modulo-{{MODULO}}]
estado:
  completado: 0%
  ultima_actividad:
    "{ DATE:YYYY-MM-DD }":
  evaluaciones:
    foro: 0%
    tarea: 0%
    laboratorio: 0%
    proyecto: 0%
    examen_parcial: 0%
    examen_final: 0%
  proxima_entrega:
  horas_estudio: 0
  sesiones_estudio: 0
---

```button
name 🏠 Volver al Índice
type command
action Obsidian: Open file
action params Universidad Index.md
color blue
```

```button
name 📊 Actualizar Progreso
type command
action obsidian: search
color green
```

# {{NOMBRE_MATERIA}}

## 📊 **Panel de Control**

### 🎯 Estado General
```dataview
TABLE WITHOUT ID
  choice(estado.completado >= 90, "✅ Excelente", choice(estado.completado >= 70, "⏳ Bueno", choice(estado.completado >= 50, "🔄 Regular", "🛑 Necesita Atención"))) AS Estado,
  round(estado.completado) + "%" AS "Progreso Total",
  estado.horas_estudio + " horas" AS "Tiempo de Estudio",
  estado.sesiones_estudio + " sesiones" AS "Sesiones"
FROM [[{{NOMBRE_MATERIA}}]]
```

### 📈 Desglose de Evaluaciones
```dataview
TABLE WITHOUT ID
  "📝 Foro" AS Foro,
  "📋 Tarea" AS Tarea,
  "🧪 Laboratorio" AS Lab,
  "🚀 Proyecto" AS Proyecto,
  "📝 Parcial" AS Parcial,
  "🎯 Final" AS Final
FROM [[{{NOMBRE_MATERIA}}]]
WHERE contains(file.folder, this.file.folder)
```

---

## 🗓️ **Plan de Estudio**

### 📅 Cronograma del Módulo
```dataview
TABLE WITHOUT ID
  file.link AS Semana,
  choice(contains(estado.completado, 100), "✅ Completo", choice(contains(estado.completado, 0), "🔄 Pendiente", "⏳ En Progreso")) AS Estado,
  estado.temas AS "Temas Cubiertos",
  estado.entregas AS "Entregas"
FROM [[{{NOMBRE_MATERIA}}]]
WHERE contains(file.name, "Semana") AND contains(file.folder, this.file.folder)
SORT file.name ASC
```

### 🎯 Objetivos de Aprendizaje
- [ ] Comprender los conceptos fundamentales de {{NOMBRE_MATERIA}}
- [ ] Aplicar los conocimientos en proyectos prácticos
- [ ] Desarrollar habilidades de [habilidad específica]
- [ ] Conectar con otras materias relacionadas
- [ ] Prepararse para evaluaciones y proyectos

---

## 📚 **Contenido del Módulo**

### 🔍 Temas Principales
<%*
const temas = [
  "Introducción y conceptos básicos",
  "Fundamentos teóricos",
  "Aplicaciones prácticas",
  "Casos de estudio",
  "Proyectos integradores",
  "Evaluación final"
];

for(let i = 0; i < temas.length; i++) {
  tR += `#### ${i + 1}. ${temas[i]}\n`;
  tR += `- **Estado**: 🔄 Pendiente\n`;
  tR += `- **Recursos**: [Añadir recursos]\n`;
  tR += `- **Ejercicios**: [Añadir ejercicios]\n`;
  tR += `- **Conexiones**: [Materias relacionadas]\n\n`;
}
%>

### 📝 Notas por Clase
```button
name Nueva Nota de Clase
type command
action Templater: Create new note from template
params: "Template-Nota-Clase", {{NOMBRE_MATERIA}}, {{FECHA}}
color blue
```

---

## 🔗 **Conexiones Interdisciplinarias**

### 📚 Relación con Otras Materias
```dataview
TABLE WITHOUT ID
  choice(contains(tags, "#primer-año"), "📚 Primer Año", "🎓 Segundo Año") AS Año,
  file.link AS Materia,
  "Relación: [describir conexión]" AS Conexión
FROM "Universidad/Materias"
WHERE file.link != [[{{NOMBRE_MATERIA}}]] AND (contains(tags, "#primer-año") OR contains(tags, "#segundo-año"))
SORT file.name ASC
LIMIT 6
```

### 🔄 Secuencias de Aprendizaje
1. **Prerrequisitos**: [Materias necesarias antes de esta]
2. **Concurrentes**: [Materias que se pueden tomar simultáneamente]
3. **Subsecuentes**: [Materias que requieren esta como prerrequisito]

---

## 🛠️ **Recursos y Materiales**

### 📖 Bibliografía y Referencias
- **Libro Principal**: [Título, Autor, Año]
- **Referencias Secundarias**: [Títulos y autores]
- **Documentación Oficial**: [Enlaces a documentación]
- **Recursos Online**: [Cursos, tutoriales, videos]

### 💻 Herramientas y Software
- **IDE/Editor**: [Recomendaciones]
- **Herramientas Específicas**: [Software necesario]
- **Plataformas Online**: [Sitios web útiles]
- **Simuladores**: [Herramientas de simulación]

### 📁 Archivos y Materiales
- **Diapositivas**: [Enlace a presentaciones]
- **Ejercicios**: [Enlace a ejercicios]
- **Proyectos**: [Enlace a proyectos]
- **Guías**: [Enlace a guías de estudio]

---

## 📊 **Seguimiento y Evaluación**

### 📈 Métricas de Progreso
- **Horas de estudio semanales**: [Meta]
- **Sesiones completadas**: [Contador]
- **Ejercicios resueltos**: [Contador]
- **Proyectos completados**: [Contador]

### 🎯 Indicadores de Éxito
- [ ] Comprensión de conceptos fundamentales
- [ ] Capacidad para resolver problemas
- [ ] Calidad de proyectos entregados
- [ ] Participación en foros y discusiones
- [ ] Resultados en evaluaciones

---

## 💡 **Estrategias de Estudio**

### 🧠 Técnicas Recomendadas
1. **Mapas conceptuales**: Para visualizar relaciones entre conceptos
2. **Ejercicios prácticos**: Aplicar la teoría en problemas reales
3. **Estudio en grupo**: Discutir conceptos con compañeros
4. **Enseñanza a otros**: Explicar conceptos para reforzar aprendizaje
5. **Revisión espaciada**: Repasar regularmente los contenidos

### 📅 Plan de Estudio Semanal
- **Lunes**: [Tema/actividad]
- **Martes**: [Tema/actividad]
- **Miércoles**: [Tema/actividad]
- **Jueves**: [Tema/actividad]
- **Viernes**: [Revisión y práctica]
- **Fin de semana**: [Proyectos y refuerzo]

---

## 🔄 **Acciones Rápidas**

```button
name 📝 Nueva Semana
type command
action QuickAdd: Capturar Semana
color blue
```

```button
name 📊 Actualizar Progreso
type command
action obsidian: search
color green
```

```button
name 🔍 Buscar en Materia
type command
action obsidian: search
action params query:{{NOMBRE_MATERIA}}
color yellow
```

```button
name 📚 Ver Recursos
type link
action [[Universidad/Recursos]]
color purple
```

---

## 📝 **Notas y Observaciones**

### 🎯 Puntos Clave
- [Punto importante 1]
- [Punto importante 2]
- [Punto importante 3]

### ❓ Dudas y Preguntas
- [Duda o pregunta 1]
- [Duda o pregunta 2]
- [Duda o pregunta 3]

### 💡 Ideas y Reflexiones
- [Idea o reflexión 1]
- [Idea o reflexión 2]
- [Idea o reflexión 3]

---

*Última actualización: {{date:YYYY-MM-DD HH:mm}}*
*Creado: {{date:YYYY-MM-DD HH:mm}}*
