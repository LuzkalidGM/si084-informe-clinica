# Alumna

Gabriela Luzkalid Gutierrez Mamani

# Examen práctico de Auditoría de Sistemas

Repositorio del examen de la Unidad III del curso SI-084 Auditoría de Sistemas de la Universidad Privada de Tacna.

Contiene el material del caso académico, la réplica local y las evidencias obtenidas mediante los procedimientos del programa de trabajo.

## Contenido

| Ruta | Descripción |
|---|---|
| `documentos/` | Autorización, plan aprobado, acta de validación y nota de campo. |
| `datos/` | Registros e inventarios proporcionados para el examen. |
| `infraestructura/` | Archivos de la réplica local. |
| `docker-compose.yml` | Definición de los servicios Docker. |
| `evidencias/` | Resultados de los seis procedimientos y archivos de sellado. |

## Evidencias

| Procedimiento | Archivo |
|---|---|
| P-01 | `P01_resultados.txt` |
| P-02 | `P02_cuentas.txt` |
| P-03 | `P03_canal.txt` |
| P-04 | `P04_pruebas.txt` |
| P-05 | `P05_respaldos_admin.txt` |
| P-06 | `P06_componentes.txt` |

Los archivos se encuentran en `evidencias/`. Los papeles de trabajo, hallazgos y conclusiones se presentan en el documento de entrega del examen.

## Verificación de integridad

Desde la carpeta raíz, ejecutar en Git Bash:

```bash
sha256sum -c evidencias/SHA256SUMS.txt
```

El archivo `SELLADO.txt` registra la fecha y hora del sellado.

## Ejecución local

Con Docker Desktop abierto:

```bash
docker compose up -d --wait
```

Antes de realizar cualquier prueba, leer la autorización y seguir los procedimientos del examen.

Al finalizar:

```bash
docker compose down
```

## Versión de entrega

La etiqueta [examen-u3](https://github.com/LuzkalidGM/si084-informe-clinica/tree/examen-u3) identifica la versión entregada.

Este README se incorpora como documentación posterior en `main`.
