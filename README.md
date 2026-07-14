# Ficha de Indicador

## Supuesto central

| Supuesto central |
|---|
| Si al equipo de producción se le brinda capacitación práctica sobre SAP S/4HANA, obtendrá mayor adopción del sistema por parte del personal operativo. |

---

## Paso 1: Objetivo del Indicador

| ¿QUÉ HAGO? (Acción) | ¿CÓMO LO HAGO? (Método) | ¿PARA QUÉ LO HAGO? (Propósito) |
|---|---|---|
| Implementar un programa de capacitación práctica sobre SAP S/4HANA dirigido al personal operativo. | Mediante talleres prácticos, simulaciones de procesos reales, ejercicios guiados y acompañamiento durante la ejecución de actividades en SAP S/4HANA. | Incrementar la adopción del sistema SAP S/4HANA por parte del personal operativo y reducir la resistencia al cambio. |

---

## Paso 2: Factor Crítico

| Aspecto específico a medir | Público objetivo (Para quién) | Dimensión (Marca una) |
|---|---|---|
| Nivel de adopción del ERP SAP S/4HANA después de recibir capacitación práctica. | Personal operativo | Eficacia (¿Logra el resultado?) |

---

## Paso 3: Fórmula

| **Nombre del indicador** | Numerador (Variable Y) | Denominador (Población) | Fórmula (Matemática) | Prueba de estrés |
|---|---|---|---|---|
| **Índice de Adopción Operativa de SAP S/4HANA** | Colaboradores que adoptaron correctamente SAP S/4HANA | Total de colaboradores operativos capacitados × 100 | Ver bloque de fórmula | El indicador puede verse afectado si los colaboradores utilizan el sistema de manera obligatoria, pero sin comprender realmente los procesos, generando una sobreestimación de la adopción. También puede distorsionarse si existen registros incompletos o si no todos los colaboradores capacitados utilizan el ERP durante el período de evaluación. |

### Fórmula matemática

```text
IAOS = (Colaboradores que adoptaron correctamente SAP S/4HANA
        / Total de colaboradores operativos capacitados) × 100
```

---

## Paso 4: Unidad

| Tipo (Marca una) |
|---|
| Porcentaje (%) |

---

## Paso 5: Fuentes

| Frecuencia de medición | Fuente de datos (Verificación) |
|---|---|
| Mensual | 1. Registros del sistema SAP S/4HANA (logs y reportes de uso).<br>2. Reportes del área de Talento Humano y del líder del proyecto de implementación.<br>3. Resultados de las evaluaciones prácticas de capacitación.<br>4. Registros de asistencia y finalización de la capacitación. |

---

## Paso 6: Seguimiento

| Línea base (Patrón actual) | Patrón esperado (Meta) | **Condición de refutación (Fallo)** |
|---|---|---|
| 0 % | **Mayor o igual a ≥ 85 %** | **Menor o igual a ≤ 60 %** |

---

## Experimento Analítico Mínimo

### Consulta SQL

```sql
SELECT
    COUNT(
        CASE
            WHEN erp_adoption_score >= 80 THEN employee_id
        END
    ) * 100.0 /
    COUNT(employee_id) AS iaos
FROM sap_training
WHERE department_name = 'Producción'
  AND training_completion_status = 'Completado';
```

### Visualización esperada

| Visualización |
|---|
| Indicador KPI acompañado de un gráfico de barras del Índice de Adopción Operativa de SAP S/4HANA (IAOS) por mes para el área de Producción. |
# Tablero de Priorización

## Causa

| Causa |
|---|
| Capacitación insuficiente poco práctica para el personal operativo. |

---

## Fase DT de origen

| Fase DT origen (E/D/I) |
|---|
| E / Empatizar |

---

## Insight de empatía

| Insight de empatía |
|---|
| Los operarios sienten frustración e inseguridad porque no reciben capacitación práctica ni acompañamiento suficiente para utilizar el nuevo ERP con confianza. |

---

## Supuesto central

| Supuesto central |
|---|
| Si al personal se le brinda capacitación práctica sobre SAP S/4HANA, entonces obtendrá mayor adopción del sistema por parte del personal operativo. |

---

## Pregunta analítica

| Pregunta analítica |
|---|
| ¿La capacitación práctica sobre SAP S/4HANA incrementa la adopción del sistema por parte del personal operativo? |

---

## Variables

| Variable | Tipo |
|---|---|
| employee_id | Control |
| department_name | Segmento |
| job_role | Segmento |
| training_hours_practical | Explicativa |
| training_score | Explicativa |
| training_completion_status | Explicativa |
| sap_error_count | Outcome |

---

## Cálculo / Transformación

| Proceso |
|---|
| Filtrar registros donde **department_name = 'Producción'**. |
| Filtrar registros donde **training_completion_status = 'Completado'**. |
| Eliminar registros duplicados utilizando **employee_id**. |
| Clasificar colaboradores con **erp_adoption_score ≥ 80**. |
| Contar colaboradores con adopción satisfactoria. |
| Contar el total de colaboradores capacitados. |
| Calcular el Índice de Adopción Operativa de SAP S/4HANA (IAOS). |

---

## Métrica

| **Nombre del indicador** | Fórmula |
|---|---|
| **Índice de Adopción Operativa de SAP S/4HANA (IAOS)** | Ver bloque de fórmula. |

### Fórmula matemática

```text
IAOS = (Colaboradores que adoptaron SAP S/4HANA
        / Total de colaboradores capacitados) × 100
```

---

## Periodo de medición

| Periodo |
|---|
| Mensual durante los primeros seis meses posteriores a la implementación de SAP S/4HANA. |

---

## Resultado esperado

| Patrón esperado | **Condición de refutación** |
|---|---|
| **Mayor o igual a ≥ 85 %** | **Menor o igual a ≤ 60 %** |

---

## Valor esperado para el usuario

| Valor esperado |
|---|
| El personal operativo utilizará SAP S/4HANA reduciendo errores en la ejecución de los procesos productivos. |

---

## Riesgo si el supuesto es falso

| Riesgo |
|---|
| La organización perderá recursos económicos y credibilidad durante el proceso de implementación de SAP S/4HANA. |

---

## Acción si confirma

| Acción |
|---|
| Establecer como política que ningún colaborador operativo inicie actividades en SAP S/4HANA sin haber completado y aprobado la capacitación práctica. |

---

## Acción si refuta

| Acción |
|---|
| Implementar inmediatamente un plan de comunicación y acompañamiento operativo para el personal de producción, incluyendo reuniones semanales de seguimiento, asignación de usuarios líderes por turno y soporte en sitio durante el uso de SAP S/4HANA. |

---

## Experimento Analítico Mínimo

| Consulta | Visualización |
|---|---|
| Ver bloque SQL. | Gráfico de barras del IAOS mensual para el área de Producción. |

### Consulta SQL

```sql
SELECT
    employee_id,
    department_name,
    job_role,
    training_hours_practical,
    training_score,
    training_completion_status,
    sap_error_count,
    erp_adoption_score
FROM sap_training
WHERE department_name = 'Producción'
  AND training_completion_status = 'Completado';
```

### Cálculo del Indicador

```sql
SELECT
    COUNT(
        CASE
            WHEN erp_adoption_score >= 80 THEN employee_id
        END
    ) * 100.0 /
    COUNT(employee_id) AS iaos
FROM sap_training
WHERE department_name = 'Producción'
  AND training_completion_status = 'Completado';
```

---

## Estado

| Estado (V/A/R) |
|---|
| V (Pendiente de validación). |
