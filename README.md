# Reto 1: Conversor Inteligente de Monedas

## Integrantes

- Julieth Rojas
- Rubén Carreño


# Objetivo

Desarrollar un workflow en n8n que consulte automáticamente la tasa de cambio del dólar estadounidense (USD), procese la información obtenida mediante una API pública, compare el valor con el registro anterior, calcule el porcentaje de variación y envíe el resultado automáticamente mediante Telegram.

---

# Explicación del problema

En la actualidad muchas personas necesitan consultar diariamente la tasa de cambio del dólar para realizar compras, inversiones o transacciones internacionales. Realizar esta consulta manualmente consume tiempo y puede generar errores.

Para solucionar este problema se desarrolló un workflow utilizando n8n que automatiza completamente el proceso. El sistema consulta la tasa de cambio mediante una API pública, procesa la información utilizando JavaScript, compara la tasa actual con la anterior para identificar si subió o bajó y finalmente envía el resultado mediante un bot de Telegram.

Esta automatización permite recibir información actualizada sin necesidad de realizar consultas manuales.

---

# Investigación realizada

## ¿Qué es n8n?

n8n es una herramienta de automatización de procesos que permite conectar diferentes aplicaciones mediante workflows. Cada workflow está compuesto por nodos que ejecutan tareas específicas.

Entre sus principales ventajas se encuentran:

- Automatización de tareas repetitivas.
- Integración con cientos de aplicaciones.
- Consumo de APIs REST.
- Uso de lógica mediante condiciones.
- Procesamiento de datos utilizando JavaScript.

---

## ¿Qué es una API?

Una API (Application Programming Interface) es un mecanismo que permite la comunicación entre aplicaciones.

En este proyecto se utilizó una API pública para obtener la tasa de cambio del dólar estadounidense frente al peso colombiano.

---

## ¿Qué es JSON?

JSON (JavaScript Object Notation) es un formato utilizado para intercambiar información entre aplicaciones.

Ejemplo:

```json
{
    "base_code":"USD",
    "rates":{
        "COP":3356.15
    }
}
```

La respuesta de la API contiene la información de todas las monedas disponibles y posteriormente se selecciona únicamente la correspondiente al peso colombiano.

---

## ¿Qué es un Workflow?

Un Workflow es una secuencia organizada de tareas automatizadas.

En este proyecto el flujo realiza automáticamente los siguientes procesos:

- Ejecutarse a una hora determinada.
- Consultar la API.
- Obtener la tasa de cambio.
- Comparar la tasa con el registro anterior.
- Calcular el porcentaje de cambio.
- Tomar una decisión mediante un nodo IF.
- Enviar el resultado a Telegram.

---

# APIs utilizadas

## ExchangeRate API

API utilizada para consultar las tasas de cambio.

URL utilizada:

https://open.er-api.com/v6/latest/USD

Información obtenida:

- USD
- COP
- EUR
- GBP
- Más de 150 monedas disponibles.

---

## Telegram Bot API

Se utilizó un bot creado mediante BotFather para enviar automáticamente el resultado del workflow al usuario.

---

# Desarrollo paso a paso

## Paso 1. Schedule Trigger

Se agregó un nodo Schedule Trigger para ejecutar automáticamente el workflow todos los días en el horario programado.

Su función consiste en iniciar el flujo sin intervención del usuario.

![Schedule Trigger](image.png)

---

## Paso 2. HTTP Request

Se configuró un nodo HTTP Request utilizando el método GET.

La solicitud consulta la API pública ExchangeRate.

URL utilizada:

https://open.er-api.com/v6/latest/USD

La respuesta se recibe en formato JSON y contiene la tasa de cambio de múltiples monedas.

![HTTP ](image-1.png)

---

## Paso 3. Procesamiento con JavaScript

Después de obtener la respuesta de la API se agregó un nodo Code (JavaScript).

Este nodo realiza las siguientes tareas:

- Obtiene la tasa actual del peso colombiano.
- Guarda el valor consultado.
- Recupera la tasa registrada anteriormente.
- Calcula el porcentaje de variación.
- Determina si la tasa subió, bajó o permanece igual.
- Agrega un emoji según el resultado.
- Genera automáticamente la fecha de consulta.

Este procesamiento permite enriquecer la información antes de enviarla al usuario.



![JAVA SCRIPT](image-2.png)

---

## Paso 4. Nodo IF

Posteriormente se agregó un nodo IF.

Este nodo analiza el resultado obtenido en JavaScript para decidir qué camino debe seguir el workflow.

Gracias a este nodo es posible automatizar decisiones según las condiciones establecidas.

![NODO IF](image-3.png)

---

## Paso 5. Nodo Telegram

Finalmente se configuró un bot de Telegram mediante BotFather.

El nodo Telegram envía automáticamente un mensaje con la información procesada.

Ejemplo del mensaje:

💵 Conversor Inteligente de Monedas

📅 Fecha: 6 de julio de 2026

💲 Tasa actual:
3356.15 COP

📈 Estado:
Primer registro

📊 Variación:
0 %

El mensaje se envía automáticamente cada vez que el workflow es ejecutado.

![NODO TELEGRAM](image-4.png)

---

# Workflow completo

El workflow quedó conformado por los siguientes nodos:

```text
Schedule Trigger
        │
        ▼
HTTP Request
        │
        ▼
Code (JavaScript)
        │
        ▼
IF
        │
        ▼
Telegram
```

Cada nodo cumple una función específica dentro del proceso de automatización.
![WORKFLOW](image-5.png)

---

# Resultados obtenidos

Durante las pruebas realizadas el workflow funcionó correctamente.

Resultados obtenidos:

- Consulta automática de la API.
- Obtención correcta de la tasa de cambio.
- Procesamiento de la información utilizando JavaScript.
- Comparación con la tasa anterior.
- Cálculo del porcentaje de variación.
- Ejecución de lógica mediante un nodo IF.
- Envío automático de mensajes mediante Telegram.

El sistema logró automatizar completamente el proceso sin intervención del usuario.




![MI TELEGRAM](image-6.png)

# Mejoras implementadas

Además de cumplir los requisitos mínimos del reto, se implementaron las siguientes mejoras:

- Procesamiento de datos mediante JavaScript.
- Comparación entre la tasa actual y la anterior.
- Cálculo automático del porcentaje de cambio.
- Identificación de si la moneda subió, bajó o permaneció igual.
- Uso de emojis para mejorar la visualización del mensaje.
- Automatización mediante lógica condicional utilizando el nodo IF.

Estas mejoras permiten ofrecer información más completa y útil al usuario.

---

# Dificultades encontradas

Durante el desarrollo del proyecto se presentaron algunos inconvenientes:

- Configuración inicial del bot de Telegram.
- Obtención del Chat ID.
- Comprensión de la estructura JSON devuelta por la API.
- Uso de expresiones dentro de n8n.
- Implementación de la lógica en JavaScript.

Todos estos inconvenientes fueron solucionados mediante pruebas, documentación oficial y experimentación.

---

# Aprendizajes

Con este proyecto aprendimos a:

- Crear workflows utilizando n8n.
- Consumir APIs públicas.
- Interpretar respuestas JSON.
- Automatizar procesos.
- Programar lógica utilizando JavaScript.
- Implementar decisiones mediante nodos IF.
- Integrar Telegram con n8n.

---

# Conclusiones

El desarrollo de este proyecto permitió comprender el funcionamiento de la automatización de procesos mediante n8n y la integración con servicios externos utilizando APIs públicas.

También se fortalecieron conocimientos relacionados con solicitudes HTTP, procesamiento de datos en formato JSON, programación básica en JavaScript y automatización mediante lógica condicional.

La integración con Telegram permitió enviar información útil de forma automática, demostrando que herramientas como n8n facilitan la creación de soluciones eficientes para tareas repetitivas.

Finalmente, el proyecto cumplió con todos los requisitos propuestos en el reto e incorporó funcionalidades adicionales, como la comparación de tasas de cambio y el cálculo del porcentaje de variación, mejorando la utilidad y calidad de la automatización desarrollada.

---

# Bibliografía

- https://n8n.io/
- https://open.er-api.com/
- https://core.telegram.org/bots
- https://json.org/