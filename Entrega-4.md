# Casos de uso - SportBook
<img width="600" height="1000" alt="casos_de_uso_entrega_4" src="https://github.com/user-attachments/assets/5de334b2-1183-4f54-81e0-844fc57cb5db" />

# Casos de uso - SportBook (Entrega 4)

## Roles
- **Organizador:** Usuario registrado con permisos para crear, modificar, balancear equipos, definir tácticas y finalizar eventos.
- **Deportista (Jugador):** Usuario registrado que puede configurar su perfil deportivo, inscribirse en eventos, cambiar de equipo y visualizar estadísticas históricas.

---

# Descripción de los Casos de Uso

## 1. Gestionar Táctica y Alineación (Exclusivo Fútbol)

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

## 2. Finalizar Evento y Cargar Resultados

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
3. El sistema calcula y sugiere el **Equipo Ganador** basado en los datos ingresados.
4. El organizador selecciona al **MVP** (Jugador Más Valioso) del partido.
5. El organizador marca los jugadores **Ausentes** (si los hubo) para penalizar su *reliability*.
6. Al confirmar, el evento pasa a estado "Finalizado".

---

## 3. Visualizar Estadísticas y Resumen IA

### Objetivo
Permitir a los usuarios ver el detalle de un partido finalizado y obtener una crónica narrativa generada por Inteligencia Artificial.

### Precondición
- El evento debe estar en estado **Finalizado**.

### Escenario
1. El usuario accede a los detalles de un evento pasado.
2. El sistema muestra el **Dashboard de Resultados**:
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