<div align="center">

# Polla El Fénix

Aplicación web para administrar las jugadas de una polla de números: registro de jugadores y jugadas, carga de los resultados del día, cálculo de aciertos y reparto de los potes entre los ganadores.

[![Ver sitio](docs/badges/ver-sitio-apuestaselfenix.svg)](https://apuestaselfenix.netlify.app)

![HTML5](docs/badges/html5.svg)
![Tailwind CSS](docs/badges/tailwind-css.svg)
![JavaScript](docs/badges/javascript.svg)
![Supabase](docs/badges/supabase.svg)

</div>

## Acerca del proyecto

El sistema maneja dos modalidades de juego: **Polla**, de 6 números, y **Micro**, de 3 números. El administrador inicia sesión, registra las jugadas de cada jugador, selecciona los números ganadores del día y el sistema calcula los aciertos, los ganadores y el premio que le corresponde a cada uno según el pote diario y el semanal. Los resultados se publican en una página aparte para que los jugadores los consulten.

## Funcionalidades

- Tablas de jugadas para Polla y Micro, editables directamente con doble clic y con navegación por teclado (Tab y flechas).
- Autocompletado de nombres de jugadores, con prioridad a los que empiezan por lo escrito y un máximo de 7 sugerencias. Los nombres nuevos se guardan automáticamente.
- Selección de los números ganadores del día, conteo de aciertos y cálculo del premio por ganador.
- Manejo de potes diario y semanal.
- Página pública de resultados e inicio de sesión para el administrador.

## Tecnologías

| Tecnología | Uso |
|---|---|
| HTML5 | Estructura de las páginas de administración, resultados e inicio de sesión |
| Tailwind CSS | Estilos y diseño adaptable |
| JavaScript | Lógica de jugadas, autocompletado, aciertos y potes |
| Supabase | Base de datos y autenticación |
| Netlify | Despliegue |

## Estructura del proyecto

```
polla_el_fenix/
├── index.html           Panel de administración de jugadas
├── main.js              Tablas, autocompletado, navegación por teclado, aciertos y potes
├── resultados.html      Página pública de resultados del día
├── resultados.js        Carga y muestra de resultados y ganadores
├── login.html           Inicio de sesión
├── login.js             Lógica del formulario de inicio de sesión
├── auth.js              Control de la sesión del administrador
├── config.js            Configuración general
├── supabase-config.js   Conexión con Supabase
└── supabase-schema.sql  Tablas: jugadores, jugadas, resultados, marcadores y potes
```

## Autores

Desarrollado por **Sneider Araque** y **Rúbel Maneiro**.

[![GitHub](docs/badges/github-sneider22.svg)](https://github.com/Sneider22)
[![GitHub](docs/badges/github-rmaneiro28.svg)](https://github.com/rmaneiro28)
