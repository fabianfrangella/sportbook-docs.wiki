# Casos de uso - SportBook

<img width="600" height="1000" alt="casos_de_uso_entrega_3" src="https://github.com/user-attachments/assets/6e8db605-56d6-443e-80ff-d99b8197ca54" />

# Descripción de los Casos de Uso (Versión Actualizada)

## Roles
- **Organizador:** usuario registrado con permisos para crear y modificar eventos.
- **Deportista:** usuario registrado que puede participar en eventos.

---

# Casos de Uso Actualizados

## Crear evento deportivo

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
   - Capacidad máxima
3. **(Modificado)** El organizador agrega jugadores mediante:
   - Selección de **usuarios registrados** del sistema.
   - Carga de **jugadores invitados**, ingresando nombre.
4. El organizador puede asignar jugadores a equipos.
5. El organizador hace clic en **"Crear evento"**.
6. El sistema registra el evento.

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
   - **(Modificado)** Organizador  
     - El nuevo organizador **debe ser un usuario registrado**  
     - Solo se puede seleccionar entre usuarios del sistema
3. El organizador realiza los cambios y presiona **"Guardar cambios"**.
4. El sistema actualiza el evento y muestra los nuevos detalles.

---