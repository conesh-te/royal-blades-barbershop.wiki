
📖 Manuales de Operación por Perfil de Usuario

Esta guía describe paso a paso la operación diaria del sistema Royal Blades Barber Shop según el rol asignado en la plataforma (ADMIN, RECEPCION o BARBERO).

1. Inicio de Sesión (Todos los Perfiles)

1. Abre el navegador web en la Tablet de recepción o computadora y accede a la URL del sistema (por ejemplo: http://<direccion ip>:8080/royal-blades/).
2. Ingresa tu Correo Electrónico y Contraseña registrados.
3. Haz clic en Iniciar Sesión. El sistema validará tus credenciales y redirigirá automáticamente al Panel Principal (Dashboard) mostrando únicamente los módulos autorizados para tu rol.

2. Manual para Recepcionista (RECEPCION)

El personal de recepción opera el sistema principalmente desde la Tablet del mostrador para gestionar el flujo de clientes.

A. Agendar una Nueva Cita

1. En el menú superior o en el Dashboard, selecciona Gestión de Citas (Citas.jsp).
2. En el formulario Nueva Cita (panel izquierdo), captura los datos del cliente:
	• Nombre completo del cliente.
	• Teléfono de contacto (10 dígitos).
	• Correo electrónico (necesario para enviarle su comprobante de reserva).
3. Selecciona el Servicio solicitado (ej. Corte de Cabello Clásico, Arreglo de Barba, Corte + Barba).
4. Elige la Fecha y Hora de la cita.
5. Selección de Barbero:
	• Modo Automático (Recomendado): Deja seleccionada la opción -- Asignación Automática (Menos carga) --. El sistema revisará qué barberos tienen el estatus En Turno activo y asignará la cita al barbero con menor número de servicios acumulados en el día.
	• Modo Manual: Si el cliente solicita explícitamente a un barbero en particular, selecciónalo en la lista desplegable. El sistema registrará la cita como MANUAL y sumará el servicio a su contador diario para equilibrar las siguientes asignaciones automáticas.
6. Haz clic en Agendar Cita. El sistema guardará la reserva en estado PENDIENTE y enviará un correo de confirmación tanto al cliente como al barbero asignado.

B. Cobrar o Cancelar una Cita

1. En la tabla Agenda de Citas (panel derecho), ubica la reserva correspondiente.
2. Para finalizar y cobrar: Una vez terminado el corte, haz clic en el botón verde Cobrar. La cita cambiará a estado COMPLETADA y se acreditará automáticamente el 50% de comisión al barbero en los reportes financieros.
3. Para cancelar: Si el cliente no asiste o cancela, haz clic en el botón rojo X. La cita pasará a estado CANCELADA y no generará cobro ni comisión.

3. Manual para Barbero (BARBERO)

Los barberos cuentan con acceso de consulta para revisar su carga de trabajo y transparencia total sobre sus ingresos.
1. Consultar Citas del Día: Ingresa a Gestión de Citas para visualizar únicamente los clientes asignados a tu nombre, el servicio a realizar y el horario programado.
2. Revisar Comisiones Acumuladas: Ingresa a Reportes y Comisiones (Reportes.jsp). El sistema filtrará automáticamente la información mostrando exclusivamente tus servicios COMPLETADA y el monto acumulado correspondiente a tu comisión del 50%.

4. Manual para Administrador / Dueño (ADMIN)

El perfil administrativo tiene control total sobre el personal, la disponibilidad de turnos y los cortes financieros del negocio.

A. Alta de Personal y Control de Turnos (Barberos.jsp)

1. En el Dashboard principal, ingresa a Usuarios y Barberos.
2. Registrar Nuevo Integrante: En el formulario Registrar Usuario / Barbero (panel izquierdo):
	• Escribe el Nombre completo y Correo electrónico.
	• Asigna una Contraseña inicial (se cifrará automáticamente con BCrypt al guardarse).
	• Selecciona el Rol (BARBERO, RECEPCION o ADMIN). Si seleccionas BARBERO, indica también su especialidad.
	• Haz clic en Guardar Usuario.
3. Activar o Pausar Turnos: En la tabla Personal y Disponibilidad (panel derecho), utiliza el botón de estado de cada barbero (En Turno / Pausar Turno):
	• Cuando un barbero llega a trabajar, asegúrate de que esté En Turno (verde) para que el algoritmo le asigne citas.
	• Cuando sale a comer o termina su jornada, haz clic en Pausar Turno para que el sistema deje de asignarle nuevos clientes.

B. Cortes Financieros y Cálculo de Utilidad (Reportes.jsp)

1. Ingresa al módulo Reportes y Comisiones.
2. Selecciona el rango de fechas mediante los campos Fecha Inicio y Fecha Fin (por ejemplo, corte semanal o mensual) y haz clic en Filtrar.
3. El sistema calculará en tiempo real tres indicadores clave basados en las citas con estado COMPLETADA:
	• Ingresos Brutos Totales: Suma total cobrada a clientes en el periodo.
	• Total Comisiones Barberos (50%): Monto total a liquidar al equipo de barberos.
	• Utilidad Neta Barbería (50%): Ganancia libre para el negocio.
4. En la tabla inferior podrás consultar el desglose individual por barbero (servicios realizados, total generado y comisión exacta a pagar).