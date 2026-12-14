# Turnero de Barbería

## Especificaciones técnicas y funcionales del proyecto

# Descripción General

Aplicación web para gestionar las citas de una barbería, desarrollada en un único archivo **index.html** en la raíz del proyecto. Debe construirse con HTML, CSS y JavaScript puro, sin frameworks. Todos los datos se almacenan de forma local en **localStorage**.

# Funcionalidades Principales

* **Configuración general:** Nombre del negocio, horario de apertura diario (o estado cerrado), intervalo de la agenda (15 o 30 minutos) y tipo de moneda.  
* **Gestión de servicios:** Nombre, duración en minutos y precio (ej. Corte: 30 min, Barba: 20 min, Corte \+ Barba: 45 min).  
* **Gestión de profesionales:** Nombre, color identificativo y días laborables.  
* **Vista de agenda:** Modo diario y semanal, con columnas por profesional y citas coloreadas con su identificador.  
* **Reserva de citas:** Registro de cliente (nombre y teléfono con prefijo), servicio, profesional, fecha y hora. Solo ofrece espacios libres con capacidad para la duración completa del servicio.  
* **Estados de cita:** Pendiente, confirmada, atendida, no vino y cancelada.  
* **Gestión de clientes:** Fichas generadas automáticamente con historial de visitas y lista para recuperar clientes inactivos por más de 30 días.  
* **Recordatorios por WhatsApp:** Botón con enlace wa.me y mensaje prellenado (nombre, servicio, fecha, hora y negocio).  
* **Panel de estadísticas:** Citas del día, ingresos diarios/semanales (citas atendidas), servicio más solicitado, % de ocupación y % de inasistencia.  
* **Respaldo de datos:** Exportación/importación en JSON y opción de cargar datos de prueba (3 barberos, 5 servicios, 2 semanas de citas).

# Reglas de Negocio Estrictas

* Sin solapamiento: Queda prohibido programar dos citas que se traslapen para el mismo profesional.  
* Restricción de horario: No se permiten citas fuera de horario laboral ni en días no trabajados.  
* Sin citas en el pasado: No es posible agendar en fechas u horas transcurridas. Se mostrará un aviso explícito si se intenta alguna acción no permitida.

# Diseño e Interfaz

* **Estilo:** Estética moderna de barbería, diseño mobile-first con fondo gris carbón, detalles en dorado y tipografías Bebas Neue (títulos) e Inter (cuerpo).  
* **Navegación y componentes:** Tarjetas redondeadas, iconos SVG integrados, barra inferior en móviles y lateral en escritorio.  
* **Agenda:** Indicador de hora actual en línea, selección interactiva de huecos libres y transiciones fluidas.  
* **Formularios:** Presentados en ventanas modales con validación clara de datos.

# Estándares de Calidad

* Código limpio, modular y completamente comentado en español.  
* Formatos normalizados: importes con 2 decimales, fechas en dd/mm/aaaa y horas en sistema 24 h.

# Datos de pruebas
Agrega citas para evaluar la aplicación: Citas para todos los servicios y profesionales, para los dias de la semana anteriores y posteriores a la fecha actual

# Mejoras
* Añade un gráfico de barras con los ingresos de los últimos 7 días y otro con las citas por profesional.
* Añade una tarjeta de fidelidad: cada 10 cortes atendidos, el siguiente es gratis, con aviso en la ficha
del cliente.
* Agrega datos de prueba coherente para revisar las mejoras implementadas

