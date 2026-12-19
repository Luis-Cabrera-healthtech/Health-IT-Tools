# 🏥 Scripts de Gestión para Salud Digital

Colección de utilidades en Python orientadas a automatizar tareas operativas, control de calidad (QA) y procesamiento de datos en entornos de **Imagenología y Sistemas RIS/PACS**.

---

## 📂 Scripts incluidos

| Script | Propósito | Uso principal |
| :--- | :--- | :--- |
| `date_converter.py` | Transforma fechas numéricas (`15-01-2025`) al nombre del mes en español. | Automatización de **Reportes Estadísticos Mensuales (REM)** y agrupación de estudios por periodo. |
| `dicom_metadata.py` | Extrae y muestra en consola tags críticos de archivos `.dcm` (Paciente, ID, Modalidad, Fabricante). | Auditoría de calidad (QA) y validación de cabeceras antes de la carga al PACS. |

---

## ⚙️ Requisitos e Instalación

1. Clona el repositorio:
   ```bash
   git clone [https://github.com/Luis-Cabrera-healthtech/Scripts-Gestion-Salud.git](https://github.com/Luis-Cabrera-healthtech/Scripts-Gestion-Salud.git)
   cd Scripts-Gestion-Salud
