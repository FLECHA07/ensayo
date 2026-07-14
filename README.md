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
