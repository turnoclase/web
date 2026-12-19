# AGENTS.md — TurnoClase Web

> **Fuente de verdad funcional:** el store `turnoclase-specs` vive en `../specs/` (`openspec store list`).
> Los specs de este repo son:
> - `../specs/openspec/specs/sitio-web/spec.md`
>
> **La spec manda**: si el código y la spec difieren, primero se corrige la spec (o se crea una
> tarea de change) y después el código.

## Stack tecnológico

- **Generador:** Jekyll (Ruby)
- **Tema:** Minima
- **Internacionalización:** `jekyll-multiple-languages-plugin` (`en`, `es`)
- **Hosting:** Firebase Hosting (proyecto `turnoclase-eu`)
- **Entorno local:** Docker (imagen custom con Ruby + Jekyll + Firebase CLI)
- **Automatización:** `make` + Docker Compose

## Estructura del repositorio

```
web/
├── Makefile                  # Build, serve, despliegue
├── Dockerfile                # Imagen Ruby/Jekyll + Firebase CLI
├── docker-compose.yml        # Servicio "node"
├── firebase.json             # Configuración de Firebase Hosting
├── .firebaserc               # Proyecto activo (turnoclase-eu)
├── env-example               # Variables requeridas (copiar a .env)
└── jekyll/                   # Fuentes del sitio Jekyll
    ├── _config.yml
    ├── index.markdown
    ├── 01_teacher.markdown
    ├── 02_privacy.markdown
    ├── 404.html
    ├── Gemfile
    └── Gemfile.lock
```

## Comandos habituales

```bash
make build      # Construye la imagen Docker
make workspace  # Shell dentro del contenedor
make serve      # Servidor local en http://localhost:4000
make update     # bundle update + commit automático
make deploy     # Genera el sitio y despliega en Firebase Hosting
make clean      # Elimina contenedores y volúmenes Docker
```

## Internacionalización

Las traducciones se gestionan mediante las convenciones de `jekyll-multiple-languages-plugin`.
Las imágenes están excluidas de la localización (`exclude_from_localizations: ["images"]`).

## Convenciones

- Todo el contenido del sitio está en `jekyll/`. No modificar ficheros fuera de este directorio salvo `Makefile`, `Dockerfile` o `docker-compose.yml`.
- Los ficheros Markdown se nombran con prefijo numérico (`01_`, `02_`) para controlar el orden.
- No hacer `bundle update` manualmente; usar `make update` (garantiza que `Gemfile.lock` se actualiza en el contenedor correcto).
- El fichero `.env` contiene variables sensibles; usar `env-example` como plantilla. **No leer ni exponer su contenido.**
- No modificar `Gemfile.lock` manualmente; regenerarlo desde el contenedor Docker con `make update`.

## Commits

- Mensaje en español, en imperativo y conciso.
- Un commit por característica o cambio cohesionado.
- No incluir `_site/`, `.jekyll-cache/` ni `.firebase/`.

## Consideraciones para agentes

- Para previsualizar cambios, usar `make serve` y verificar en el navegador antes de desplegar.
- El despliegue (`make deploy`) requiere autenticación con Firebase CLI; no automatizar sin credenciales válidas.
- El proyecto Firebase de producción es `turnoclase-eu`; no cambiar el target sin autorización explícita.
- Los cambios en la política de privacidad (`02_privacy.markdown`) pueden tener implicaciones legales; revisar con el propietario antes de publicar.
- Al modificar el contenido del sitio, sincronizar `../specs/openspec/specs/sitio-web/spec.md` en el mismo commit.
