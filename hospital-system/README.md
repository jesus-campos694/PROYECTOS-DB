# Hospital System — Gestión de citas de un consultorio

Base de datos en PostgreSQL para un consultorio o clínica pequeña.

## Problemática

Las citas se llevan en libretas y Excels sueltos: pacientes duplicados, citas que se empalman, no hay registro de qué médico atendió a quién ni de qué se recetó, y no se pueden sacar conteos mensuales.

## Propuesta

Una base de datos `hospital_system` con 6 tablas:

- **especialidades** — especialidades médicas del consultorio
- **medicos** — médicos, su cédula y su especialidad
- **pacientes** — pacientes con CURP única
- **citas** — citas programadas entre paciente y médico
- **consultas** — lo que se atendió en cada cita, con diagnóstico
- **recetas** — medicamentos recetados en cada consulta

## Estructura

```
hospital-system/
├── README.md
├── 01_schema.sql
├── 02_datos.sql
├── 03_consultas.sql
└── 04_pruebas.sql
```

Estado: en construcción.

Autor: José de Jesús Campos García
