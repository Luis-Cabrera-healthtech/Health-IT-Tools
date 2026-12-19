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
   ```

2. Instala las dependencias necesarias:
   ```bash
   pip install pydicom
   ```

---

## 🚀 Uso rápido

### Conversor de fechas (`date_converter.py`)
Útil para estandarizar exportaciones de sistemas HIS/RIS antes de llevarlas a dashboards o informes mensuales:
```bash
python date_converter.py
```

### Lector de cabeceras DICOM (`dicom_metadata.py`)
Inspecciona rápidamente los metadatos de un estudio `.dcm` sin necesidad de abrir un visor completo:
```bash
python dicom_metadata.py
```

---

## 🛠️ Stack Técnico
* **Lenguaje:** Python 3.x
* **Librerías:** `pydicom`, `datetime` (librería estándar)

---

Desarrollado por **Luis Cabrera Silva** · Tecnólogo Médico & Especialista en Health IT  
[LinkedIn](https://www.linkedin.com/in/luis-cabrera-salud-digital/) · [GitHub](https://github.com/Luis-Cabrera-healthtech)
