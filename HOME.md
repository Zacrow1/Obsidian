---
sticker: emoji//1f9e0
cssclasses:
  - dashboard
---

# 🎓 Mi Sistema de Estudio Universitario

Bienvenido a tu sistema personalizado de estudio para todas las materias de la facultad. Este vault está diseñado para ayudarte a organizar, seguir y optimizar tu aprendizaje académico.

## 🚀 Acceso Rápido

```button
name 🏛️ Universidad
type link
action [[Universidad Index]]
color blue
```

```button
name 📚 Recursos de Estudio
type link
action [[Universidad/Recursos]]
color green
```

```button
name 📊 Progreso General
type link
action [[Universidad/Progreso]]
color purple
```

---

## 📋 Resumen Rápido

### 🎯 Objetivos Principales
- **Organización sistemática** de todas las materias por año y módulo
- **Seguimiento de progreso** con herramientas visuales y métricas
- **Conexiones interdisciplinarias** entre diferentes materias
- **Recursos centralizados** para técnicas de estudio y herramientas

### 📚 Estructura del Vault
- **Primer Año**: 6 módulos con materias fundamentales
- **Segundo Año**: 6 módulos con materias avanzadas
- **Recursos**: Glosarios, técnicas de estudio, herramientas personales
- **Plantillas**: Modelos para crear nuevas notas de manera consistente

---

## 🗂️ Navegación por Categorías

### 📖 Materias Universitarias
- [[Universidad/Materias/Primer Año|Primer Año]]
- [[Universidad/Materias/Segundo Año|Segundo Año]]

### 🛠️ Recursos y Herramientas
- [[Universidad/Recursos/Técnicas de Estudio|Técnicas de Estudio]]
- [[Universidad/Recursos/Glosarios|Glosarios y Diccionarios]]
- [[Universidad/Recursos/Herramientas|Herramientas Digitales]]
- [[Universidad/Recursos/Personal|Área Personal]]

### 📝 Plantillas y Modelos
- [[Universidad/Plantillas/Z Templates|Plantillas de Notas]]
- [[Universidad/Plantillas/Template-Materia2|Plantilla de Materia]]

---

## 🔄 Acciones Rápidas

```button
name 🆕 Nueva Nota Rápida
type command
action obsidian: new-note
color orange
```

```button
name 🔍 Buscar Global
type command
action obsidian: search
color yellow
```

```button
name 📅 Ver Hoy
type command
action obsidian:今天的日历
color cyan
```

---

## 📈 Última Actividad

```dataview
TABLE WITHOUT ID
  file.link AS Nota,
  file.mtime AS "Modificado",
  file.folder AS "Carpeta"
FROM ""
WHERE !contains(file.path, "Universidad/Plantillas") 
  AND !contains(file.path, "Universidad/Recursos")
  AND file.mtime >= date(today) - dur(7 days)
SORT file.mtime DESC
LIMIT 5
```

---

## 💡 Consejos de Uso

1. **Explora por módulos**: Cada materia está organizada por módulos temáticos
2. **Usa las plantillas**: Crea notas consistentes usando las plantillas disponibles
3. **Sigue tu progreso**: Revisa regularmente tus métricas de avance
4. **Conecta ideas**: Usa enlaces entre materias para reforzar aprendizajes
5. **Personaliza**: Adapta la estructura a tus necesidades específicas

---

## 📞 Enlaces Externos Rápidos

- [[Cheat-sheet-Markdown|Referencia Markdown]]
- [[Java|Apuntes de Java]]
- [[JavaScript|Apuntes de JavaScript]]
- [[react|Apuntes de React]]

---

*Última actualización: {{date:YYYY-MM-DD HH:mm}}*
