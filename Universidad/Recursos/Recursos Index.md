---
breadcrumbs: "[[Home]] > [[Universidad Index]] > [[Recursos]]"
tags: universidad/recursos
cssclass: dashboard
---

```button
name 🏠 Volver al Índice
type link
action [[Universidad Index]]
color blue
```

```button
name 📚 Ver Materias
type link
action [[Universidad/Materias]]
color green
```

# 🛠️ Recursos de Estudio Universitario

## 📈 Visión General de Recursos

```dataview
TABLE WITHOUT ID
  choice(contains(file.folder, "Técnicas de Estudio"), "🧠 Técnicas de Estudio",
       choice(contains(file.folder, "Glosarios"), "📚 Glosarios",
       choice(contains(file.folder, "Herramientas"), "🛠️ Herramientas",
       choice(contains(file.folder, "Personal"), "👤 Área Personal",
       choice(contains(file.folder, "Curso de admision"), "🎓 Curso de Admisión",
       "📁 Otros")))) AS Categoría,
  length(file.files) AS "Archivos",
  file.mtime AS "Última Actualización"
FROM "Universidad/Recursos"
GROUP BY file.folder
SORT file.folder
```

---

## 🧠 Técnicas de Estudio

### 📖 Métodos de Aprendizaje
```dataview
TABLE WITHOUT ID
  file.link AS Técnica,
  choice(contains(file.name, "Tecnicas de estudio"), "📖 Principal", "🔍 Complementario") AS Tipo,
  file.mtime AS "Actualizado"
FROM "Universidad/Recursos/Técnicas de Estudio"
SORT file.name ASC
```

#### 🎯 Técnicas Fundamentales
- **[[Universidad/Recursos/Técnicas de Estudio/0.1 Tecnicas de estudio|Técnicas de Estudio Principales]]**
  - Método Feynman
  - Mapas mentales
  - Repetición espaciada
  - Pomodoro Technique

#### 📚 Estrategias Avanzadas
- Técnicas de memorización
- Hábitos de estudio efectivos
- Gestión del tiempo
- Preparación para exámenes

---

## 📚 Glosarios y Diccionarios

### 🔤 Glosarios por Materia
```dataview
TABLE WITHOUT ID
  file.link AS Glosario,
  choice(contains(file.name, "Programacion"), "💻 Programación",
       choice(contains(file.name, "SistemasOperativos"), "🖥️ Sistemas Operativos",
       choice(contains(file.name, "Glosario Index"), "📖 Índice General",
       "📚 General"))) AS Categoría,
  file.mtime AS "Actualizado"
FROM "Universidad/Recursos/Glosarios"
SORT file.name ASC
```

#### 📖 Glosarios Principales
- **[[Universidad/Recursos/Glosarios/Diccionario Glosario Index|Diccionario General]]**
  - Términos técnicos universales
  - Conceptos fundamentales
  - Referencia cruzada entre materias

#### 💻 Glosarios por Especialidad
- **[[Universidad/Recursos/Glosarios/Glosario Programacion|Programación]]**
  - Lenguajes y paradigmas
  - Algoritmos y estructuras
  - Patrones de diseño

- **[[Universidad/Recursos/Glosarios/Glosario SistemasOperativos|Sistemas Operativos]]**
  - Conceptos de kernel
  - Gestión de procesos
  - Sistemas de archivos

---

## 🛠️ Herramientas Digitales

### 🎨 Herramientas de Creación
```dataview
TABLE WITHOUT ID
  file.link AS Herramienta,
  choice(contains(file.name, "Excalidraw"), "🎨 Diagramas",
       choice(contains(file.name, "Canvas"), "🖼️ Diseño",
       "🛠️ General")) AS Tipo,
  file.mtime AS "Actualizado"
FROM "Universidad/Recursos/Herramientas"
SORT file.name ASC
```

#### 🎨 Excalidraw - Diagramas y Dibujos
- **[[Universidad/Recursos/Herramientas/Excalidraw/Excalidraw.md|Guía de Excalidraw]]**
  - Creación de diagramas de flujo
  - Diseño de arquitecturas de software
  - Mapas conceptuales visuales
  - Colaboración en tiempo real

#### 📝 Plantillas y Modelos
- Plantillas para diferentes tipos de notas
- Modelos de documentación técnica
- Formatos para proyectos y reportes

---

## 👤 Área Personal

### 📊 Seguimiento Personal
```dataview
TABLE WITHOUT ID
  file.link AS Recurso,
  choice(contains(file.name, "Habit"), "📈 Hábitos",
       choice(contains(file.name, "Personal"), "👤 General",
       "📝 Otros")) AS Tipo,
  file.mtime AS "Actualizado"
FROM "Universidad/Recursos/Personal"
SORT file.name ASC
```

#### 📈 Gestión de Hábitos
- **[[Universidad/Recursos/Personal/Habit Tracker|Seguimiento de Hábitos]]**
  - Registro diario de actividades
  - Análisis de productividad
  - Metas personales y académicas

#### 🎯 Objetivos Personales
- Definición de metas a corto y largo plazo
- Planificación de proyectos personales
- Balance entre vida académica y personal

---

## 🎓 Curso de Admisión

### 📚 Material Preparatorio
```dataview
TABLE WITHOUT ID
  file.link AS Tema,
  choice(contains(file.name, "Curso de admisión"), "📖 Principal",
       choice(contains(file.name, "Pensamiento"), "🧠 Lógica",
       choice(contains(file.name, "Class"), "💻 Programación",
       choice(contains(file.name, "Bucles"), "🔄 Estructuras",
       "📚 General")))) AS Categoría,
  file.mtime AS "Actualizado"
FROM "Universidad/Recursos/Curso de admision"
SORT file.name ASC
```

#### 🧠 Fundamentos
- **[[Universidad/Recursos/Curso de admision/0.2 Curso de admisión|Introducción General]]**
- **[[Universidad/Recursos/Curso de admision/0.3 preuniversitario|Preuniversitario]]**
- **[[Universidad/Recursos/Curso de admision/1.1 Pensamiento computacional|Pensamiento Computacional]]**

#### 💻 Programación Básica
- Clases, métodos y atributos
- Estructuras condicionales
- Listas y diccionarios
- Bucles e iteración

---

## 📊 Recursos de Progreso

### 📈 Panel de Control
```button
name 📊 Ver Progreso General
type link
action [[Universidad/Progreso]]
color purple
```

### 🎯 Métricas de Estudio
- Tiempo de estudio por materia
- Progreso de aprendizaje
- Cumplimiento de metas
- Análisis de productividad

---

## 🔗 Integración con Materias

### 📚 Conexiones por Año
- [[Universidad/Materias/Primer Año|Recursos para Primer Año]]
- [[Universidad/Materias/Segundo Año|Recursos para Segundo Año]]

### 🎓 Recursos por Tipo
- **Teóricos**: Conceptos, definiciones, fundamentos
- **Prácticos**: Ejercicios, proyectos, casos de estudio
- **Herramientas**: Software, plantillas, guías
- **Referencia**: Glosarios, documentación, estándares

---

## 💡 Consejos de Uso

### 🎯 Maximizar el Aprendizaje
1. **Usa los glosarios** como referencia rápida durante el estudio
2. **Aplica las técnicas de estudio** según el tipo de materia
3. **Utiliza las herramientas** para organizar visualmente conceptos
4. **Mantén el seguimiento personal** para identificar áreas de mejora
5. **Revisa el curso de admisión** para reforzar fundamentos

### 📚 Organización Efectiva
1. **Crea conexiones** entre diferentes recursos y materias
2. **Actualiza regularmente** tus glosarios personales
3. **Experimenta con diferentes técnicas** de estudio
4. **Documenta tus métodos** más efectivos
5. **Comparte recursos** con compañeros de estudio

---

## 🔄 Acciones Rápidas

```button
name 🆕 Nuevo Glosario
type command
action obsidian: new-note
color orange
```

```button
name 📝 Nueva Técnica
type link
action [[Universidad/Recursos/Técnicas de Estudio]]
color green
```

```button
name 🎨 Nuevo Diagrama
type link
action [[Universidad/Recursos/Herramientas/Excalidraw]]
color blue
```

---

*Última actualización: {{date:YYYY-MM-DD HH:mm}}*