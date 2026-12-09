# Organizador de correos: reglas de clasificación

Aplicación web para administrar las **reglas que deciden a qué carpeta va cada correo entrante** de una empresa. Cada regla relaciona un remitente con una carpeta de destino, y la app guarda la carpeta que el sistema sugiere y la que la persona confirma. Está pensada para alimentar flujos de automatización con n8n.

Desarrollado durante mi pasantía en Latinpymes.

## Qué hace

- **Tabla de reglas** por usuario: correo del cliente, carpeta de destino, asunto, observaciones, carpeta sugerida, confirmación de la sugerencia y carpeta elegida.
- **Crear y editar reglas**, y activarlas o desactivarlas.
- **Importar reglas desde Google Sheets:** sube el CSV exportado o pega su contenido.
- **Cuentas de usuario** con registro, inicio de sesión, verificación de correo y perfil. Cada usuario ve solo sus reglas.

## Tecnologías

| Capa | Herramientas |
|---|---|
| Backend | PHP 8.2+, Laravel 12, Laravel Sanctum |
| Frontend | Vue 3, Inertia.js 2, PrimeVue, Tailwind CSS |
| Base de datos | SQLite por defecto (configurable a MySQL) |
| Herramientas | Vite, Composer, npm |

## Cómo correrlo

Requisitos: PHP 8.2+, Composer y Node.js.

```bash
git clone https://github.com/CesarMotta-dev/organizador-latinpyme.git
cd organizador-latinpyme
composer setup     # instala dependencias, crea .env, genera la clave y migra
composer dev       # servidor de Laravel + Vite
```

La aplicación queda en `http://localhost:8000`. Crea una cuenta desde **Register** para entrar al panel de reglas.

## Estructura

```
app/Models/EmailRule.php        Regla de clasificación
routes/web.php                  Rutas del panel y la importación de reglas
resources/js/Pages/Dashboard.vue  Tabla de reglas y formulario de importación
database/migrations/            Tablas de usuarios y de reglas
```

## Autor

[César Bedoya](https://github.com/CesarMotta-dev)
