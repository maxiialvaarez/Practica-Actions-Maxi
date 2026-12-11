# ACT08 – GITHUB ACTIONS
## Automatiza tu repositorio personal con GitHub Actions

**Curso:** CFGS DAW1  
**Módulo:** Sistemas Informáticos  
**Tema:** GitHub Actions

## 1. Preparación

El primer paso es crear un repositorio personal en GitHub llamado:

`Practica-Actions-MaxiAlvarez`

Dentro del repositorio se deben crear dos archivos:

- README.md
- ENUNCIAT.md

También se debe crear la carpeta `.github/workflows/`, donde se guardarán los cuatro archivos YAML de los workflows.

La rama principal será `main`, que se utilizará como rama estable.

Para cada reto se creará una rama nueva:

- actions/01-manual
- actions/02-check-readme
- actions/03-markdownlint

Después se abrirá una Pull Request (PR) desde cada rama hacia `main`.

## 2. Workflow inicial (00-comprova-repo)

Se crea el archivo:

`.github/workflows/00-comprova-repo.yml`

Este workflow sirve para comprobar que el repositorio contiene los archivos básicos necesarios.

**Código:**

```yaml
name: Comprobación básica del repositorio

on:
  pull_request:
    branches: [main]

jobs:
  documents:
    runs-on: ubuntu-latest
    steps:
      - name: Obtener los archivos
        uses: actions/checkout@v6

      - name: Comprobar los archivos básicos
        run: |
          test -f README.md
          test -f ENUNCIAT.md
```

Este workflow se ejecuta cuando se crea o actualiza una Pull Request hacia la rama `main`. Comprueba que existen los archivos README.md y ENUNCIAT.md.

## 3. Reto 1: Ejecutar un workflow manualmente (01-manual)

Se crea el archivo:

`.github/workflows/01-manual.yml`

**Código:**

```yaml
name: Ejecución manual

on:
  workflow_dispatch:

jobs:
  mensaje:
    runs-on: ubuntu-latest
    steps:
      - name: Mostrar mensaje
        run: echo "Workflow ejecutado correctamente"

      - name: Mostrar usuario y rama
        run: |
          echo "Ejecutado por: ${{ github.actor }}"
          echo "Rama: ${{ github.ref_name }}"
```

Este workflow permite ejecutar una acción manualmente desde la pestaña Actions de GitHub mediante el botón Run workflow.

Muestra un mensaje de confirmación y también indica qué usuario lo ha ejecutado y en qué rama.

## 4. Reto 2: Comprobar el README (02-check-readme)

Se crea el archivo:

`.github/workflows/02-check-readme.yml`

**Código:**

```yaml
name: Comprobar README

on:
  push:
    branches:
      - '**'

jobs:
  check-readme:
    runs-on: ubuntu-latest
    steps:
      - name: Obtener los archivos
        uses: actions/checkout@v6

      - name: Comprobar que README no está vacío
        run: |
          test -s README.md

      - name: Comprobar que tiene un título principal
        run: |
          grep -q '^# ' README.md
```

Este workflow se ejecuta cada vez que se suben cambios a una rama.

Comprueba dos cosas:
- Que el archivo README.md no esté vacío.
- Que contenga un título principal que empiece por `#`.

Si alguna de estas comprobaciones falla, el workflow mostrará un error.

## 5. Reto 3: Revisar el formato Markdown (03-markdownlint)

Se crea el archivo:

`.github/workflows/03-markdownlint.yml`

**Código:**

```yaml
name: Markdownlint

on:
  pull_request:
    branches:
      - main

permissions:
  contents: read
  pull-requests: read

jobs:
  markdownlint:
    runs-on: ubuntu-latest
    steps:
      - name: Obtener los archivos
        uses: actions/checkout@v6

      - name: Revisar archivos Markdown
        uses: DavidAnson/markdownlint-cli2-action@v25
```

Este workflow revisa automáticamente el formato de los archivos Markdown cuando se crea o actualiza una Pull Request hacia `main`.

Utiliza Markdownlint para detectar errores de formato, como problemas con los encabezados, espacios o listas.

Si encuentra errores, hay que corregirlos y volver a comprobar que el workflow termina correctamente.

Después de fusionar esta PR, se crea otra rama de prueba desde `main`, se modifica un archivo Markdown y se abre una nueva Pull Request para comprobar que funciona.

## 6. Documentación y uso de la IA

Para crear los workflows se ha utilizado ChatGPT como herramienta de ayuda para generar y comprender los códigos YAML.

Se han tenido en cuenta los siguientes aspectos:

- **push:** ejecuta un workflow cuando se suben cambios al repositorio.
- **pull_request:** ejecuta un workflow cuando se crea o actualiza una Pull Request.
- **workflow_dispatch:** permite ejecutar un workflow manualmente.
- **actions/checkout:** permite obtener los archivos del repositorio para poder trabajar con ellos.
- **GITHUB_TOKEN:** se deben utilizar únicamente los permisos necesarios para cada workflow.

Se han utilizado estos workflows para automatizar las comprobaciones del repositorio y detectar posibles errores.

## 7. Entrega y comprobaciones

Para demostrar que la actividad funciona correctamente, se deben incluir capturas de pantalla de:

1. El repositorio de GitHub y la rama principal `main`.
2. La carpeta `.github/workflows/` con los cuatro archivos YAML.
3. Las Pull Requests de cada reto, mostrando la rama de origen, la rama de destino y el resultado de los checks.
4. La ejecución manual del primer reto.
5. Las ejecuciones correctas de los retos 2 y 3.
6. Los prompts utilizados con IA y una breve explicación de cada workflow.
