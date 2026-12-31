# Tu propia IA, sin wifi

Guía de [Zima](https://www.instagram.com/soy.zima/) para tener una inteligencia artificial gratis dentro de tu computador. Cuando termina de descargarse, contesta sin internet.

Con botones para copiar: https://soyzima-guias.myzima-ai.workers.dev/ollama/

## Qué necesitas

- Un computador, no un celular: macOS 14 o más nuevo, o Windows 10 (22H2) o más nuevo.
- Unos 12 GB libres.
- Internet solo para la descarga.

## Los pasos

1. **Instala la app.** Descárgala de [ollama.com/download](https://ollama.com/download) y ábrela. No necesitas crear una cuenta: si te la pide, toca «No thanks, I'll use Ollama locally».
2. **Escoge un modelo que se descargue.** Toca el nombre del modelo, al lado de la flecha de enviar, escribe `gemma4:e2b` y selecciónalo. Los que tienen una nube funcionan por internet; los que tienen una flecha hacia abajo se guardan en tu computador.
3. **Escríbele «Hola» y espera.** Ahí empieza la descarga, de hasta 7,5 GB. Solo pasa una vez. Cuando te conteste, ya puedes apagar el wifi.

<img src="modelos.jpg" width="380" alt="Lista de modelos de Ollama: unos tienen una nube y otros una flecha de descarga">

## Pedidos para copiar

Un examen de práctica. Pega tus apuntes debajo:

```
Hazme un examen de práctica con estos apuntes: 3 preguntas cortas y, al final, las respuestas. Usa solo lo que dicen los apuntes.
```

Entender un contrato. Pega el texto del contrato debajo:

```
Explícame este contrato en palabras sencillas: cuánto pago al mes, qué me puede salir caro y cuándo debo avisar si me quiero ir. Usa solo lo que dice el contrato.
```

Busca cada dato en el contrato antes de firmar: la IA se equivoca a veces y no reemplaza a un abogado.

Preguntar por un PDF. Toca el botón +, escoge un PDF y escribe:

```
Explícame en una frase la parte de la renovación.
```

## Qué tan rápida es

La probé el 26 de diciembre de 2026 en un Mac con 24 GB de memoria, con el wifi apagado. El examen salió en 13 segundos con la IA ya abierta; en otra prueba tardó 26. El 30 de diciembre explicó un contrato corto, inventado, en 20 segundos, contando lo que tardó en abrirse el modelo. Con menos memoria puede tardar bastante más.

## Antes de confiar en ella

- Es más pequeña que ChatGPT o Claude y a veces se equivoca. En una prueba puso en una pregunta un dato que no estaba en los apuntes. Revisa siempre lo que te diga.
- Si quieres que todo se quede en tu computador, no escojas modelos con nube ni toques el ícono del globo, que busca en internet.
- Que funcione sin wifi no cambia las reglas. Si en tu universidad o tu trabajo la IA está prohibida, pregunta primero. No instales nada en un computador que no es tuyo sin permiso.

## Linux

```
curl -fsSL https://ollama.com/install.sh | sh
ollama run gemma4:e2b
```

## Borrar el modelo y recuperar espacio

En Terminal (Mac) o PowerShell (Windows):

```
ollama rm gemma4:e2b
```

La probé en Mac. Los pasos de Windows y Linux vienen de la [guía oficial](https://docs.ollama.com). Ollama y Gemma son proyectos de otras personas, con sus propias licencias; esta guía no está afiliada a ellos.
