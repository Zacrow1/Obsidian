---
materia: "{{MATERIA}}"
tipo: "plan-semanal"
semana: "{{SEMANA}}"
año: "{{AÑO}}"
modulo: "{{MODULO}}"
fecha_inicio: "{{FECHA_INICIO}}"
fecha_fin: "{{FECHA_FIN}}"
tags: [plan-semanal, {{MATERIA}}, semana-{{SEMANA}}, modulo-{{MODULO}}]
estado:
  completado: false
  progreso: 0%
  horas_planificadas: 0
  horas_realizadas: 0
  tareas_completadas: 0
  tareas_totales: 0
  objetivos_logrados: 0
  objetivos_totales: 0
---

```button
name 🏠 Volver a Materia
type link
action [[{{MATERIA}}]]
color blue
```

```button
name 📝 Nueva Semana
type command
action Templater: Create new note from template
params: "Template-Semana", {{MATERIA}}, {{SEMANA_SIGUIENTE}}
color green
```

# Plan Semanal - {{MATERIA}} (Semana {{SEMANA}})

## 📅 **Información de la Semana**

- **Materia**: {{MATERIA}}
- **Semana**: {{SEMANA}}
- **Año**: {{AÑO}}
- **Módulo**: {{MODULO}}
- **Período**: {{FECHA_INICIO}} - {{FECHA_FIN}}
- **Estado**: 🔄 En Progreso

---

## 🎯 **Objetivos de la Semana**

### 📋 Objetivos Principales
```dataview
TABLE WITHOUT ID
  objetivo AS "Objetivo",
  prioridad AS "Prioridad",
  categoria AS "Categoría",
  estado AS "Estado"
FROM [[{{MATERIA}}]]
WHERE contains(file.name, "objetivos_semanales")
```

### 🎯 Metas de Aprendizaje
- [ ] **Meta 1**: [Descripción detallada]
- [ ] **Meta 2**: [Descripción detallada]
- [ ] **Meta 3**: [Descripción detallada]
- [ ] **Meta 4**: [Descripción detallada]
- [ ] **Meta 5**: [Descripción detallada]

### 📊 Indicadores de Éxito
- **Comprensión de conceptos**: [Meta específica]
- **Ejercicios completados**: [Número meta]
- **Proyecto avance**: [Porcentaje meta]
- **Participación**: [Meta de participación]

---

## 📝 **Plan de Estudio Diario**

### 🗓️ Lunes - {{FECHA_INICIO}}
**Tema del día**: [Tema principal]
**Tiempo planificado**: [horas] horas

#### 📋 Actividades
- [ ] **[Actividad 1]** - [duración] min
- [ ] **[Actividad 2]** - [duración] min
- [ ] **[Actividad 3]** - [duración] min
- [ ] **[Actividad 4]** - [duración] min

#### 📚 Recursos Necesarios
- [Recurso 1]
- [Recurso 2]
- [Recurso 3]

#### 🎯 Resultados Esperados
- [Resultado 1]
- [Resultado 2]
- [Resultado 3]

---

### 🗓️ Martes - [fecha]
**Tema del día**: [Tema principal]
**Tiempo planificado**: [horas] horas

#### 📋 Actividades
- [ ] **[Actividad 1]** - [duración] min
- [ ] **[Actividad 2]** - [duración] min
- [ ] **[Actividad 3]** - [duración] min
- [ ] **[Actividad 4]** - [duración] min

#### 📚 Recursos Necesarios
- [Recurso 1]
- [Recurso 2]
- [Recurso 3]

#### 🎯 Resultados Esperados
- [Resultado 1]
- [Resultado 2]
- [Resultado 3]

---

### 🗓️ Miércoles - [fecha]
**Tema del día**: [Tema principal]
**Tiempo planificado**: [horas] horas

#### 📋 Actividades
- [ ] **[Actividad 1]** - [duración] min
- [ ] **[Actividad 2]** - [duración] min
- [ ] **[Actividad 3]** - [duración] min
- [ ] **[Actividad 4]** - [duración] min

#### 📚 Recursos Necesarios
- [Recurso 1]
- [Recurso 2]
- [Recurso 3]

#### 🎯 Resultados Esperados
- [Resultado 1]
- [Resultado 2]
- [Resultado 3]

---

### 🗓️ Jueves - [fecha]
**Tema del día**: [Tema principal]
**Tiempo planificado**: [horas] horas

#### 📋 Actividades
- [ ] **[Actividad 1]** - [duración] min
- [ ] **[Actividad 2]** - [duración] min
- [ ] **[Actividad 3]** - [duración] min
- [ ] **[Actividad 4]** - [duración] min

#### 📚 Recursos Necesarios
- [Recurso 1]
- [Recurso 2]
- [Recurso 3]

#### 🎯 Resultados Esperados
- [Resultado 1]
- [Resultado 2]
- [Resultado 3]

---

### 🗓️ Viernes - [fecha]
**Tema del día**: [Tema principal]
**Tiempo planificado**: [horas] horas

#### 📋 Actividades
- [ ] **[Actividad 1]** - [duración] min
- [ ] **[Actividad 2]** - [duración] min
- [ ] **[Actividad 3]** - [duración] min
- [ ] **[Actividad 4]** - [duración] min

#### 📚 Recursos Necesarios
- [Recurso 1]
- [Recurso 2]
- [Recurso 3]

#### 🎯 Resultados Esperados
- [Resultado 1]
- [Resultado 2]
- [Resultado 3]

---

### 🗓️ Fin de Semana - [fechas]
**Enfoque**: Repaso y práctica adicional

#### 📋 Sábado
- [ ] **Repaso semanal** - [duración] min
- [ ] **Ejercicios adicionales** - [duración] min
- [ ] **Proyecto avance** - [duración] min
- [ ] **Investigación complementaria** - [duración] min

#### 📋 Domingo
- [ ] **Preparación próxima semana** - [duración] min
- [ ] **Resolución de dudas** - [duración] min
- [ ] **Lectura complementaria** - [duración] min
- [ ] **Descanso y recuperación** - [duración] min

---

## 📚 **Contenido a Cubrir**

### 📖 Temas Principales
#### Tema 1: [Nombre del tema]
**Conceptos clave:**
- 
- 
- 

**Actividades de aprendizaje:**
- [ ] Lectura de material
- [ ] Ejercicios prácticos
- [ ] Discusión en grupo
- [ ] Proyecto relacionado

#### Tema 2: [Nombre del tema]
**Conceptos clave:**
- 
- 
- 

**Actividades de aprendizaje:**
- [ ] Lectura de material
- [ ] Ejercicios prácticos
- [ ] Discusión en grupo
- [ ] Proyecto relacionado

#### Tema 3: [Nombre del tema]
**Conceptos clave:**
- 
- 
- 

**Actividades de aprendizaje:**
- [ ] Lectura de material
- [ ] Ejercicios prácticos
- [ ] Discusión en grupo
- [ ] Proyecto relacionado

---

## 📋 **Tareas y Entregas**

### 📅 Entregas de la Semana
```dataview
TABLE WITHOUT ID
  tarea AS "Tarea",
  tipo AS "Tipo",
  fecha_entrega AS "Fecha Entrega",
  prioridad AS "Prioridad",
  estado AS "Estado"
FROM [[{{MATERIA}}]]
WHERE contains(file.name, "entregas_semanales")
```

### 🎯 Tareas Planificadas
- [ ] **[Tarea 1]** - [Tipo] - [Fecha límite] - [Prioridad]
- [ ] **[Tarea 2]** - [Tipo] - [Fecha límite] - [Prioridad]
- [ ] **[Tarea 3]** - [Tipo] - [Fecha límite] - [Prioridad]
- [ ] **[Tarea 4]** - [Tipo] - [Fecha límite] - [Prioridad]

### 📝 Proyectos en Progreso
- **[Proyecto 1]**: [Descripción] - [Avance]%
- **[Proyecto 2]**: [Descripción] - [Avance]%
- **[Proyecto 3]**: [Descripción] - [Avance]%

---

## 🔗 **Recursos y Materiales**

### 📖 Bibliografía Semanal
- **Capítulo/Libro 1**: [Referencia completa]
- **Capítulo/Libro 2**: [Referencia completa]
- **Artículo 1**: [Referencia completa]
- **Video 1**: [Título y enlace]

### 💻 Herramientas y Software
- **Herramienta 1**: [Nombre y propósito]
- **Herramienta 2**: [Nombre y propósito]
- **Software 1**: [Nombre y uso]
- **Plataforma 1**: [Nombre y acceso]

### 📁 Archivos y Documentos
- **Diapositivas**: [Enlace o descripción]
- **Guías de estudio**: [Enlace o descripción]
- **Ejercicios**: [Enlace o descripción]
- **Soluciones**: [Enlace o descripción]

---

## 📊 **Seguimiento y Evaluación**

### 📈 Métricas de Progreso
- **Horas planificadas**: [total] horas
- **Horas realizadas**: [total] horas
- **Tareas completadas**: [número]/[total]
- **Objetivos logrados**: [número]/[total]
- **Porcentaje de avance**: [porcentaje]%

### 🎯 Check de Progreso Diario
#### Lunes
- [ ] Actividades completadas
- [ ] Objetivos del día logrados
- [ ] Tiempo de estudio registrado
- [ ] Dudas documentadas

#### Martes
- [ ] Actividades completadas
- [ ] Objetivos del día logrados
- [ ] Tiempo de estudio registrado
- [ ] Dudas documentadas

#### Miércoles
- [ ] Actividades completadas
- [ ] Objetivos del día logrados
- [ ] Tiempo de estudio registrado
- [ ] Dudas documentadas

#### Jueves
- [ ] Actividades completadas
- [ ] Objetivos del día logrados
- [ ] Tiempo de estudio registrado
- [ ] Dudas documentadas

#### Viernes
- [ ] Actividades completadas
- [ ] Objetivos del día logrados
- [ ] Tiempo de estudio registrado
- [ ] Dudas documentadas

---

## 💡 **Estrategias de Estudio**

### 🧠 Técnicas a Utilizar
1. **Pomodoro Technique**: Sesiones de 25 min con 5 min de descanso
2. **Mapas conceptuales**: Para visualizar relaciones entre temas
3. **Repaso espaciado**: Repasar conceptos en intervalos crecientes
4. **Feynman Technique**: Explicar conceptos en palabras simples
5. **Estudio activo**: Hacer preguntas y resolver problemas

### 📅 Horarios Recomendados
- **Mañana (6:00-9:00)**: [Asignar temas]
- **Mediodía (12:00-14:00)**: [Asignar temas]
- **Tarde (16:00-19:00)**: [Asignar temas]
- **Noche (20:00-22:00)**: [Asignar temas]

### 🎯 Optimización del Aprendizaje
- **Ambiente de estudio**: [Describir ambiente ideal]
- **Eliminación de distracciones**: [Estrategias]
- **Pausas activas**: [Tipos de pausas recomendadas]
- **Hidratación y nutrición**: [Recomendaciones]

---

## 🔄 **Acciones Rápidas**

```button
name ✅ Marcar Día Completado
type command
action obsidian: search
color green
```

```button
name 📝 Registrar Tiempo de Estudio
type command
action obsidian: new-note
color blue
```

```button
name 📊 Actualizar Progreso
type command
action obsidian: search
color purple
```

```button
name 🔍 Buscar Recursos
type command
action obsidian: search
action params query:{{MATERIA}}
color yellow
```

---

## 📝 **Notas y Observaciones**

### 🎯 Logros de la Semana
- [Logro 1]
- [Logro 2]
- [Logro 3]

### ❓ Dificultades Encontradas
- [Dificultad 1] - [Solución propuesta]
- [Dificultad 2] - [Solución propuesta]
- [Dificultad 3] - [Solución propuesta]

### 💡 Lecciones Aprendidas
- [Lección 1]
- [Lección 2]
- [Lección 3]

### 🔄 Ajustes para Próxima Semana
- [Ajuste 1]
- [Ajuste 2]
- [Ajuste 3]

---

## 📈 **Resumen Semanal**

### 🎊 Estado Final
- **Porcentaje completado**: [porcentaje]%
- **Horas totales de estudio**: [total] horas
- **Tareas completadas**: [número]/[total]
- **Objetivos logrados**: [número]/[total]

### 🏆 Destacados de la Semana
- **Concepto más importante**: [Concepto]
- **Habilidad más desarrollada**: [Habilidad]
- **Logro más significativo**: [Logro]
- **Área de mayor mejora**: [Área]

### 🎯 Preparación para Próxima Semana
- **Temas a revisar**: [Lista de temas]
- **Tareas pendientes**: [Lista de tareas]
- **Recursos necesarios**: [Lista de recursos]
- **Objetivos preliminares**: [Lista de objetivos]

---

*Plan creado: {{date:YYYY-MM-DD HH:mm}}*
*Última actualización: {{date:YYYY-MM-DD HH:mm}}*