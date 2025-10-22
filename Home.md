Welcome to the FireLink wiki!

Estructura general del proyecto:

main
└── develop
    ├── dev-fernando
    │   ├── feature/mapa
    │   └── fix/login
    ├── dev-fede
    │   └── feature/notificaciones
    ├── dev-equipo
    │   └── feature/perfil-usuario


#  Instrucciones para clonar el proyecto y crear tu rama personal

##  Requisitos previos
- Tener Git instalado.
- Tener acceso al repositorio (privado o público).
- Tener tu usuario asignado (ver lista de ramas al final).

---

##  1. Clonar el repositorio

 No clonar con `--mirror` ni `--bare`.

### Comando seguro:
```bash
git clone https://github.com/[ORGANIZACION]/[REPO].git
cd [REPO]

### Descargar solo la rama develop para no traer todo

bash
git fetch origin develop
git checkout -b develop origin/develop

                   ┌───────────┐
                   │   main    │  <- Protegida, solo merges desde release
                   └─────┬─────┘
                         │
                         │ Merge release → main
                         │
                   ┌─────▼─────┐
                   │  release  │  <- Preparación de versión, QA
                   └─────┬─────┘
                         │ Merge develop → release
                         │
                   ┌─────▼─────┐
                   │ develop   │  <- Integración de todas las ramas de desarrollo
                   └───┬─┬─────┘
                       │ │
        --------------   ---------------
        │                            │
┌───────▼───────┐            ┌───────▼───────┐
│ dev-fernando  │            │ dev-fede      │
│ - feature/*   │            │ - feature/*   │
│ - fix/*       │            └───────────────┘
└───────┬───────┘
        │ Rebase develop → dev-fernando
        │
┌───────▼──────────┐
│ feature/mapa     │
└─────────────────┘
┌───────▼──────────┐
│ fix/login        │
└─────────────────┘
