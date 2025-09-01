---
breadcrumbs: "[[Home]] > [[Universidad Index]] > [[Primer Año]]"
tags: universidad/primer-año
cssclass: dashboard
---

```button
name 🏠 Volver al Índice
type link
action [[Universidad Index]]
color blue
```

```button
name 📊 Ver Progreso
type link
action [[Universidad/Progreso]]
color green
```

# 🎓 Primer Año - Fundamentos de Ingeniería

## 📈 Resumen de Progreso

### 🎯 Estado General del Año
```dataview
TABLE WITHOUT ID
  "📚 Primer Año" AS Año,
  round(avg(estado.completado)) + "%" AS "Progreso Promedio",
  length(rows) AS "Total Materias",
  choice(avg(estado.completado) >= 80, "✅ Excelente", choice(avg(estado.completado) >= 60, "⏳ Bueno", "🔄 Necesita Mejora")) AS "Estado General"
FROM "Universidad/Materias/Primer Año"
WHERE contains(tags, "#materia") OR contains(tags, "#primer-año")
```

### 📊 Progreso por Módulo
```dataview
TABLE WITHOUT ID
  choice(contains(file.folder, "Modulo 1"), "📖 Módulo 1: Introducción", 
       choice(contains(file.folder, "Modulo 2"), "📖 Módulo 2: Matemáticas y BD",
       choice(contains(file.folder, "Modulo 3"), "📖 Módulo 3: Sistemas",
       choice(contains(file.folder, "Modulo 4"), "📖 Módulo 4: Programación Avanzada",
       choice(contains(file.folder, "Modulo 5"), "📖 Módulo 5: BD Avanzadas",
       "📖 Módulo 6: Desarrollo"))))) AS Módulo,
  round(avg(estado.completado)) + "%" AS "Progreso",
  length(rows) AS "Materias",
  choice(avg(estado.completado) >= 80, "✅", choice(avg(estado.completado) >= 60, "⏳", "🔄")) AS "Estado"
FROM "Universidad/Materias/Primer Año"
WHERE contains(tags, "#materia") OR contains(tags, "#primer-año")
GROUP BY file.folder
SORT file.folder
```

---

## 📚 Detalle por Módulos

### 📖 Módulo 1: Introducción a la Computación
*Fundamentos básicos de lógica, sistemas operativos y programación*

#### Materias del Módulo
```dataview
TABLE WITHOUT ID
  file.link AS Materia,
  choice(estado.completado >= 90, "✅ Completo", choice(estado.completado >= 50, "⏳ En Progreso", "🔄 Pendiente")) AS Estado,
  round(estado.completado) + "%" AS Progreso,
  estado.ultima_actividad AS "Última Actividad"
FROM "Universidad/Materias/Primer Año/Modulo 1"
WHERE contains(tags, "#materia") OR contains(tags, "#primer-año")
SORT estado.completado DESC
```

#### Objetivos del Módulo
- [ ] Comprender los fundamentos de lógica proposicional
- [ ] Aprender los conceptos básicos de sistemas operativos
- [ ] Desarrollar habilidades fundamentales de programación
- [ ] Establecer bases para módulos avanzados

---

### 📖 Módulo 2: Matemáticas y Bases de Datos
*Matemáticas discretas y fundamentos de bases de datos*

#### Materias del Módulo
```dataview
TABLE WITHOUT ID
  file.link AS Materia,
  choice(estado.completado >= 90, "✅ Completo", choice(estado.completado >= 50, "⏳ En Progreso", "🔄 Pendiente")) AS Estado,
  round(estado.completado) + "%" AS Progreso,
  estado.ultima_actividad AS "Última Actividad"
FROM "Universidad/Materias/Primer Año/Modulo 2"
WHERE contains(tags, "#materia") OR contains(tags, "#primer-año")
SORT estado.completado DESC
```

#### Objetivos del Módulo
- [ ] Dominar conceptos de matemáticas discretas
- [ ] Comprender el modelo relacional de bases de datos
- [ ] Aprender SQL básico y diseño de bases de datos
- [ ] Aplicar conceptos matemáticos a problemas de computación

---

### 📖 Módulo 3: Sistemas y Comunicación
*Sistemas operativos avanzados y habilidades de comunicación*

#### Materias del Módulo
```dataview
TABLE WITHOUT ID
  file.link AS Materia,
  choice(estado.completado >= 90, "✅ Completo", choice(estado.completado >= 50, "⏳ En Progreso", "🔄 Pendiente")) AS Estado,
  round(estado.completado) + "%" AS Progreso,
  estado.ultima_actividad AS "Última Actividad"
FROM "Universidad/Materias/Primer Año/Modulo 3"
WHERE contains(tags, "#materia") OR contains(tags, "#primer-año")
SORT estado.completado DESC
```

#### Objetivos del Módulo
- [ ] Profundizar en administración de sistemas operativos
- [ ] Desarrollar habilidades de comunicación técnica
- [ ] Comprender cálculo aplicado a ingeniería
- [ ] Integrar conocimientos teóricos con prácticos

---

### 📖 Módulo 4: Programación Avanzada y Álgebra
*Programación orientada a objetos y álgebra lineal*

#### Materias del Módulo
```dataview
TABLE WITHOUT ID
  file.link AS Materia,
  choice(estado.completado >= 90, "✅ Completo", choice(estado.completado >= 50, "⏳ En Progreso", "🔄 Pendiente")) AS Estado,
  round(estado.completado) + "%" AS Progreso,
  estado.ultima_actividad AS "Última Actividad"
FROM "Universidad/Materias/Primer Año/Modulo 4"
WHERE contains(tags, "#materia") OR contains(tags, "#primer-año")
SORT estado.completado DESC
```

#### Objetivos del Módulo
- [ ] Dominar programación orientada a objetos
- [ ] Comprender conceptos de álgebra lineal
- [ ] Aplicar álgebra a problemas de gráficos y computación
- [ ] Desarrollar proyectos de programación complejos

---

### 📖 Módulo 5: Bases de Datos Avanzadas
*Diseño avanzado de bases de datos y desarrollo de software*

#### Materias del Módulo
```dataview
TABLE WITHOUT ID
  file.link AS Materia,
  choice(estado.completado >= 90, "✅ Completo", choice(estado.completado >= 50, "⏳ En Progreso", "🔄 Pendiente")) AS Estado,
  round(estado.completado) + "%" AS Progreso,
  estado.ultima_actividad AS "Última Actividad"
FROM "Universidad/Materias/Primer Año/Modulo 5"
WHERE contains(tags, "#materia") OR contains(tags, "#primer-año")
SORT estado.completado DESC
```

#### Objetivos del Módulo
- [ ] Diseñar bases de datos complejas y optimizadas
- [ ] Comprender metodologías de desarrollo de software
- [ ] Aplicar patrones de diseño en proyectos reales
- [ ] Integrar bases de datos con aplicaciones

---

### 📖 Módulo 6: Desarrollo de Software y Comunicación
*Historia de la ingeniería y comunicación avanzada*

#### Materias del Módulo
```dataview
TABLE WITHOUT ID
  file.link AS Materia,
  choice(estado.completado >= 90, "✅ Completo", choice(estado.completado >= 50, "⏳ En Progreso", "🔄 Pendiente")) AS Estado,
  round(estado.completado) + "%" AS Progreso,
  estado.ultima_actividad AS "Última Actividad"
FROM "Universidad/Materias/Primer Año/Modulo 6"
WHERE contains(tags, "#materia") OR contains(tags, "#primer-año")
SORT estado.completado DESC
```

#### Objetivos del Módulo
- [ ] Conocer la evolución histórica de la ingeniería de software
- [ ] Desarrollar habilidades avanzadas de comunicación
- [ ] Comprender el contexto ético y profesional
- [ ] Prepararse para proyectos de segundo año

---

## 🎯 Metas del Primer Año

### 📅 Metas Inmediatas (Próximas 2 semanas)
- [ ] Completar lecturas pendientes del módulo actual
- [ ] Actualizar resúmenes y apuntes
- [ ] Prepararse para evaluaciones próximas

### 📈 Metas del Trimestre
- [ ] Alcanzar 75% de progreso en todas las materias
- [ ] Completar todos los proyectos prácticos
- [ ] Establecer conexiones entre materias relacionadas

### 🏆 Metas del Año
- [ ] Finalizar todos los módulos con mínimo 80% de progreso
- [ ] Desarrollar un portafolio de proyectos
- [ ] Preparar base sólida para segundo año

---

## 🔗 Recursos Relacionados

### 📚 Material de Apoyo
- [[Universidad/Recursos/Técnicas de Estudio|Técnicas de Estudio]]
- [[Universidad/Recursos/Glosarios|Glosarios por Materia]]
- [[Universidad/Plantillas/Z Templates|Plantillas de Notas]]

### 📊 Seguimiento
- [[Universidad/Progreso|Panel de Progreso General]]
- [[Universidad Index|Volver al Índice Principal]]
- [[Notas momentáneas|Anotaciones Rápidas]]

---

*Última actualización: {{date:YYYY-MM-DD HH:mm}}*