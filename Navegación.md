---
breadcrumbs: "[[Home]] > [[Navegación]]"
tags: navegacion/hub
cssclass: dashboard
---

```button
name 🏠 Volver al Inicio
type link
action [[HOME]]
color blue
```

```button
name 🏛️ Universidad
type link
action [[Universidad Index]]
color green
```

# 🗺️ Centro de Navegación

## 🎯 Navegación Rápida por Categoría

### 📚 Sistema Universitario
```dataview
TABLE WITHOUT ID
  choice(contains(file.name, "Universidad Index"), "🏛️ Índice Principal",
       choice(contains(file.name, "Primer Año Index"), "📚 Primer Año",
       choice(contains(file.name, "Segundo Año Index"), "🎓 Segundo Año",
       choice(contains(file.name, "Progreso"), "📊 Progreso",
       choice(contains(file.name, "Recursos Index"), "🛠️ Recursos",
       "📁 Otros")))) AS Recurso,
  file.link AS Enlace,
  choice(contains(file.name, "Index"), "📖 Índice", "📄 Documento") AS Tipo
FROM "Universidad"
WHERE contains(file.name, "Index") OR contains(file.name, "Progreso") OR contains(file.name, "Recursos")
SORT file.name ASC
```

---

## 🗂️ Navegación por Año Académico

### 📚 Primer Año
```button
name 📖 Ver Índice Primer Año
type link
action [[Universidad/Materias/Primer Año/Primer Año Index]]
color blue
```

#### 📖 Módulos de Primer Año
```dataview
TABLE WITHOUT ID
  choice(contains(file.folder, "Modulo 1"), "📖 Módulo 1: Introducción a la Computación",
       choice(contains(file.folder, "Modulo 2"), "📖 Módulo 2: Matemáticas y Bases de Datos",
       choice(contains(file.folder, "Modulo 3"), "📖 Módulo 3: Sistemas y Comunicación",
       choice(contains(file.folder, "Modulo 4"), "📖 Módulo 4: Programación Avanzada y Álgebra",
       choice(contains(file.folder, "Modulo 5"), "📖 Módulo 5: Bases de Datos Avanzadas",
       "📖 Módulo 6: Desarrollo de Software y Comunicación")))) AS Módulo,
  file.link AS "Ir al Módulo"
FROM "Universidad/Materias/Primer Año"
WHERE contains(file.folder, "Modulo")
GROUP BY file.folder
SORT file.folder
```

### 🎓 Segundo Año
```button
name 📖 Ver Índice Segundo Año
type link
action [[Universidad/Materias/Segundo Año/Segundo Año Index]]
color green
```

#### 📖 Módulos de Segundo Año
```dataview
TABLE WITHOUT ID
  choice(contains(file.folder, "Modulo 1"), "📖 Módulo 1: Ingeniería de Calidad y Matemáticas",
       choice(contains(file.folder, "Modulo 2"), "📖 Módulo 2: Redes y Desarrollo Avanzado",
       choice(contains(file.folder, "Modulo 3"), "📖 Módulo 3: Sistemas Distribuidos",
       choice(contains(file.folder, "Modulo 4"), "📖 Módulo 4: Inteligencia Artificial",
       choice(contains(file.folder, "Modulo 5"), "📖 Módulo 5: Gestión de Proyectos",
       "📖 Módulo 6: Proyecto Final"))) AS Módulo,
  file.link AS "Ir al Módulo"
FROM "Universidad/Materias/Segundo Año"
WHERE contains(file.folder, "Modulo")
GROUP BY file.folder
SORT file.folder
```

---

## 🛠️ Recursos y Herramientas

### 📚 Recursos de Estudio
```button
name 🛠️ Ver Todos los Recursos
type link
action [[Universidad/Recursos/Recursos Index]]
color purple
```

#### 🧠 Técnicas de Estudio
```dataview
TABLE WITHOUT ID
  file.link AS "Técnica de Estudio",
  choice(contains(file.name, "Tecnicas de estudio"), "📖 Principal", "🔍 Complementario") AS Tipo
FROM "Universidad/Recursos/Técnicas de Estudio"
SORT file.name ASC
```

#### 📚 Glosarios
```dataview
TABLE WITHOUT ID
  file.link AS "Glosario",
  choice(contains(file.name, "Glosario Index"), "📖 Índice General",
       choice(contains(file.name, "Programacion"), "💻 Programación",
       choice(contains(file.name, "SistemasOperativos"), "🖥️ Sistemas Operativos",
       "📚 Específico"))) AS Tipo
FROM "Universidad/Recursos/Glosarios"
SORT file.name ASC
```

#### 🛠️ Herramientas Digitales
```dataview
TABLE WITHOUT ID
  file.link AS "Herramienta",
  choice(contains(file.name, "Excalidraw"), "🎨 Diagramas",
       choice(contains(file.name, "Canvas"), "🖼️ Diseño",
       "🛠️ General")) AS Tipo
FROM "Universidad/Recursos/Herramientas"
SORT file.name ASC
```

---

## 🔗 Conexiones Interdisciplinarias

### 📈 Relaciones entre Materias
```dataview
TABLE WITHOUT ID
  file.link AS "Materia",
  choice(contains(file.name, "Logica"), "🧠 Fundamentos Lógicos",
       choice(contains(file.name, "Programación"), "💻 Desarrollo",
       choice(contains(file.name, "Base de datos"), "🗄️ Datos",
       choice(contains(file.name, "Sistemas Operativos"), "🖥️ Sistemas",
       choice(contains(file.name, "Calculo"), "📐 Matemáticas",
       "📚 General")))) AS "Categoría Principal",
  "Ver conexiones en la materia" AS "Conexiones"
FROM "Universidad/Materias"
WHERE contains(file.name, ".md") AND !contains(file.name, "Index")
SORT file.name ASC
LIMIT 12
```

### 🔄 Secuencias de Aprendizaje Recomendadas
1. **Fundamentos de Programación**: 
   - [[Universidad/Materias/Primer Año/Modulo 1/1.1 Logica|Lógica]] → 
   - [[Universidad/Materias/Primer Año/Modulo 1/1.3 Programación 1|Programación 1]] → 
   - [[Universidad/Materias/Primer Año/Modulo 4/1.11 Programación 2|Programación 2]] → 
   - [[Universidad/Materias/Segundo Año/Modulo 1/2.3 Programación 3|Programación 3]]

2. **Bases de Datos**:
   - [[Universidad/Materias/Primer Año/Modulo 2/1.4 Base de datos|Base de Datos 1]] → 
   - [[Universidad/Materias/Primer Año/Modulo 5/1.12 Base de datos 2|Base de Datos 2]] → 
   - [[Universidad/Materias/Segundo Año/Modulo 1/IMBOX|Sistemas de Información]]

3. **Sistemas y Redes**:
   - [[Universidad/Materias/Primer Año/Modulo 1/1.2 Sistemas Operativos 0|Sistemas Operativos Básicos]] → 
   - [[Universidad/Materias/Primer Año/Modulo 3/1.8 Sistemas operativos 1|Sistemas Operativos 1]] → 
   - [[Universidad/Materias/Primer Año/Modulo 4/1.10 Sistemas operativos 2|Sistemas Operativos 2]] → 
   - [[Universidad/Materias/Segundo Año/Modulo 2/2.4 Redes de computadoras|Redes]]

---

## 🎯 Búsqueda y Descubrimiento

### 🔍 Búsqueda por Temas
```button
name 🔍 Buscar Global
type command
action obsidian: search
color yellow
```

#### 📝 Búsquedas Predefinidas
```button
name 🧠 Conceptos de Lógica
type command
action obsidian: search
action params query:tag:#lógica
color blue
```

```button
name 💻 Código y Programación
type command
action obsidian: search
action params query:tag:#programación
color green
```

```button
name 🗄️ Bases de Datos
type command
action obsidian: search
action params query:tag:#base-de-datos
color purple
```

```button
name 🖥️ Sistemas Operativos
type command
action obsidian: search
action params query:tag:#sistemas-operativos
color orange
```

### 📊 Descubrir por Actividad
```dataview
TABLE WITHOUT ID
  file.link AS "Nota Reciente",
  file.mtime AS "Actualizado",
  choice(contains(file.path, "Primer Año"), "📚 Primer Año",
       choice(contains(file.path, "Segundo Año"), "🎓 Segundo Año",
       choice(contains(file.path, "Recursos"), "🛠️ Recursos",
       "📝 General"))) AS "Categoría"
FROM ""
WHERE file.mtime >= date(today) - dur(7 days) AND !contains(file.path, "Plantillas")
SORT file.mtime DESC
LIMIT 8
```

---

## 📱 Accesos Directos Personalizados

### ⚡ Acciones Rápidas
```button
name 📝 Nueva Nota Rápida
type command
action obsidian: new-note
color orange
```

```button
name 📅 Ver Calendario
type command
action obsidian:今天的日历
color cyan
```

```button
name 📊 Ver Estadísticas
type link
action [[Universidad/Progreso]]
color purple
```

```button
name 🧠 Ver Técnicas de Estudio
type link
action [[Universidad/Recursos/Técnicas de Estudio/0.1 Tecnicas de estudio]]
color green
```

### 🎯 Enlaces Externos Rápidos
- [[Cheat-sheet-Markdown|Referencia Markdown]]
- [[Java|Apuntes de Java]]
- [[JavaScript|Apuntes de JavaScript]]
- [[react|Apuntes de React]]

---

## 🔗 Mapa del Sitio

### 📊 Estructura General
```
🏠 HOME
├── 🏛️ Universidad Index
│   ├── 📚 Primer Año Index
│   │   ├── 📖 Módulo 1: Introducción
│   │   ├── 📖 Módulo 2: Matemáticas y BD
│   │   ├── 📖 Módulo 3: Sistemas
│   │   ├── 📖 Módulo 4: Programación Avanzada
│   │   ├── 📖 Módulo 5: BD Avanzadas
│   │   └── 📖 Módulo 6: Desarrollo
│   ├── 🎓 Segundo Año Index
│   │   ├── 📖 Módulo 1: Calidad y Matemáticas
│   │   ├── 📖 Módulo 2: Redes y Desarrollo
│   │   └── 📖 Módulos 3-6: Próximos
│   ├── 📊 Progreso
│   └── 🛠️ Recursos Index
│       ├── 🧠 Técnicas de Estudio
│       ├── 📚 Glosarios
│       ├── 🛠️ Herramientas
│       └── 👤 Personal
└── 🗺️ Navegación (este archivo)
```

### 🔄 Conexiones Clave
- **Horizontal**: Conexiones entre materias del mismo módulo
- **Vertical**: Secuencias de aprendizaje entre años
- **Transversal**: Recursos aplicables a múltiples materias

---

## 💡 Consejos de Navegación

### 🎯 Para Encontrar Información Rápidamente
1. **Usa el índice principal** para acceder a cualquier área
2. **Navega por módulos** para contenido específico
3. **Utiliza las búsquedas predefinidas** para temas comunes
4. **Sigue las secuencias de aprendizaje** para progresión lógica
5. **Consulta los recursos** para herramientas de apoyo

### 📚 Para Estudio Efectivo
1. **Comienza por los índices** de cada año/módulo
2. **Usa las conexiones interdisciplinarias** para reforzar aprendizaje
3. **Consulta los glosarios** para términos desconocidos
4. **Aplica las técnicas de estudio** recomendadas
5. **Monitorea tu progreso** regularmente

---

*Última actualización: {{date:YYYY-MM-DD HH:mm}}*