# visor-ruview

Visor para los datos de sensado por WiFi de RuView, con una figura 3D de Spk3d. Escrito en [spork-basic](https://github.com/unoudos/spork-basic) (`spk`).

Lee mensajes `sensing_update` por WebSocket en `ws://localhost:3001/ws/sensing`. No necesita placas para probarlo: trae un simulador.

```
spk simulador_spk.sb     (en una terminal)
spk figura.sb            (en otra)
```

| Archivo | Para qué |
|---|---|
| `figura.sb` | figura 3D, con modo Observatorio y vista de la señal |
| `visor.sb` | visor web con modo demo y figura 3D |
| `visor_new.sb` | visor en spk puro, sin HTML ni JavaScript; anota las caídas en `caidas.txt` |
| `simulador_spk.sb` | simulador en spk |
| `simulador.sb` | simulador que necesita Bun |
| `prueba_ia.sb` | prueba mínima de TensorFlow.js dentro de spk |

Es un proyecto experimental: no sirve como sistema de seguridad ni como dispositivo médico para detectar caídas.

## Licencia

MIT para el código propio. El material de terceros está en [TERCEROS.md](TERCEROS.md).
