---
breadcrumbs: "[[Home]] > [[Universidad Index]] > [[Progreso]]"
tags: universidad/progreso
cssclass: dashboard
---

```button
name 🏠 Volver al Índice
type link
action [[Universidad Index]]
color blue
```

```button
name 📊 Actualizar Progreso
type command
action obsidian: search
color green
```

# 📊 Panel de Progreso Académico

## 🎯 Visión General de Progreso

### 📈 Estado Global del Sistema
```dataview
TABLE WITHOUT ID
  "🎓 Sistema Universitario" AS Sistema,
  round(avg(list(estado.completado))) + "%" AS "Progreso Global",
  length(list(file.link)) AS "Total Materias",
  choice(avg(list(estado.completado)) >= 80, "✅ Excelente", choice(avg(list(estado.completado)) >= 60, "⏳ Bueno", "🔄 Necesita Atención")) AS "Estado General"
FROM "Universidad/Materias"
WHERE contains(tags, "#materia") OR contains(tags, "#primer-año") OR contains(tags, "#segundo-año")
```

### 📊 Comparativa por Año
```dataview
TABLE WITHOUT ID
  choice(contains(tags, "#primer-año"), "📚 Primer Año", "🎓 Segundo Año") AS Año,
  round(avg(estado.completado)) + "%" AS "Progreso Promedio",
  length(rows) AS "Materias Totales",
  round(avg(list(estado.completado >= 90))) + "%" AS "Completadas",
  round(avg(list(estado.completado >= 50 AND estado.completado < 90))) + "%" AS "En Progreso",
  round(avg(list(estado.completado < 50))) + "%" AS "Pendientes"
FROM "Universidad/Materias"
WHERE contains(tags, "#materia") OR contains(tags, "#primer-año") OR contains(tags, "#segundo-año")
GROUP BY choice(contains(tags, "#primer-año"), "Primer Año", "Segundo Año")
```

---

## 📈 Análisis Detallado por Año

### 🎓 Primer Año - Análisis de Progreso
```dataview
TABLE WITHOUT ID
  file.link AS Materia,
  round(estado.completado) + "%" AS Progreso,
  choice(estado.completado >= 90, "✅ Completo", choice(estado.completado >= 50, "⏳ En Progreso", "🔄 Pendiente")) AS Estado,
  choice(contains(file.folder, "Modulo 1"), "📖 M1",
       choice(contains(file.folder, "Modulo 2"), "📖 M2",
       choice(contains(file.folder, "Modulo 3"), "📖 M3",
       choice(contains(file.folder, "Modulo 4"), "📖 M4",
       choice(contains(file.folder, "Modulo 5"), "📖 M5",
       "📖 M6"))))) AS Módulo,
  estado.ultima_actividad AS "Última Actividad"
FROM "Universidad/Materias/Primer Año"
WHERE contains(tags, "#materia") OR contains(tags, "#primer-año")
SORT estado.completado DESC
```

#### 📊 Estadísticas de Primer Año
- **Materias Completadas**: `= round(length(filter(list(estado.completado >= 90), "Universidad/Materias/Primer Año")))`
- **Promedio de Progreso**: `= round(avg(list(estado.completado), "Universidad/Materias/Primer Año"))%`
- **Materia Más Avanzada**: `[Materia con mayor progreso]`
- **Materia que Necesita Atención**: `[Materia con menor progreso]`

---

### 🎓 Segundo Año - Análisis de Progreso
```dataview
TABLE WITHOUT ID
  file.link AS Materia,
  round(estado.completado) + "%" AS Progreso,
  choice(estado.completado >= 90, "✅ Completo", choice(estado.completado >= 50, "⏳ En Progreso", "🔄 Pendiente")) AS Estado,
  choice(contains(file.folder, "Modulo 1"), "📖 M1",
       choice(contains(file.folder, "Modulo 2"), "📖 M2",
       "📖 M3+")) AS Módulo,
  estado.ultima_actividad AS "Última Actividad"
FROM "Universidad/Materias/Segundo Año"
WHERE contains(tags, "#materia") OR contains(tags, "#segundo-año")
SORT estado.completado DESC
```

#### 📊 Estadísticas de Segundo Año
- **Materias Completadas**: `= round(length(filter(list(estado.completado >= 90), "Universidad/Materias/Segundo Año")))`
- **Promedio de Progreso**: `= round(avg(list(estado.completado), "Universidad/Materias/Segundo Año"))%`
- **Materia Más Avanzada**: `[Materia con mayor progreso]`
- **Materia que Necesita Atención**: `[Materia con menor progreso]`

---

## 🎯 Metas y Objetivos

### 📅 Objetivos del Mes Actual
```dataview
TABLE WITHOUT ID
  "📅 Mes Actual" AS Periodo,
  "Alcanzar 75% en materias activas" AS Meta1,
  "Completar 2 proyectos prácticos" AS Meta2,
  "Actualizar glosarios" AS Meta3,
  "Revisar conexiones intermateria" AS Meta4
FROM "Universidad/Materias"
LIMIT 1
```

#### ✅ Checklist de Progreso Mensual
- [ ] Revisar progreso de todas las materias
- [ ] Actualizar campos de progreso en cada materia
- [ ] Identificar materias que necesitan atención adicional
- [ ] Establecer metas realistas para el próximo mes
- [ ] Documentar logros y áreas de mejora

### 📈 Objetivos del Trimestre
- **Meta de Progreso General**: Alcanzar 80% de progreso promedio
- **Meta de Proyectos**: Completar todos los proyectos prácticos programados
- **Meta de Conocimiento**: Establecer conexiones entre todas las materias del módulo
- **Meta de Hábitos**: Mantener rutina de estudio consistente

### 🏆 Objetivos del Año
- **Finalización**: Completar todos los módulos del año con mínimo 85% de progreso
- **Proyectos**: Desarrollar portafolio con proyectos significativos
- **Certificaciones**: Preparar y obtener al menos una certificación técnica
- **Red Profesional**: Establecer conexiones con profesionales del área

---

## 📊 Análisis de Tendencias

### 📈 Actividad Reciente
```dataview
TABLE WITHOUT ID
  file.link AS "Nota/Actualización",
  file.mtime AS "Fecha",
  choice(contains(tags, "#primer-año"), "📚 Primer Año", 
       choice(contains(tags, "#segundo-año"), "🎓 Segundo Año", 
       "📝 General")) AS "Categoría"
FROM "Universidad/Materias"
WHERE file.mtime >= date(today) - dur(14 days)
SORT file.mtime DESC
LIMIT 10
```

### 🔄 Patrones de Estudio
- **Horas más productivas**: [Mañana/Tarde/Noche] - basado en timestamps de actualizaciones
- **Materias más activas**: [Materias con más actualizaciones recientes]
- **Días de mayor actividad**: [Días de la semana con más actualizaciones]

---

## 🎯 Recomendaciones Personalizadas

### 📈 Áreas de Enfoque Recomendadas
```dataview
TABLE WITHOUT ID
  file.link AS "Materia a Priorizar",
  round(estado.completado) + "%" AS "Progreso Actual",
  choice(estado.completado < 30, "🔴 Urgente", choice(estado.completado < 60, "🟡 Importante", "🟢 Mantener")) AS "Prioridad",
  "Revisar fundamentos y dedicar tiempo adicional" AS "Acción Recomendada"
FROM "Universidad/Materias"
WHERE estado.completado < 70
SORT estado.completado ASC
LIMIT 5
```

### 💡 Estrategias de Mejora
1. **Para materias con bajo progreso**:
   - Revisar técnicas de estudio adecuadas
   - Buscar ayuda adicional (tutorías, compañeros)
   - Establecer metas diarias más pequeñas

2. **Para materias en progreso**:
   - Mantener ritmo constante de estudio
   - Completar proyectos prácticos
   - Conectar con otras materias relacionadas

3. **Para materias completadas**:
   - Realizar revisiones periódicas
   - Ayudar a compañeros
   - Aplicar conocimientos en proyectos avanzados

---

## 📅 Plan de Acción

### 🗓️ Próxima Semana
```dataview
TABLE WITHOUT ID
  "📅 Semana del " + date(date(today) + dur(7 days)) AS "Semana",
  "Dedicar 2 horas diarias a materias prioritarias" AS Lunes,
  "Completar proyecto práctico de [materia]" AS Martes,
  "Revisar y actualizar glosarios" AS Miércoles,
  "Establecer conexiones intermateria" AS Jueves,
  "Evaluación semanal de progreso" AS Viernes
FROM "Universidad/Materias"
LIMIT 1
```

### 📝 Acciones Inmediatas
- [ ] Actualizar campos de progreso en todas las materias
- [ ] Identificar 3 materias prioritarias para la próxima semana
- [ ] Programar sesiones de estudio específicas
- [ ] Preparar material para revisión
- [ ] Documentar estrategias efectivas

---

## 🔗 Recursos de Seguimiento

### 📊 Herramientas de Monitoreo
- [[Universidad/Recursos/Personal/Habit Tracker|Seguimiento de Hábitos]]
- [[Universidad/Recursos/Técnicas de Estudio|Técnicas de Estudio]]
- [[Universidad/Plantillas/Z Templates|Plantillas para Documentación]]

### 🎯 Enlaces Rápidos
- [[Universidad Index|Volver al Índice Principal]]
- [[Universidad/Materias/Primer Año|Primer Año]]
- [[Universidad/Materias/Segundo Año|Segundo Año]]
- [[Universidad/Recursos|Recursos de Estudio]]

---

## 💡 Consejos para el Seguimiento Efectivo

### 📈 Mantener el Motivación
1. **Celebra pequeños logros**: Reconoce el progreso diario
2. **Visualiza el avance**: Usa gráficos y métricas
3. **Establece recompensas**: Para metas alcanzadas
4. **Comparte progreso**: Con compañeros o mentores

### 🎯 Mejora Continua
1. **Revisa semanalmente**: Ajusta estrategias según resultados
2. **Sé flexible**: Adapta métodos según lo que funcione mejor
3. **Aprende de los retrocesos**: Identifica causas y soluciones
4. **Mantén el equilibrio**: Evita el agotamiento académico

---

*Última actualización: {{date:YYYY-MM-DD HH:mm}}*