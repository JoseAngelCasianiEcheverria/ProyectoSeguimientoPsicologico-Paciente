# Portal del paciente Mindjora

Aplicación Flutter web donde el paciente consulta sus sesiones, reserva citas
en los horarios libres de su psicólogo, lleva su diario, responde tests y
habla por chat. Incluye el registro del paciente, el portal del acompañante y
la matriz de permisos.

Es un cliente del backend compartido: **este repositorio no contiene
migraciones propias ni funciones de servidor**. Solo guarda en `sql/` las
migraciones del lado paciente que ya fueron aplicadas al proyecto de Supabase.

## Ficha

| Dato | Valor |
|------|-------|
| Dominio | `https://mindjora.me` |
| Repositorio | `ProyectoSeguimientoPsicologico-Paciente` |
| Entry point | `lib/main.dart` |
| Paquete Flutter | `mindjora_pacientes` |
| Backend | Supabase compartido (`ertrvlmjpcrjgfwqeglu`) |
| Despliegue | Render, **Docker** |
| Build | `tools/build_render.sh` dentro de la imagen |

## Flujo de uso

1. `main()` comprueba si queda una sesión de paciente y arranca en el panel o
   en el login.
2. El paciente puede entrar con correo y contraseña o crear cuenta con
   documento, teléfono y acompañante.
3. En el panel ve sus próximas sesiones, su agenda, su diario, sus tests y sus
   notificaciones.
4. La agenda solo ofrece los huecos que el psicólogo dejó libres en
   `disponibilidad`; la reserva es atómica mediante un RPC de la base.
5. El chat usa Realtime sobre `mensaje_chat`.
6. El acompañante tiene su propio portal y la matriz de permisos decide qué
   puede ver.

El modo demo permite recorrer las pantallas sin datos reales; el modo real se
activa al iniciar sesión con una cuenta de paciente.

## Estructura

| Ruta | Contenido |
|------|-----------|
| `lib/main.dart` | Entry point. Restaura la sesión y decide login o panel. |
| `lib/paciente_login.dart` | Login y acceso al registro. |
| `lib/paciente_registro.dart` | Registro del paciente con documento, teléfono y acompañante. |
| `lib/paciente_auth.dart` | Autenticación, rol, perfil, agenda, diario, tests, chat, reserva y acompañante. |
| `lib/paciente_inicio.dart` | Panel principal del paciente. |
| `lib/paciente_agenda.dart` | Días con huecos libres, selección de hora y reserva. |
| `lib/paciente_detalle_sesion.dart` | Detalle de una sesión. |
| `lib/paciente_sala.dart` | Sala de videollamada. |
| `lib/paciente_diario.dart` | Diario y seguimiento del ánimo. |
| `lib/paciente_tests.dart` | Tests psicométricos. |
| `lib/paciente_chats.dart` | Bandeja de chats con Realtime. |
| `lib/paciente_notificaciones.dart` | Notificaciones derivadas de las citas. |
| `lib/paciente_perfil.dart` | Perfil, foto y datos personales. |
| `lib/paciente_acompanante.dart` | Portal del acompañante y permisos. |
| `lib/design_system.dart` | Colores, tipografía y componentes propios del portal. |
| `lib/widgets.dart` | Widgets compartidos. |
| `lib/core/` | Configuración de Supabase y cliente. |
| `sql/` | Migraciones ya aplicadas: reserva de slot, directorio de psicólogos y dirección del usuario. |
| `test/widget_test.dart` | Pruebas del portal. |
| `tools/build_render.sh` | Compila la web dentro del contenedor. |
| `tools/nginx-security.conf` | Cabeceras de seguridad para nginx. |
| `Dockerfile` | Build con Flutter y servicio con nginx. |
| `render.yaml` | Blueprint del servicio Docker y su dominio. |
| `PROGRESO.txt` | Bitácora de avances y decisiones del portal. |

## Capa de datos

| Operación | RPC / tabla |
|-----------|-------------|
| Usuario y rol | `mi_usuario_id()`, `mi_rol()` |
| Perfil | `usuario`, Storage `avatares` |
| Directorio de psicólogos | `directorio_psicologos()` |
| Disponibilidad | `disponibilidad` |
| Reserva de cita | RPC de reserva atómica sobre `disponibilidad` y `cita` |
| Citas | `cita` |
| Diario y ánimo | `seguimiento_diario` |
| Tests | `test_psicometrico`, `evaluacion_paciente` |
| Tareas | `tarea_recomendada` |
| Chat | `mensaje_chat` |
| Acompañante y permisos | `acompanante`, `permiso` |
| Empresa | `empresa` (para el vínculo del paciente) |

La validación de que un hueco está libre y es futuro ocurre en la base, no en
la interfaz.

## Configuración local

```sh
cp .env.example .env
# Completar SUPABASE_URL y SUPABASE_PUBLISHABLE_KEY
flutter pub get
flutter run -d chrome --dart-define-from-file=.env
```

La configuración llega en tiempo de compilación (`String.fromEnvironment`);
cambiar una clave exige recompilar.

Build web:

```sh
flutter build web --release --no-web-resources-cdn --dart-define-from-file=.env
```

`--no-web-resources-cdn` es obligatorio: sirve CanvasKit desde el propio
origen, que es lo que permite la CSP de `web/index.html`. Sin el flag la app
queda en blanco.

## Pruebas

```sh
flutter analyze
flutter test
```

El archivo `test/widget_test.dart` concentra las pruebas de las pantallas del
paciente, la agenda real, el pull-to-refresh y el flujo demo/real. El
`PROGRESO.txt` registra el conteo de la última corrida; úsalo como referencia
y vuelve a ejecutar `flutter test` antes de dar un número por bueno.

## Despliegue en Render

`render.yaml` declara un servicio `web` con `runtime: docker`:

- Nombre: `mindjora-pacientes`
- Variables: `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY` (se pasan como `ARG`
  al build y quedan compiladas en la web)
- Dominio: `mindjora.me`

El `Dockerfile` compila con Flutter 3.47.9 dentro de `debian:bookworm-slim` y
sirve el resultado con `nginx:alpine`. `tools/nginx-security.conf` añade las
cabeceras de seguridad y el comando de arranque adapta el puerto a `$PORT`.

Local con Docker:

```sh
docker compose up --build    # http://localhost:8080
```

## Límites conocidos

- El portal está pensado para web; aunque el repo conserva carpetas de
  escritorio (`linux/`, `macos/`, `windows/`), el despliegue es web.
- No tiene migraciones propias: el esquema vive en el proyecto compartido y
  `sql/` solo documenta lo ya aplicado.
- Los bloqueos de backend 6.1 a 6.8 del plan original siguen pospuestos.
- `web/_headers` usa formato de Netlify/Cloudflare Pages; como aquí se sirve
  con nginx, la versión efectiva es `tools/nginx-security.conf`.
- La videollamada depende de la sala configurada; no hay enlace firmado.

## Enlaces

- Portal del psicólogo: `../ProyectoPsicologico`
- Portal de empresa: `../PortalEmpresa`
- Blueprint: `render.yaml`
- Bitácora: `PROGRESO.txt`
