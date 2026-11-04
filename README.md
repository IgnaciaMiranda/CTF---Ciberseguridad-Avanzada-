# Resolución de Desafíos CTF — Ethical Hacking

Repositorio de entrega final con la documentación técnica de la resolución de **6 desafíos independientes de Capture The Flag (CTF)**, desarrollados en el marco de la asignatura de Ciberseguridad / Ethical Hacking. Cada desafío fue resuelto, documentado y respaldado con evidencias siguiendo estrictamente la **Pauta de Resolución de Desafío CTF** entregada por el docente.

> **Importante:** todas las actividades, técnicas y herramientas descritas en este repositorio fueron aplicadas exclusivamente sobre los entornos de laboratorio autorizados para cada desafío (servicios locales en `127.0.0.1`/`localhost`, sitios de práctica provistos por el curso y archivos entregados por el docente). Ninguna técnica aquí documentada debe aplicarse sobre sistemas, redes o servicios de terceros sin autorización expresa.

---

## Tabla de contenidos

- [Estructura del repositorio](#-estructura-del-repositorio)
- [Resumen general de los desafíos](#-resumen-general-de-los-desafíos)
- [Requisitos previos / entorno de trabajo](#-requisitos-previos--entorno-de-trabajo)
- [Cómo leer cada informe](#-cómo-leer-cada-informe)
- [Guía: subir este proyecto a GitHub](#-guía-subir-este-proyecto-a-github)
- [Aspectos éticos y legales](#-aspectos-éticos-y-legales)

---

## Estructura del repositorio

```
CTF-Resolucion/
├── README.md                              # Este documento
├── Desafio_01/
│   ├── Informe_CTF_Desafio_01.docx        # NetCat — Conexión a servicio CTF por socket TCP
│   └── evidencias/
│       └── evidencia_01_consola.txt
├── Desafio_02/
│   ├── Informe_CTF_Desafio_02.docx        # Análisis estático de binario (strings / ELF)
│   └── evidencias/
│       └── evidencia_01_consola.txt
├── Desafio_03/
│   ├── Informe_CTF_Desafio_03.docx        # Cracking de contraseña ZIP (John the Ripper)
│   └── evidencias/
│       ├── captura_01_contraseña_zip.png
│       └── captura_02_nota_descifrada.png
├── Desafio_04/
│   ├── Informe_CTF_Desafio_04.docx        # Captura de credenciales con Wireshark
│   └── evidencias/
│       ├── captura_01_filtro_post.png
│       └── captura_02_follow_http_stream.png
├── Desafio_05/
│   ├── Informe_CTF_Desafio_05.docx        # Bypass de autenticación — Inyección SQL con Burp Suite
│   └── evidencias/
│       ├── captura_01_formulario_login.png
│       ├── captura_02_intercept_burp.png
│       ├── captura_03_inyeccion_sqli.png
│       └── captura_04_acceso_concedido_flag.png
└── Desafio_06/
    ├── Informe_CTF_Desafio_06.docx        # ORION-7 — Enumeración web y escalación por fragmentos
    └── evidencias/
        ├── captura_01_codigo_fuente_index.png
        ├── captura_02_comentario_flag_senuelo.png
        ├── captura_03_gobuster_enumeracion.png
        └── captura_04_fragmento1_403.png
```

Cada informe `Informe_CTF_Desafio_XX.docx` desarrolla, en el orden: portada, introducción, análisis inicial, herramientas utilizadas, metodología de resolución (con comandos exactos), evidencias, uso de pistas, obtención de la FLAG, análisis del proceso, análisis ético y conclusiones.

---

## 🧩 Resumen general de los desafíos

| # | Desafío | Técnica principal | Herramientas clave | FLAG obtenida |
|---|---|---|---|---|
| 01 | **NetCat** | Escaneo de puertos y diálogo manual por TCP con un servicio propio del reto | `nc` (NetCat), Python | `FLAG{consulta_el_servicio_2026}` |
| 02 | **Análisis de binario (strings)** | Análisis estático de un ejecutable ELF, descarte de señuelos | `file`, `strings`, `grep` | `FLAG{STRINGS_ENCONTRO_LA_EVIDENCIA}` |
| 03 | **HashCat / John the Ripper** | Extracción de hash y cracking de contraseña ZIP por diccionario | `zip2john`, `john` (rockyou.txt) | Contraseña `Panda123` → nota confidencial revelada |
| 04 | **Wireshark** | Captura de tráfico y reconstrucción de flujo HTTP en texto claro | Wireshark (filtro `http.request.method == "POST"`, Follow HTTP Stream) | Credenciales `usuario=prueba` / `password=12345` |
| 05 | **Burp Suite** | Bypass de autenticación mediante inyección SQL | Burp Suite (Proxy/Intercept) | `CTF{PHP_SQLi_Byp4ss_M4st3r}` |
| 06 | **ORION-7** | Enumeración de directorios, decodificación Base64 y suplantación de User-Agent | `gobuster`, `curl`, `base64` | `FLAG{n4d4_3st4_0cult0}` |

---

## ⚙️ Requisitos previos / entorno de trabajo

- **Sistema operativo:** Kali Linux (o distribución equivalente orientada a pentesting).
- **Herramientas utilizadas en el conjunto de desafíos:**
  - `netcat` (`nc`)
  - `python3`
  - `file`, `strings`, `grep` (binutils / coreutils)
  - `john` (John the Ripper) + `zip2john`
  - Diccionario `rockyou.txt`
  - `wireshark`
  - `gobuster`
  - `curl`
  - `base64` (coreutils)
  - **Burp Suite** (Community Edition) configurado como proxy del navegador
- **Entorno de red:** todos los servicios objetivo se ejecutaron en `127.0.0.1` / `localhost`, dentro del laboratorio provisto por el curso, o en sitios de práctica entregados específicamente para cada desafío.
- **Lector de documentos:** Microsoft Word o LibreOffice Writer para visualizar los informes `.docx`.

---

## Cómo leer cada informe

1. Comience revisando la **Pauta_Resolucion_Desafio_CTF.docx** en la raíz del repositorio para conocer los criterios de evaluación aplicados.
2. Ingrese a la carpeta `Desafio_XX/` del desafío de interés.
3. Abra `Informe_CTF_Desafio_XX.docx`: contiene el desarrollo completo del punto 1 al 11 de la pauta.
4. Consulte la carpeta `evidencias/` de cada desafío para ver las capturas de pantalla en resolución original referenciadas por el informe (o la transcripción de consola, en los desafíos resueltos íntegramente por línea de comandos).

---

## Guía: subir este proyecto a GitHub

A continuación se detallan los pasos para inicializar este proyecto como repositorio Git y publicarlo en GitHub mediante terminal.

### 1. Crear el repositorio remoto en GitHub

Ingrese a [github.com](https://github.com), cree un **nuevo repositorio** (por ejemplo `CTF-Resolucion`) y **no** lo inicialice con README, `.gitignore` ni licencia (ya que estos archivos se subirán desde el equipo local).

### 2. Inicializar el repositorio local

Desde una terminal, ubicado dentro de la carpeta `CTF-Resolucion/` (la raíz de este proyecto):

```bash
cd CTF-Resolucion
git init
```

### 3. Agregar los archivos al área de staging

```bash
git add .
```

### 4. Crear el primer commit

```bash
git commit -m "Entrega final: resolución documentada de 6 desafíos CTF"
```

### 5. Vincular el repositorio local con el remoto de GitHub

Reemplace `usuario` y `nombre-del-repo` por los datos reales de su repositorio:

```bash
git remote add origin https://github.com/usuario/nombre-del-repo.git
```

### 6. Renombrar la rama principal (si corresponde) y subir el proyecto

```bash
git branch -M main
git push -u origin main
```

### 7. Verificación

Ingrese nuevamente a su repositorio en GitHub y confirme que la estructura de carpetas (`Desafio_01` a `Desafio_06`, cada una con su informe `.docx` y su carpeta `evidencias/`) se haya subido correctamente.

> **Sugerencia:** si los archivos `.docx` o las imágenes son pesados y GitHub le solicita autenticación, utilice un **Personal Access Token (PAT)** en lugar de su contraseña de cuenta al hacer `git push`, siguiendo las instrucciones oficiales de GitHub para autenticación por HTTPS.

### Comandos útiles para actualizaciones posteriores

```bash
git add .
git commit -m "Descripción breve del cambio"
git push
```

---

## Aspectos éticos y legales

Todos los desafíos documentados en este repositorio fueron resueltos exclusivamente dentro de **entornos de laboratorio autorizados** (servicios locales, archivos y sitios de práctica entregados por el docente), con fines estrictamente académicos. Las técnicas de Ethical Hacking aquí descritas —escaneo de puertos, análisis de binarios, cracking de contraseñas, captura de tráfico, inyección SQL y enumeración web— **no deben replicarse sobre sistemas, redes o servicios de terceros sin autorización expresa**, ya que dicha aplicación no autorizada puede constituir un delito informático según la legislación vigente. Cada informe individual incluye, en su punto 10 ("Análisis ético"), una reflexión específica sobre el uso responsable de las técnicas aplicadas en ese desafío.

---

*Actividad académica — Resolución de desafíos CTF.*
