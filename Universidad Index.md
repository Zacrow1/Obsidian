---
breadcrumbs: "[[Home]] > [[Universidad]]"
tags: universidad/index
cssclass: dashboard
---

```button
name 🏠 Volver al Inicio
type link
action [[HOME]]
color blue
```

```button
name 🆕 Nueva Materia
type command
action Templater: Create new note from template
params: "Template-Materia2", {{Nombre}}, {{Fecha}}
color green
```

# 🏛️ Sistema Universitario Integral

## 📊 Panel de Control Global

### 🎯 Progreso General por Año
```dataview
TABLE WITHOUT ID
  choice(contains(tags, "#primer-año"), "📚 Primer Año", "🎓 Segundo Año") AS Año,
  choice(estado.completado >= 90, "✅ Excelente", choice(estado.completado >= 70, "⏳ Bueno", choice(estado.completado >= 50, "🔄 Regular", "🛑 Necesita Atención"))) AS Estado,
  round(estado.completado) + "%" AS "Progreso Total",
  estado.ultima_actividad AS "Última Actividad"
FROM "Universidad/Materias"
WHERE contains(tags, "#materia") OR contains(tags, "#primer-año") OR contains(tags, "#segundo-año")
GROUP BY choice(contains(tags, "#primer-año"), "Primer Año", "Segundo Año")
SORT estado.ultima_actividad DESC
```

### 📈 Actividad Reciente
```dataview
TABLE WITHOUT ID
  file.link AS "Materia/Nota",
  file.mtime AS "Modificado",
  choice(contains(tags, "#primer-año"), "1er Año", choice(contains(tags, "#segundo-año"), "2do Año", "General")) AS "Categoría"
FROM "Universidad/Materias"
WHERE file.mtime >= date(today) - dur(7 days)
SORT file.mtime DESC
LIMIT 8
```

---

## 🎯 Acceso Rápido a Recursos

```button
name 📚 Glosario General
type link
action [[Universidad/Recursos/Glosarios/Diccionario Glosario Index]]
color blue
```

```button
name 🧠 Técnicas de Estudio
type link
action [[Universidad/Recursos/Técnicas de Estudio/0.1 Tecnicas de estudio]]
color purple
```

```button
name 📊 Panel de Progreso
type link
action [[Universidad/Progreso]]
color orange
```

```button
name 🛠️ Herramientas
type link
action [[Universidad/Recursos/Herramientas]]
color green
```

---

## 📚 Plan de Estudios Estructurado

### 🎓 Primer Año - Fundamentos
#### 📖 Módulo 1: Introducción a la Computación
```dataview
TABLE WITHOUT ID
  file.link AS Materia,
  choice(estado.completado >= 90, "✅", choice(estado.completado >= 50, "⏳", "🛑")) AS Estado,
  round(estado.completado) + "%" AS Progreso
FROM "Universidad/Materias/Primer Año/Modulo 1"
WHERE contains(tags, "#materia") OR contains(tags, "#primer-año")
SORT file.name ASC
```

#### 📖 Módulo 2: Matemáticas y Bases de Datos
```dataview
TABLE WITHOUT ID
  file.link AS Materia,
  choice(estado.completado >= 90, "✅", choice(estado.completado >= 50, "⏳", "🛑")) AS Estado,
  round(estado.completado) + "%" AS Progreso
FROM "Universidad/Materias/Primer Año/Modulo 2"
WHERE contains(tags, "#materia") OR contains(tags, "#primer-año")
SORT file.name ASC
```

#### 📖 Módulo 3: Sistemas y Comunicación
```dataview
TABLE WITHOUT ID
  file.link AS Materia,
  choice(estado.completado >= 90, "✅", choice(estado.completado >= 50, "⏳", "🛑")) AS Estado,
  round(estado.completado) + "%" AS Progreso
FROM "Universidad/Materias/Primer Año/Modulo 3"
WHERE contains(tags, "#materia") OR contains(tags, "#primer-año")
SORT file.name ASC
```

#### 📖 Módulo 4: Programación Avanzada y Álgebra
```dataview
TABLE WITHOUT ID
  file.link AS Materia,
  choice(estado.completado >= 90, "✅", choice(estado.completado >= 50, "⏳", "🛑")) AS Estado,
  round(estado.completado) + "%" AS Progreso
FROM "Universidad/Materias/Primer Año/Modulo 4"
WHERE contains(tags, "#materia") OR contains(tags, "#primer-año")
SORT file.name ASC
```

#### 📖 Módulo 5: Bases de Datos Avanzadas
```dataview
TABLE WITHOUT ID
  file.link AS Materia,
  choice(estado.completado >= 90, "✅", choice(estado.completado >= 50, "⏳", "🛑")) AS Estado,
  round(estado.completado) + "%" AS Progreso
FROM "Universidad/Materias/Primer Año/Modulo 5"
WHERE contains(tags, "#materia") OR contains(tags, "#primer-año")
SORT file.name ASC
```

#### 📖 Módulo 6: Desarrollo de Software y Comunicación
```dataview
TABLE WITHOUT ID
  file.link AS Materia,
  choice(estado.completado >= 90, "✅", choice(estado.completado >= 50, "⏳", "🛑")) AS Estado,
  round(estado.completado) + "%" AS Progreso
FROM "Universidad/Materias/Primer Año/Modulo 6"
WHERE contains(tags, "#materia") OR contains(tags, "#primer-año")
SORT file.name ASC
```

---

### 🎓 Segundo Año - Especialización
#### 📖 Módulo 1: Ingeniería de Software y Matemáticas
```dataview
TABLE WITHOUT ID
  file.link AS Materia,
  choice(estado.completado >= 90, "✅", choice(estado.completado >= 50, "⏳", "🛑")) AS Estado,
  round(estado.completado) + "%" AS Progreso
FROM "Universidad/Materias/Segundo Año/Modulo 1"
WHERE contains(tags, "#materia") OR contains(tags, "#segundo-año")
SORT file.name ASC
```

#### 📖 Módulo 2: Redes y Desarrollo Avanzado
```dataview
TABLE WITHOUT ID
  file.link AS Materia,
  choice(estado.completado >= 90, "✅", choice(estado.completado >= 50, "⏳", "🛑")) AS Estado,
  round(estado.completado) + "%" AS Progreso
FROM "Universidad/Materias/Segundo Año/Modulo 2"
WHERE contains(tags, "#materia") OR contains(tags, "#segundo-año")
SORT file.name ASC
```

#### 📖 Módulos 3-6: Próximos Trimestres
*Los módulos restantes se irán habilitando conforme avances en el plan de estudios*

---

## 🎯 Metas y Objetivos

### 📅 Objetivos a Corto Plazo (Este Mes)
- [ ] Completar todas las lecturas pendientes del módulo actual
- [ ] Actualizar los glosarios de las materias en progreso
- [ ] Revisar y organizar apuntes de las últimas 2 semanas

### 📈 Objetivos a Mediano Plazo (Este Trimestre)
- [ ] Alcanzar 80% de progreso en todas las materias del módulo actual
- [ ] Establecer conexiones entre materias relacionadas
- [ ] Preparar material de repaso para evaluaciones

### 🏆 Objetivos a Largo Plazo (Este Año)
- [ ] Completar satisfactoriamente todos los módulos del año
- [ ] Desarrollar un sistema de estudio personalizado efectivo
- [ ] Crear material de referencia para futuras revisiones

---

## 🔗 Enlaces de Referencia Rápida

### 📚 Recursos Académicos
- [[Universidad/Recursos/Técnicas de Estudio|Técnicas de Estudio]]
- [[Universidad/Recursos/Glosarios|Glosarios por Materia]]
- [[Universidad/Recursos/Curso de admision|Material de Admisión]]

### 🛠️ Herramientas y Plantillas
- [[Universidad/Plantillas/Z Templates|Plantillas de Notas]]
- [[Universidad/Recursos/Herramientas/Excalidraw|Diagramas y Dibujos]]
- [[Universidad/Recursos/Personal|Área Personal]]

### 📊 Seguimiento y Análisis
- [[Universidad/Progreso|Panel de Progreso Detallado]]
- [[Notas momentáneas|Anotaciones Rápidas]]
- [[Universidad Index|Volver a este índice]]

---

*Última actualización: {{date:YYYY-MM-DD HH:mm}}*
