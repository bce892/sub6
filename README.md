# Sub6

**Sub6** es una app móvil (Flutter) para tiradores deportivos. Permite registrar
tiradas, gestionar el catálogo de armas, munición y clubs, controlar costes y
**puntuar dianas automáticamente a partir de una foto**, con visión artificial
que funciona **100 % offline**.

## ¿Para qué sirve?

- **Registro de tiradas:** club, arma, munición, técnica/modalidad y costes.
- **Catálogo personal:** armas, munición y clubs reutilizables entre tiradas.
- **Control de costes:** coste por tirada y por diana.
- **Puntuación automática:** se fotografía la diana y el motor de visión detecta
  los impactos y calcula la puntuación (OpenCV vía
  [`dartcv4`](https://pub.dev/packages/dartcv4), ejecutado en un `Isolate`).
- **Local-first:** todos los datos viven en SQLite en el dispositivo; la app
  funciona sin conexión.

## Contribuir

Si Sub6 te resulta útil y quieres apoyar su desarrollo, puedes contribuir
económicamente con una propina (*tip*) desde la web:

👉 [https://www.sub6.es/es/#support](https://www.sub6.es/es/#support)

¡Gracias por tu apoyo!


