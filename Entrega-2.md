# Casos de uso — SportBook

<img width="571" height="681" alt="Sportbook casos de uso drawio (2)" src="https://github.com/user-attachments/assets/7fd4879b-065b-464b-8460-a67584f2a0b8" />


# 📌 Descripción de los Casos de Uso 
---

## 🧑‍💻 Roles
- **Organizador**: representa a un usuario que organiza eventos.
- **Deportista**: representa a un usuario que participa de los eventos.
---

# 🔑 Casos de uso modificados

## **Visualizar eventos**  
### **Objetivo**
- Informar al usuario de los eventos organizados en el sistema.
### **Precondicion**
- El usuario debe estar registrado
### **Escenario**
   - El usuario hace click en la sección eventos.
   - [MODIFICADO] El sistema le muestra una sección con los eventos activos y otra con los eventos finalizados
   - El usuario hace click en "Ver detalles" de un evento.
   - El sistema le muestra los detalles del evento seleccionado:
      - Lugar, organizador, fecha y costo
      - Equipos y jugadores
      - Medidor de balance del evento
   - Flujo anternativo:
     - No hay eventos creados:
       - El sistema le muestra la leyenda "No hay eventos"

## **Editar evento**  
### **Objetivo**
- Permitir a un organizador modificar los datos de un evento existente.
### **Precondicion**
- El usuario debe estar registrado y tener el rol de Organizador.
### **Escenario**
   - [MODIFICADO] El organizador hace click en "Ver detalles" de un evento activo.
   - El sistema le muestra todos los detalles editables del evento:
     - Lugar, organizador, costo
     - [MODIFICADO] Agregar/Quitar equipos
     - [MODIFICADO] Balancear equipos
   - Flujo alternativo (Evento de fútbol):
     - En Futbol el sistema le muestra:
       - Lugar, organizador, costo
       - [MODIFICADO] Agregar/Quitar equipos
       - [MODIFICADO] Balancear equipos
       - Formación táctica
   - El organizador modifica los detalles que desee.
   - El sistema le muestra un botón de "Guardar cambios".
   - El organizador hace click en "Guardar cambios".
   - El sistema muestra el evento con los detalles modificados.
