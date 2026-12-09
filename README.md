# MeteoChile Forecast Integration for Home Assistant

![HACS Valid](https://img.shields.io/badge/HACS-Custom-orange.svg)

> **Repositorio histórico.** Esta integración solo recibe correcciones. Las funciones nuevas (pronóstico día y noche, temperatura actual real desde una estación, más sensores) estarán en la integración unificada [joasssko/meteochile](https://github.com/joasssko/meteochile).

Esta es una integración personalizada (Custom Integration) para Home Assistant que crea una entidad de clima (`weather`) con el pronóstico para los siguientes 3 a 5 días, utilizando los datos oficiales proporcionados por la Dirección Meteorológica de Chile (MeteoChile).

## Características

- Entidad de Clima (`weather`) nativa de Home Assistant.
- Pronóstico diario para 5 días a partir de mañana (temperaturas máximas, mínimas, estado del clima y descripción detallada). La condición actual corresponde al pronóstico para el resto del día; la entidad no informa temperatura actual.
- Mapeo inteligente del estado del tiempo basado en la prioridad del clima del día.
- **Sin necesidad de claves de API**: obtiene los datos del archivo de pronóstico público oficial.
- Permite configurar múltiples ciudades.
- Selección interactiva de la ciudad en la lista desplegable durante la instalación.

## Instalación a través de HACS

Esta integración es compatible con HACS (Home Assistant Community Store).

1. Ve a HACS en tu panel de Home Assistant.
2. Selecciona **Integraciones**.
3. Haz clic en los tres puntos (menú) en la esquina superior derecha y selecciona **Repositorios Personalizados (Custom repositories)**.
4. Agrega la URL de este repositorio (`https://github.com/joasssko/meteochile_forecast`) y selecciona la categoría **Integration**.
5. Haz clic en **Agregar**.
6. Busca "MeteoChile Forecast" (o "Pronóstico del tiempo en Chile") en HACS y dale a **Descargar**.
7. ¡Reinicia tu Home Assistant!

## Configuración

Una vez instalada la integración y reiniciado Home Assistant:

1. Ve a **Ajustes** > **Dispositivos y Servicios** > **Añadir Integración**.
2. Busca **MeteoChile Forecast**.
3. Selecciona tu **Ciudad** en la lista desplegable de ciudades.
4. ¡Listo! Se creará la entidad de clima correspondiente a la ciudad seleccionada con el pronóstico diario.

Puedes repetir este proceso para agregar tantas ciudades de Chile como desees.
