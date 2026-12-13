# Aprendo en casa

App web (un solo `index.html`, publicada en GitHub Pages: https://pablodanielmarino17.github.io/ingles-virginia/) para que las hijas de Pablo estudien cualquier materia. Empezó como app de inglés para Virginia y se generalizó.

## Qué hace

- Se carga la actividad con fotos (cámara o galería, varias) o escribiendo uno o varios temas; la app identifica la materia.
- Dos caminos: mini clase guiada (un concepto por vez, con dibujo, pregunta, pista y siguiente paso; botón "No entendí la explicación" que la repite más simple) y evaluación de 5 ejercicios con devolución después de cada respuesta (botón "No entiendo el tema" que salta a la clase).
- Respuestas por voz o escritas. Usa Gemini con la clave gratuita de AI Studio, que se pega una vez y queda guardada en el teléfono (nunca en el repo).

## Cómo verificar antes de entregar

1. Abrir la página publicada después del cambio (Pages tarda uno o dos minutos) y recorrer el flujo tocado: cargar un tema, pedir la clase y hacer al menos un ejercicio.
2. Revisar la consola del navegador: sin errores.
3. Probarla en tamaño celular, que es donde la usan.

## Errores aprendidos

- Gemini a veces devuelve JSON con barras invertidas inválidas: hay que repararlo y reintentar.
- Un modelo que se cuelga arruina la clase: cada modelo tiene tiempo límite (45 segundos) y se prueba primero el más rápido (Flash-Lite). Se sacó un modelo que se colgaba.
- Hay que pedirle a Gemini ortografía con tildes y que no repita saludos.

## Cómo trabajar en este repo

Pablo no es programador y suele escuchar las respuestas en voz alta: hablarle simple, sin jerga.

1. Plan primero: antes de tocar código, contarle en pocas líneas qué se va a cambiar y acordarlo; después hacerlo de una sola vez.
2. Autoverificar con los pasos de arriba antes de entregar.
3. Memoria viva: cuando algo sale mal o Pablo corrige un error, sumar la lección en "Errores aprendidos" en el mismo commit.
4. Rigor: si una solución sale mediocre o se van acumulando parches, proponer rehacer esa parte de cero.
