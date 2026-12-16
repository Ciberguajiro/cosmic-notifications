# cosmic-notifications en COSMIC

Categoría: Núcleo del escritorio

## Rol en COSMIC
Servidor y UI de notificaciones (`org.freedesktop.Notifications`), con historial y modo no molestar.

## Relación con otros componentes
Servicio D-Bus que muestra notificaciones como capas Wayland; buen componente acotado para empezar.

## Build, check y pruebas
```bash
just build-release
just check
```

Puntos de entrada útiles: `src/` y `justfile`.

Dificultad orientativa: ★★

## Contribución en este fork
- Fork: `Ciberguajiro/cosmic-notifications` · Upstream: `pop-os/cosmic-notifications`
- Crea una rama antes de editar (`git switch -c fix/...`): este submódulo suele estar en HEAD separado y el repo padre fija un commit concreto.
- Compila y valida este componente antes de actualizar el gitlink en el repo padre.
- Flujo completo: `cosmic-epoch/docs/CONTRIBUTING.md`
- Mapa del escritorio: `cosmic-epoch/docs/ARCHITECTURE.md`
