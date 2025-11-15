# Casos de uso - SportBook

<img width="600" height="1000" alt="casos_de_uso_entrega_3" src="https://github.com/user-attachments/assets/6e8db605-56d6-443e-80ff-d99b8197ca54" />

# Descripción de los Casos de Uso (Versión Actualizada)

## Roles
- **Organizador:** usuario registrado con permisos para crear y modificar eventos.
- **Deportista:** usuario registrado que puede participar en eventos.

---

# Casos de Uso Actualizados

## Crear evento

### Objetivo
Permitir que un organizador cree un nuevo evento, agregando jugadores registrados o invitados.

### Precondición
- El usuario debe estar registrado.
- Debe tener el rol de **Organizador**.

### Escenario
1. El organizador hace clic en la opción **"Crear evento"**.
2. El sistema muestra el formulario con los campos:
   - Lugar  
   - Fecha  
   - Costo  
   - Tipo de deporte  
   - Capacidad máxima (si aplica)
3. **(Modificado)** El organizador agrega jugadores mediante:
   - Selección de **usuarios registrados** del sistema.
   - Carga de **jugadores invitados**, ingresando nombre (y opcionalmente teléfono o email).
4. El organizador puede asignar jugadores a equipos o dejarlos sin asignar.
5. El organizador hace clic en **"Crear evento"**.
6. El sistema registra el evento y muestra un resumen:
   - Datos generales del evento  
   - Equipos  
   - Jugadores registrados  
   - Jugadores invitados  

### Flujo alternativo
- Si no se agrega ningún jugador:
  - El sistema permite continuar, pero muestra una advertencia indicando que el evento se crea sin participantes.

---

## Visualizar eventos

### Objetivo
Informar al usuario acerca de los eventos creados en el sistema.

### Precondición
- El usuario debe estar registrado.

### Escenario
1. El usuario ingresa a la sección **"Eventos"**.
2. **(Modificado)** El sistema muestra dos secciones:
   - Eventos **activos**
   - Eventos **finalizados**
3. El usuario selecciona **"Ver detalles"** en un evento.
4. El sistema muestra:
   - Lugar, organizador, fecha y costo  
   - Equipos y jugadores  
   - Jugadores registrados e invitados  
   - Medidor de balance del evento (si aplica)

### Flujo alternativo
- Si no existen eventos:
  - El sistema muestra **"No hay eventos"**.

---

## Editar evento

### Objetivo
Permitir que un organizador modifique los datos de un evento existente.

### Precondición
- El usuario debe estar registrado.
- Debe tener el rol de **Organizador**.

### Escenario
1. El organizador hace clic en **"Ver detalles"** de un evento activo.
2. El sistema muestra todos los campos editables:
   - Lugar  
   - Costo  
   - Fecha (si las reglas lo permiten)
   - **(Nuevo)** Organizador  
     - El nuevo organizador **debe ser un usuario registrado**  
     - Solo se puede seleccionar entre usuarios del sistema
3. El sistema permite modificar:
   - **(Modificado)** Agregar o quitar equipos  
   - **(Modificado)** Balancear equipos  
   - Agregar o quitar jugadores  
     - Seleccionando usuarios registrados  
     - O agregando jugadores invitados
4. El organizador realiza los cambios y presiona **"Guardar cambios"**.
5. El sistema actualiza el evento y muestra los nuevos detalles.

### Flujo alternativo (Evento de Fútbol)
Para eventos del tipo **Fútbol**, se muestra además:
- Formación táctica editable  
- Balanceador de equipos especializado  

---
