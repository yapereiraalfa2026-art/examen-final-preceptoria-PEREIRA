# Examen final – Informática
**Instituto Alfa · Tecnicatura Superior en Preceptoría**

---

## 1. Qué tenés que lograr

Armar, dentro de este repositorio, el dossier del caso *Convivencia digital en 3.º A* con tres herramientas: **Perplexity** (investigación), **NotebookLM** (síntesis e informe) y **Gamma** (presentación).

**Se evalúa únicamente lo que quede en tu repositorio.**

## 2. Antes de empezar

1. Leé el caso: [`caso/enunciado.md`](caso/enunciado.md)
2. Los datos del caso están en [`caso/datos_base.md`](caso/datos_base.md).
3. Tu consigna está en [`caso/consigna.md`](caso/consigna.md).

**Herramientas permitidas:** GitHub, Perplexity, NotebookLM (Gemini), Gamma y Word (para visualizar lo realizado y mejorar de ser necesario).

**Reglas:** Los enlaces deben estar en modo "cualquier persona con el enlace puede ver". Probalos en una pestaña de incógnito.

## 3. Paso a paso

### Etapa 0 · Preparación
1. Hacé clic en **Use this template → Create a new repository**. Nombre: `examen-final-preceptoria-APELLIDO`. Visibilidad: **Public**.
2. Completá `00-estudiante.md`.
3. **Commit:** `etapa 0: datos del estudiante`

### Etapa 1 · Investigación con Perplexity
1. Abrí un hilo nuevo en Perplexity y hacé las **3 búsquedas** de tu consigna, una a continuación de la otra en el mismo hilo.
2. Hacé clic en **Compartir** y copiá el enlace del hilo.
3. En `01-investigacion/fuentes.md`, pegá el enlace debajo del título y anotá, en cada búsqueda, la pregunta que hiciste y el dato obtenido.
4. **Commit:** `etapa 1: investigación en Perplexity`

### Etapa 2 · Síntesis con NotebookLM
1. Creá un cuaderno nuevo en NotebookLM y cargá como fuentes:
   - la investigación de Perplexity (probá con el enlace compartido; si NotebookLM no puede leerlo, pegá el texto de las respuestas como *Texto copiado*);
   - el contenido de `caso/datos_base.md`, pegado como *Texto copiado*.
2. Pedile a NotebookLM que arme la síntesis en un archivo .docx, siguiendo las indicaciones de `01-investigacion/sintesis.md`, y subilo a la carpeta `01-investigacion` únicamente.
3. **Commit:** `etapa 2: síntesis en NotebookLM`

### Etapa 3 · Informe con NotebookLM
1. En el mismo cuaderno, escribí un prompt que le pida a NotebookLM redactar el informe con la estructura que figura en `informe/estructura-informe.md`.
2. Guardá el resultado como archivo .docx (podés abrirlo en Word para verlo y mejorarlo) y subilo a la carpeta `informe` únicamente.
3. **Commit:** `etapa 3: informe`

### Etapa 4 · Presentación en Gamma
1. Generá en Gamma la presentación a partir del texto de tu informe (5 láminas, estructura en `04-presentacion/enlace-gamma.md`).
2. Pegá el enlace público en `04-presentacion/enlace-gamma.md`.
3. **Commit:** `etapa 4: presentación`

## 4. Cómo se evalúa

Se aplica la rúbrica de Informática de la Tecnicatura Superior en Preceptoría. Cada criterio se valora en 4 niveles (Excelente, Bueno, Regular y Deficiente) y la nota final es el promedio ponderado.

| Criterio | Peso | Dónde se evidencia en este examen |
|---|---|---|
| 1. Conocimientos técnicos y aplicación práctica | 40 % | Uso de Perplexity, NotebookLM, Gamma y GitHub; archivos en la carpeta correcta; enlaces que abren; coherencia entre investigación, síntesis, informe y presentación |
| 2. Comunicación y uso de macro habilidades | 30 % | Claridad y calidad del informe, la síntesis y la presentación; comprensión de la consigna |
| 3. Trabajo colaborativo y actitud profesional | 20 % | Entregas completas, lenguaje respetuoso hacia los estudiantes y familias, y documentos comprensibles para que otro integrante del equipo pueda usarlos |
| 4. Aplicación en el rol de preceptor | 10 % | Pertinencia de los hallazgos y de la recomendación para el trabajo del preceptor |
