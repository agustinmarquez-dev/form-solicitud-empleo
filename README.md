# Formulario de solicitud de empleo

Aplicación web de postulación laboral para locales gastronómicos. La persona elige primero la vía de postulación —locales o fábricas— y el sistema guía la postulación para locales a través de cuatro etapas, calcula un perfil de manera interna y registra los datos en Supabase.

El proyecto está hecho con HTML, CSS y JavaScript nativo: no requiere instalación de paquetes ni proceso de compilación.

## Características

- Formulario guiado en cuatro etapas: datos personales, disponibilidad, experiencia y autoevaluación.
- Pantalla inicial para elegir entre postulación a locales y postulación a fábricas.
- Confirmación previa que informa que cada persona debe continuar por una única vía de postulación.
- Acceso independiente al [formulario de postulación a fábricas](https://forms.gle/Sx6c7mcYjBYr3SpU7).
- Validación de los datos requeridos antes de avanzar.
- Listas de barrios y localidades dinámicas según la zona elegida.
- Cuestionario de 12 afirmaciones con cálculo de puntaje y perfil interno.
- Guardado automático del progreso en el navegador durante 24 horas.
- Prevención local de envíos duplicados por correo electrónico.
- Envío de postulaciones a Supabase mediante su API REST.
- Pantalla final con acceso a la [documentación para postulantes](https://sites.google.com/view/postulantes-seleccion/documentacion).
- Diseño responsive con tema claro, optimizado para celular, tablet y escritorio.

## Tecnologías

- HTML5
- CSS3
- JavaScript nativo (ES6+)
- [Supabase](https://supabase.com/) para persistencia de postulaciones

## Estructura del proyecto

```text
.
├── assets/
│   ├── fonts/
│   │   ├── bricolage-grotesque.ttf
│   │   └── dm-sans.ttf
│   └── img/
│       ├── extremas-logo.jpg
│       └── sabores-logo.jpg
├── app.js          # lógica del formulario, validaciones y envío
├── index.html      # estructura y contenido de las pantallas
├── styles.css      # sistema visual y diseño responsive
└── README.md
```

Los archivos terminados en `-old` son versiones anteriores que se conservan como referencia y no forman parte de la aplicación activa.

## Ejecutar localmente

1. Cloná el repositorio.

   ```bash
   git clone <URL_DEL_REPOSITORIO>
   cd form-solicitud-empleo-main
   ```

2. Abrí `index.html` en el navegador. Para una experiencia local más consistente, iniciá un servidor estático:

   ```bash
   python3 -m http.server 8000
   ```

3. Visitá `http://localhost:8000`.

No se necesitan dependencias ni archivos de entorno para visualizar la interfaz. Al abrirla, elegí la vía de postulación; la opción de locales muestra el formulario principal y la opción de fábricas abre el Google Form correspondiente.

## Configuración de datos

La configuración principal se encuentra al inicio de [`app.js`](./app.js):

- `supabaseUrl`: URL del proyecto Supabase.
- `supabaseKey`: clave pública `anon` utilizada por el frontend.
- `storageKey` y `emailsKey`: claves usadas en `localStorage`.
- `draftTTL`: duración del borrador guardado, actualmente 24 horas.

La aplicación inserta los registros en la tabla `postulaciones`. Si usás otro proyecto de Supabase, actualizá la URL y la clave pública, y asegurate de crear la tabla y sus políticas correspondientes.

> **Seguridad:** no uses una clave `service_role` en el navegador. La tabla debe contar con políticas RLS que permitan únicamente las operaciones necesarias desde el cliente.

## Personalización

| Necesidad | Archivo a editar |
| --- | --- |
| Textos, pantalla de elección, confirmación y enlaces | `index.html` |
| Colores, tipografía, modal y comportamiento responsive | `styles.css` |
| Zonas, localidades, preguntas, puntajes, perfiles y navegación del modal | `app.js` |
| Logos e imágenes | `assets/img/` |
| Tipografías locales | `assets/fonts/` |

Para agregar o editar localidades, modificá el objeto `LOCALIDADES` en `app.js`. Las zonas que requieren una selección adicional se definen en `ZONAS_CON_UBICACION`.

## Flujo de una postulación

1. La persona elige postularse a locales o a fábricas.
2. Confirma que continuará por una única vía de postulación.
3. Para fábricas, se abre el Google Form de producción.
4. Para locales, completa sus datos, disponibilidad, experiencia y autoevaluación.
5. La aplicación calcula el puntaje, asigna un perfil interno y envía el registro a Supabase.
6. Se muestra el siguiente paso para completar la documentación requerida.

## Estado del proyecto

Aplicación web estática lista para publicar en cualquier hosting que sirva archivos HTML, CSS y JavaScript.
