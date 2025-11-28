# Casos de uso - SportBook

<img width="600" height="1000" alt="Diagrama_entrega_4" src="https://github.com/user-attachments/assets/b46474e6-add0-4af4-853b-3db31574adc4" />

# Casos de uso - SportBook (Entrega 4)

## Roles
- **Organizador:** Usuario registrado con permisos para crear, modificar, balancear equipos, definir tácticas y finalizar eventos.
- **Deportista (Jugador):** Usuario registrado que puede configurar su perfil deportivo, inscribirse en eventos, cambiar de equipo y visualizar estadísticas históricas.

---

# Descripción de los Casos de Uso

## 1. Configurar Perfil Deportivo

### Objetivo
Permitir que un usuario defina sus características y preferencias específicas para cada deporte soportado (Fútbol, Pádel, Vóley). Estos datos son fundamentales para el algoritmo de balanceo de equipos.

### Precondición
- El usuario debe estar registrado y autenticado.

### Escenario
1. El usuario accede a la sección **"Mi Perfil"**.
2. Selecciona la pestaña del deporte a configurar (Fútbol, Vóley o Pádel).
3. El sistema presenta un formulario dinámico según el deporte:
   - **Fútbol:** Selección de posiciones (GK, DF, MD, ST), posición favorita, nivel de habilidad (1-10), frecuencia de juego.
   - **Vóley:** Altura de bloqueo, rol preferido (Ataque/Defensa), tipo de saque (Flotante, Potencia, etc.), nivel ofensivo/defensivo.
   - **Pádel:** Lado preferido (Drive/Revés), estilo de juego, experiencia en torneos.
4. El usuario guarda los cambios.
5. El sistema actualiza el perfil, el cual influirá inmediatamente en el cálculo de su *Score* para futuros balanceos.

---

## 2. Gestionar Participación en Evento

### Objetivo
Permitir a los jugadores inscribirse en eventos activos, seleccionar equipos manualmente o abandonar un evento, respetando las validaciones de cupo.

### Precondición
- El evento debe estar **Activo** (no finalizado).
- Deben existir cupos disponibles (MaxPlayers).

### Escenario
1. El usuario visualiza el detalle de un evento activo.
2. **Unirse al Evento:**
   - El usuario presiona **"Unirse al evento"**.
   - El sistema lo agrega a la lista de "Jugadores sin equipo" (Unassigned).
3. **Unirse a un Equipo Específico:**
   - El usuario selecciona un equipo (ej: "Equipo Azul").
   - **Validación:** El sistema verifica que el equipo tenga cupo disponible (MaxPlayers / Cantidad de equipos).
   - **Acción:** Si el usuario ya estaba en la lista de "sin asignar" o en el equipo contrario, el sistema realiza el movimiento automáticamente.
4. **Salir del Evento:**
   - El usuario presiona **"Salir del evento"**.
   - El sistema libera el cupo y elimina al usuario de cualquier formación o lista en la que se encuentre.

---

## 3. Balancear Equipos Automáticamente

### Objetivo
Utilizar un algoritmo inteligente para distribuir a los jugadores inscritos de forma equitativa entre los equipos, basándose en un puntaje compuesto por su historial y su perfil.

### Precondición
- Rol: **Organizador**.
- El evento debe tener jugadores inscritos en la lista de "Sin equipo" o en los equipos.

### Escenario
1. El organizador visualiza la barra de **"Balance" (Fairness Score)** en el detalle del evento.
2. Presiona el botón **"Balancear Equipos"**.
3. El sistema ejecuta el algoritmo:
   - Calcula el *Score* de cada jugador ponderando: Habilidad declarada + Historial de victorias + Cantidad de MVPs + Goles/Puntos - Ausencias.
   - Ordena a los jugadores por puntaje descendente.
   - Aplica una distribución tipo *"Snake Draft"* (1->A, 2->B, 3->B, 4->A...) para asegurar equidad.
4. La interfaz se actualiza mostrando la nueva conformación de los equipos y el nuevo Fairness Score.

---

## 4. Gestionar Táctica y Alineación (Exclusivo Fútbol)

### Objetivo
Definir la posición estratégica de los jugadores en el campo de juego de manera visual.

### Precondición
- Rol: **Organizador**.
- Tipo de evento: **Fútbol**.

### Escenario
1. El organizador visualiza el componente de la cancha (**Football Pitch**) en el detalle del evento.
2. **Asignación Manual:**
   - El organizador arrastra (*Drag & Drop*) a los jugadores desde la banca lateral hacia las posiciones tácticas en la cancha (GK, RB, CM, ST, etc.).
3. **Asignación Automática (Auto-Organizar):**
   - El organizador presiona el botón **"Auto Organizar"**.
   - El sistema analiza la "Posición Favorita" y las "Posiciones Alternativas" configuradas en el perfil de cada jugador.
   - Asigna automáticamente a los jugadores en sus posiciones ideales.
   - Mueve a los jugadores con menor compatibilidad a la banca si la cancha está llena.

---

## 5. Finalizar Evento y Cargar Resultados

### Objetivo
Cerrar un evento activo registrando el resultado deportivo final para alimentar las estadísticas del sistema.

### Precondición
- Rol: **Organizador**.
- El evento debe estar activo.

### Escenario
1. El organizador presiona el botón **"Finalizar Evento"**.
2. El sistema despliega un modal adaptado al deporte:
   - **Fútbol:** Se ingresan los goles de manera individual por jugador.
   - **Pádel / Vóley:** Se ingresan los resultados por **Sets** (ej: 6-4, 6-2) mediante un contador interactivo.
3. El sistema calcula y sugiere el **Equipo Ganador** basado en los datos ingresados (o permite seleccionarlo manualmente en caso de empate).
4. El organizador selecciona al **MVP** (Jugador Más Valioso) del partido.
5. El organizador marca los jugadores **Ausentes** (si los hubo) para penalizar su *reliability*.
6. Al confirmar, el evento pasa a estado "Finalizado".

---

## 6. Visualizar Estadísticas y Resumen IA

### Objetivo
Permitir a los usuarios ver el detalle de un partido finalizado y obtener una crónica narrativa generada por Inteligencia Artificial.

### Precondición
- El evento debe estar en estado **Finalizado**.

### Escenario
1. El usuario accede a los detalles de un evento pasado.
2. El sistema muestra el **Dashboard de Resultados** (Diseño Bento Grid):
   - **Cabecera:** Fecha, Lugar, Costo y Datos de Pago.
   - **Duelo/Podio:** Tarjetas visuales del Ganador y Perdedor con el marcador global.
   - **Desglose:** Detalle de Sets (para Pádel/Vóley) o Goles.
   - **KPIs:** Asistencia, Total de Goles/Puntos.
   - **Listados:** MVP y Ranking de Goleadores/Jugadores destacados.
3. **Generación de Crónica:**
   - El usuario presiona el botón **"Generar con IA"**.
   - El frontend recopila los datos del partido y los "insights" históricos (ej: "Este jugador rompió una racha de 3 derrotas").
   - Se envía un prompt estructurado a **Google Gemini**.
   - La IA devuelve una crónica periodística deportiva con tono profesional, destacando los hitos estadísticos.
4. El resumen se muestra en la interfaz dentro de la tarjeta de análisis.