<div align="center">

# Polla El Fénix

Aplicación web para administrar las jugadas de una polla de números: registro de jugadores y jugadas, carga de los resultados del día, cálculo de aciertos y reparto de los potes entre los ganadores.

[![Ver sitio](https://img.shields.io/badge/Ver_sitio-apuestaselfenix-E8590C?style=for-the-badge&logo=netlify&logoColor=white)](https://apuestaselfenix.netlify.app)

![HTML5](https://img.shields.io/badge/HTML5-0D233A?style=for-the-badge&logo=html5&logoColor=E34F26)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0D233A?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8)
![JavaScript](https://img.shields.io/badge/JavaScript-0D233A?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![Supabase](https://img.shields.io/badge/Supabase-0D233A?style=for-the-badge&logo=supabase&logoColor=3ECF8E)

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

## Uso

1. Crea las tablas en Supabase con `supabase-schema.sql` y coloca tus credenciales en `supabase-config.js`.
2. Abre `login.html` en el navegador e inicia sesión.
3. Registra las jugadas desde **Agregar nueva jugada** o directamente en las tablas, y gestiona los jugadores desde **Gestionar jugadores**.
4. Al final del día, selecciona los resultados para calcular los ganadores y consúltalos en `resultados.html`.

## Autores

Desarrollado por **Sneider Araque** y **Rúbel Maneiro**.

[![GitHub](https://img.shields.io/badge/GitHub-Sneider22-0D233A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sneider22)
[![GitHub](https://img.shields.io/badge/GitHub-rmaneiro28-0D233A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rmaneiro28)
