## Estructura del proyecto
```
Pizarreada
├── cmd/
│   └── server/
│       └── main.go           	// Punto de entrada: configuración e inicio del servidor y del hub.
├── internal/                 	// Código específico de esta aplicación, no exportable como librería.
│   ├── game/                 	// Lógica central del juego, estado y entidades.
│   │   ├── hub.go            	// Definición del Hub: maneja los canales
│   │   ├── client.go         	// Definición del Client: ReadPump/WritePump
│   │   ├── state.go          	// Definición de GameState & constantes del juego.
│   │   ├── logic.go          	// Métodos del ciclo de vida del juego (startGame, assignNextDrawer, etc.).
│   │   └── payloads.go       	// Todas las estructuras de mensajes JSON (Message, *Payload).
│   ├── transport/            	// Manejo de protocolos de comunicación (HTTP, WebSocket).
│   │   ├── http_handler.go   // Funciones para servir contenido HTTP (ej: serveHome).
│   │   └── websocket_handler.go // Lógica de WebSocket: upgrader, ServeWs.
│   └── utils/
│       └── stringutils.go    	// Funciones de utilidad (ej: normalizeString).
├── web/
│   └── static/
│       └── pizarreada.html
└── go.mod
└── go.sum
```
