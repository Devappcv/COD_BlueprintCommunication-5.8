# BlueprintCommunication

Juego de plataformas y puzzles en 3D desarrollado en **Unreal Engine 5**, construido y expandido a partir del proyecto tutorial base **Blueprints Communication** de Mathew Wadstein.

---

## Descripción del proyecto

Este proyecto toma como base los fundamentos de comunicación entre Blueprints en Unreal Engine 5 y los amplía con nuevas mecánicas de plataformeo, progresión por habilidades desbloqueables, puzzles de física y escala, interfaz de usuario completa y sistema de audio integrado.

### Niveles incluidos

1. **Tutorial base reconstruido:** Reconstrucción del recorrido y las interacciones del tutorial original *Blueprints Communication*.
2. **Tutorial personalizado:** Versión modificada con variaciones propias del entorno y de las mecánicas de introducción.
3. **Isla de plataformas flotantes (`StartingMap`):** Nivel principal de plataformas sobre islas suspendidas, con plataformas móviles, monedas de desbloqueo de habilidades, zona de caída al vacío y música de fondo.
4. **Mini laberinto:** Escenario enfocado en la exploración y la resolución de puzzles para abrir el paso hacia la meta.

---

## Mecánicas implementadas

* **Salto normal**
  * Gestionado desde `BP_Communications_Character` mediante `InputAction Jump` (barra espaciadora) y `Character Movement`.
  * Al aterrizar (`Event OnLanded`), se restablece `Jump Z Velocity` a `550.0`, se reinicia el control del doble salto y se dispara el efecto sonoro de impacto.
  * El sonido del salto normal se valida con `Is Falling` para evitar reproducciones en falso cuando el jugador pulsa espacio en el aire antes de desbloquear el doble salto.

* **Doble salto (desbloqueable)**
  * Comienza bloqueado (`Jump Max Count = 1`).
  * Al recoger la moneda **`BP_Moneda_DobleSalto`**, `Jump Max Count` pasa a `2` y se despliega en pantalla el widget informativo **`Aviso_DobleSalto`** (pausando el juego hasta pulsar *Continuar*).
  * El segundo impulso aumenta `Jump Z Velocity` a `800.0`, usa un nodo `Do Once` para ejecutarse una sola vez por salto y activa la animación correspondiente en **`EpicCharacter_AnimBP`** únicamente cuando se cumple `Jump Current Count >= 1` **y** `Jump Max Count > 1`.

* **Agacharse (desbloqueable)**
  * Controlado mediante `InputAction Crouch` (tecla **`Q`**) y protegido al inicio por la variable booleana **`PuedeAgacharse?`** (`False`).
  * Al recolectar **`BP_Moneda_Agacharse`**, se llama al evento personalizado `DesbloquearAgacharse`, habilitando un `Flip Flop` que alterna `Crouch` / `Un Crouch` y actualiza `IsCrouching` para las animaciones de agachado.

* **Puzzles e interacción**
  * **Puertas mediante botones:** Mecanismos interactivos y activadores que abren puertas al presionar el botón correspondiente.
  * **Movimiento de cajas:** Manipulación física de cubos (`BP_BaseCube`) para trasladarlos y activar objetivos que abren puertas.
  * **Escalado dinámico de cajas:** Botones que permiten encoger o agrandar las cajas para superar obstáculos o activar mecanismos de puertas.
  * **Plataformas móviles:** Actores con `InterpToMovement` y variable `Duration` configurable para conectar distintas islas y tramos del nivel.

* **Recolección de monedas**
  * Monedas interactivas con rotación continua y evento de solapamiento (*Overlap*) que reproducen su efecto sonoro antes de ejecutarse `Destroy Actor`.
  * Los efectos de recolección usan precarga en memoria (`Loading Behavior Override: Force Inline`) para minimizar latencia, y las monedas que abren un aviso de pausa reproducen el audio en modo 2D (`Is UI Sound`) para que el sonido no se corte.

* **Flujo de juego, menús y audio**
  * **Interfaces UMG:** Incluye `MenuPrincipal`, `MenuPausa`, `MenuGameOver` (con botones para reiniciar el nivel actual o volver al menú principal) y `Aviso_DobleSalto`.
  * **Zona de caída al vacío (`BP_ZonaCaida`):** Volumen de colisión situado bajo las islas flotantes que detecta al personaje, pausa la partida y muestra `MenuGameOver` habilitando el cursor en modo *UI Only*.
  * **Audio integrado:** Música de fondo en bucle (`Play Sound 2D` con `Looping`), sonido de nivel completado, efectos de salto/doble salto/aterrizaje y pisadas con variación aleatoria (`SC_Pasos` usando nodos `Random` y `Modulator`) sincronizadas mediante *Anim Notifies* en `EpicCharacter_Walk` y `EpicCharacter_Run` (`Notify Trigger Mode: Highest Weighted Animation`).

---

## Estructura general del contenido

```text
COD_BlueprintCommunication-5.8/
├── Config/                          # Archivos de configuración del proyecto
├── Content/
│   ├── BPCommunication/             # Contenido propio del proyecto
│   │   ├── Blueprints/              # Blueprints base del proyecto
│   │   ├── BP_Custom/               # Habilidades, cubos/puertas, botones de escala, islas y teletransporte
│   │   ├── Imagenes/                # Recursos gráficos e íconos
│   │   ├── Maps/                    # Mapas jugables
│   │   ├── Sonidos/                 # Música en bucle, efectos de monedas, salto y SC_Pasos
│   │   ├── UI_Maps/                 # Mapas de interfaz
│   │   └── UMG/                     # Widgets de menús y avisos en pantalla
│   └── LearningKit_Games/           # Recursos y Blueprints del paquete base
│       ├── Assets/
│       │   ├── Architecture/
│       │   ├── Characters/Character/
│       │   ├── Environment/
│       │   ├── Props/
│       │   ├── SFX/
│       │   ├── VFX/
│       │   └── _Shared/
│       └── Blueprints/
│           ├── BaseClasses/
│           ├── GameFramework/
│           ├── Interactables/
│           ├── Pickups/
│           └── PlayerCharacter/
├── .gitattributes
├── .gitignore
├── BlueprintCommunication.png
└── BlueprintCommunication.uproject
```

---

## Instrucciones para compilar y ejecutar el juego

### Requisitos previos

* **Sistema operativo:** Windows (64 bits).
* **Motor (para abrir desde el editor o compilar):** Unreal Engine 5 instalado mediante Epic Games Launcher.

### Opción 1: Abrir y jugar desde el editor de Unreal Engine 5

1. Clona este repositorio con Git usando la URL del proyecto o descárgalo desde **Code → Download ZIP** y descomprime la carpeta en una ruta corta (por ejemplo, `C:\Proyectos\BlueprintCommunication`).
2. Abre la carpeta del proyecto y haz doble clic en **`BlueprintCommunication.uproject`**.
3. Si el editor solicita reconstruir módulos o confirmar la versión de Unreal Engine, acepta y espera a que finalice la carga y compilación de *shaders*.
4. Verifica en **Edit → Project Settings → Project → Maps & Modes** que **`Game Default Map`** esté configurado en **`MenuPrincipal`**.
5. Pulsa **Play** (o abre el menú de tres puntos junto a **Play** y elige **Standalone Game**) para probar el juego desde el menú principal.

### Opción 2: Compilar / empaquetar para Windows

1. Con el proyecto abierto en el editor, guarda todos los recursos en **File → Save All**.
2. Ve a **Edit → Project Settings → Project → Packaging**:
   * Despliega las opciones avanzadas de la sección **Packaging**.
   * En **List of maps to include in a packaged build**, confirma que estén agregados `MenuPrincipal`, `StartingMap` y el resto de los niveles del proyecto.
   * Selecciona la **Build Configuration** deseada (`Development` para pruebas o `Shipping` para la versión final).
3. En la barra superior del editor, abre **Platforms → Windows → Package Project**.
4. Elige una carpeta vacía fuera de la carpeta del proyecto (por ejemplo, en el Escritorio) y espera a que finalice el empaquetado.

### Opción 3: Ejecutar una versión ya compilada

1. Si cuentas con la build exportada (o su archivo `.zip`), descomprime el paquete completo.
2. Entra en la carpeta **`Windows`** y ejecuta **`BlueprintCommunication.exe`**.
3. Mantén el archivo `.exe` junto a las subcarpetas **`Engine`** y **`BlueprintCommunication`** para que el juego cargue correctamente.

---

## Integrantes del equipo

* **Carlos Andres Velasquez**
* **Fernando Ernesto Chavarria**

---

## Créditos

* **Proyecto base:** Tutorial *Blueprints Communication* de Mathew Wadstein.
* **Motor:** Unreal Engine 5.
