# Casos de uso — SportBook

<img width="571" height="681" alt="Sportbook casos de uso drawio (1)" src="https://github.com/user-attachments/assets/081ee2f5-743f-44f2-bb28-2b428f7fa1f8" />


## 📌 Descripción de los Casos de Uso 

---

### 🧑‍💻 Actores
- **Organizador**: representa a un usuario que organiza eventos.
- **Deportista**: representa a un usuario que participa de los eventos.
---

### 🔑 Casos de uso

## Modificados

* **Visualizar eventos**  
   - El deportista hace click en la sección eventos.
   - El sistema le muestra todos los eventos creados.
   - **[Modificado]** El deportista hace click en "Ver detalles".
   - **[Modificado]** El sistema le muestra los detalles del evento seleccionado.  

## Nuevos

* **Configurar perfil deportivo**  
   - El deportista hace click en la sección de configurar perfil.
   - El sistema le muestra los deportes en los que puede configurar su perfil (FOOTBALL, PADDLE, VOLLEY).
   - El deportista hace click en el deporte que desea configurar su perfil.
   - El sistema le muestra el formulario con las especificaciones del deporte elegido.
   - El deportista selecciona las opciones que lo identifican y envía el formulario.
   - El deportista visualiza su pérfil actualizado.

* **Editar evento**  
   - El organizador hace click en "Ver detalles" de un evento.
   - El sistema le muestra todos los detalles editables del evento.
   - El organizador modifica los detalles que desee.
   - El sistema le muestra un botón de "Guardar cambios".
   - El organizador hace click en "Guardar cambios".
   - El sistema muestra el evento con los detalles modificados.

* **Organizar táctica** 
    - El organizador hace click en "Ver detalles" de un evento. 
    - El sistema le muestra los detalles tácticos del evento.
    - El organizador selecciona las posiciones correspondientes a cada jugador del evento.
    - El sistema le muestra la organización táctica actualizada.
   
* **Finalizar evento**  
   - El organizador hace click en "Ver detalles" de un evento.  
   - El sistema le muestra un botón de "Finalizar evento".
   - El organizador hace click en el botón de "Finalizar evento".
   - El sistema le muestra un formulario para cargar los datos estadisticos del evento.
   - El organizador carga los datos y hace click en guardar.
   - El sistema le muestra el evento finalizado.

* **Visualizar estadisticas**  
   - El deportista hace click en "Ver detalles" de un evento finalizado.
   - El sistema le muestra un botón de "Ver estadisticas".
   - El deportista hace click en "Ver estadisticas".
   - El sistema le muestra las estadisticas del evento finalizado.



