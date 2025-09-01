---
breadcrumbs: "[[Home]] > [[Universidad Index]] > [[Segundo Año]]"
tags: universidad/segundo-año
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

# 🎓 Segundo Año - Especialización y Avanzado

## 📈 Resumen de Progreso

### 🎯 Estado General del Año
```dataview
TABLE WITHOUT ID
  "🎓 Segundo Año" AS Año,
  round(avg(estado.completado)) + "%" AS "Progreso Promedio",
  length(rows) AS "Total Materias",
  choice(avg(estado.completado) >= 80, "✅ Excelente", choice(avg(estado.completado) >= 60, "⏳ Bueno", "🔄 Necesita Mejora")) AS "Estado General"
FROM "Universidad/Materias/Segundo Año"
WHERE contains(tags, "#materia") OR contains(tags, "#segundo-año")
```

### 📊 Progreso por Módulo
```dataview
TABLE WITHOUT ID
  choice(contains(file.folder, "Modulo 1"), "📖 Módulo 1: Calidad y Matemáticas", 
       choice(contains(file.folder, "Modulo 2"), "📖 Módulo 2: Redes y Desarrollo",
       choice(contains(file.folder, "Modulo 3"), "📖 Módulo 3: Próximamente",
       choice(contains(file.folder, "Modulo 4"), "📖 Módulo 4: Próximamente",
       choice(contains(file.folder, "Modulo 5"), "📖 Módulo 5: Próximamente",
       "📖 Módulo 6: Próximamente"))))) AS Módulo,
  round(avg(estado.completado)) + "%" AS "Progreso",
  length(rows) AS "Materias",
  choice(avg(estado.completado) >= 80, "✅", choice(avg(estado.completado) >= 60, "⏳", "🔄")) AS "Estado"
FROM "Universidad/Materias/Segundo Año"
WHERE contains(tags, "#materia") OR contains(tags, "#segundo-año")
GROUP BY file.folder
SORT file.folder
```

---

## 📚 Detalle por Módulos

### 📖 Módulo 1: Ingeniería de Calidad y Matemáticas Avanzadas
*Calidad de software, cálculo avanzado y programación especializada*

#### Materias del Módulo
```dataview
TABLE WITHOUT ID
  file.link AS Materia,
  choice(estado.completado >= 90, "✅ Completo", choice(estado.completado >= 50, "⏳ En Progreso", "🔄 Pendiente")) AS Estado,
  round(estado.completado) + "%" AS Progreso,
  estado.ultima_actividad AS "Última Actividad"
FROM "Universidad/Materias/Segundo Año/Modulo 1"
WHERE contains(tags, "#materia") OR contains(tags, "#segundo-año")
SORT estado.completado DESC
```

#### Especializaciones del Módulo
- **SQE2**: Software Quality Engineering 2 - Técnicas avanzadas de testing
- **STAT**: Estadística aplicada a ingeniería de software
- **IMBOX**: Sistemas de información y bases de datos avanzadas
- **Cálculo 2**: Matemáticas avanzadas para ingeniería
- **Programación 3**: Paradigmas avanzados de programación

#### Objetivos del Módulo
- [ ] Dominar técnicas de testing y calidad de software
- [ ] Aplicar estadística en análisis de sistemas
- [ ] Comprender sistemas de información empresariales
- [ ] Desarrollar proyectos con paradigmas avanzados

---

### 📖 Módulo 2: Redes y Desarrollo Avanzado
*Redes de computadoras y desarrollo de software avanzado*

#### Materias del Módulo
```dataview
TABLE WITHOUT ID
  file.link AS Materia,
  choice(estado.completado >= 90, "✅ Completo", choice(estado.completado >= 50, "⏳ En Progreso", "🔄 Pendiente")) AS Estado,
  round(estado.completado) + "%" AS Progreso,
  estado.ultima_actividad AS "Última Actividad"
FROM "Universidad/Materias/Segundo Año/Modulo 2"
WHERE contains(tags, "#materia") OR contains(tags, "#segundo-año")
SORT estado.completado DESC
```

#### Objetivos del Módulo
- [ ] Comprender fundamentos de redes de computadoras
- [ ] Desarrollar aplicaciones distribuidas
- [ ] Aplicar metodologías ágiles de desarrollo
- [ ] Integrar conocimientos de primer año en proyectos complejos

---

### 📖 Módulos 3-6: Próximos Trimestres
*Los módulos restantes se irán habilitando conforme avances en el plan de estudios*

#### Módulo 3: Sistemas Distribuidos y Seguridad
- [ ] Sistemas distribuidos avanzados
- [ ] Seguridad informática y criptografía
- [ ] Computación en la nube
- [ ] DevOps y CI/CD

#### Módulo 4: Inteligencia Artificial y Machine Learning
- [ ] Fundamentos de IA y ML
- [ ] Algoritmos de aprendizaje automático
- [ ] Procesamiento de lenguaje natural
- [ ] Visión por computadora

#### Módulo 5: Gestión de Proyectos y Emprendimiento
- [ ] Gestión de proyectos de software
- [ ] Metodologías de gestión ágil
- [ ] Emprendimiento tecnológico
- [ ] Ética y responsabilidad profesional

#### Módulo 6: Proyecto Final y Especialización
- [ ] Proyecto integrador final
- [ ] Especialización por elección
- [ ] Preparación para el mundo laboral
- [ ] Portafolio profesional

---

## 🎯 Metas del Segundo Año

### 📅 Metas Inmediatas (Próximas 2 semanas)
- [ ] Establecer plan de estudio para el módulo actual
- [ ] Revisar fundamentos de primer año necesarios
- [ ] Configurar entorno de desarrollo para proyectos avanzados

### 📈 Metas del Trimestre
- [ ] Alcanzar 70% de progreso en materias activas
- [ ] Comenzar proyecto integrador del año
- [ ] Establecer red de estudio con compañeros

### 🏆 Metas del Año
- [ ] Desarrollar proyecto final de carrera
- [ ] Obtener especialización en área de interés
- [ ] Preparar certificaciones técnicas relevantes
- [ ] Construir portafolio profesional

---

## 🔗 Conexiones con Primer Año

### 📚 Fundamentos Necesarios
- [[Universidad/Materias/Primer Año/Modulo 1|Lógica y Programación Básica]]
- [[Universidad/Materias/Primer Año/Modulo 2|Bases de Datos y Matemáticas]]
- [[Universidad/Materias/Primer Año/Modulo 4|Programación Avanzada y Álgebra]]
- [[Universidad/Materias/Primer Año/Modulo 5|Desarrollo de Software]]

### 🔄 Progresión Natural
- **Programación 1 → Programación 2 → Programación 3**
- **Base de datos 1 → Base de datos 2 → Sistemas de información**
- **Sistemas Operativos 1 → Sistemas Operativos 2 → Redes**
- **Cálculo 1 → Cálculo 2 → Estadística**

---

## 🛠️ Recursos Avanzados

### 📚 Material Especializado
- [[Universidad/Recursos/Técnicas de Estudio|Técnicas de Estudio Avanzadas]]
- [[Universidad/Recursos/Glosarios|Glosarios Técnicos]]
- [[Universidad/Plantillas/Z Templates|Plantillas para Proyectos]]

### 🌐 Recursos Externos
- Documentación oficial de tecnologías
- Comunidades de desarrolladores
- Plataformas de aprendizaje online
- Repositorios de código abierto

### 📊 Seguimiento Profesional
- [[Universidad/Progreso|Panel de Progreso]]
- [[Universidad Index|Volver al Índice Principal]]
- [[Notas momentáneas|Ideas y Proyectos]]

---

## 💡 Consejos para el Segundo Año

1. **Enfócate en proyectos prácticos**: La teoría es importante, pero la experiencia práctica es crucial
2. **Construye tu red**: Conecta con compañeros, profesores y profesionales de la industria
3. **Especialízate gradualmente**: Encuentra tu área de interés y profundiza en ella
4. **Mantén actualizados tus conocimientos**: La tecnología avanza rápidamente
5. **Desarrolla habilidades blandas**: Comunicación, trabajo en equipo y liderazgo son esenciales

---

*Última actualización: {{date:YYYY-MM-DD HH:mm}}*