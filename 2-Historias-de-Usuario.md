Registro e inicio de sesión HU01

Como usuario, quiero crear una cuenta e iniciar sesión con mi correo y contraseña para acceder de forma segura a mi información financiera personal.

Criterios de aceptación:

El sistema valida que el correo tenga formato correcto y no esté registrado previamente. La contraseña debe tener mínimo 8 caracteres, incluyendo letras y números. Si las credenciales son incorrectas, se muestra un mensaje de error claro. Al iniciar sesión exitosamente, el usuario es redirigido a su panel principal (dashboard). Registrar un gasto HU02

Como usuario, quiero registrar un gasto indicando monto, categoría, fecha y descripción para llevar un control detallado de en qué se me va el dinero.

Criterios de aceptación:

El formulario exige monto (numérico, mayor a 0), categoría y fecha; la descripción es opcional. El gasto se guarda y aparece de inmediato en el historial de movimientos. El usuario puede elegir una categoría existente o crear una nueva. Registrar un ingreso HU03

Como usuario, quiero registrar mis ingresos (sueldo, ventas, etc.) para tener una visión completa de mi balance real (ingresos vs. gastos).

Criterios de aceptación:

El formulario exige monto, fuente/categoría y fecha. El ingreso se refleja en el balance general del dashboard. El usuario puede editar o eliminar un ingreso ya registrado. HU04 – Gestionar categorías personalizadas

Como usuario, quiero crear, editar o eliminar categorías de gasto/ingreso para organizar mis movimientos según mis propios hábitos.

Criterios de aceptación:

El usuario puede crear una categoría con nombre e ícono/color. No se puede eliminar una categoría con movimientos asociados sin antes reasignarlos o confirmarlo explícitamente. Las categorías creadas quedan disponibles al registrar nuevos movimientos. HU05 – Definir un presupuesto mensual

Como usuario, quiero establecer un presupuesto máximo por categoría cada mes para controlar mis gastos y evitar excederme.

Criterios de aceptación:

El usuario puede asignar un monto límite por categoría y por mes. El sistema muestra visualmente (barra de progreso) cuánto del presupuesto se ha consumido. El presupuesto se reinicia automáticamente al iniciar un nuevo mes. HU06 – Recibir alertas de presupuesto

Como usuario, quiero recibir una notificación cuando esté por superar o haya superado mi presupuesto en una categoría para tomar acción a tiempo y evitar sobregastos.

Criterios de aceptación:

Se genera una alerta cuando el gasto acumulado llega al 80% y al 100% del presupuesto definido. La alerta es visible dentro de la app (notificación in-app). El usuario puede desactivar las alertas de una categoría específica si lo desea. HU07 – Visualizar reportes y gráficos

Como usuario, quiero ver gráficos de mis gastos e ingresos por categoría y por período para entender fácilmente mis patrones de consumo.

Criterios de aceptación:

El sistema muestra un gráfico de torta con la distribución de gastos por categoría del mes actual. El usuario puede filtrar el reporte por rango de fechas (semana, mes, año, personalizado). Se muestra un resumen numérico (total ingresos, total gastos, balance) junto al gráfico. HU08 – Consultar historial y filtrar movimientos

Como usuario, quiero ver el historial completo de mis movimientos y filtrarlos por fecha, categoría o tipo para encontrar rápidamente transacciones específicas.

Criterios:

El historial lista los movimientos ordenados por fecha (más reciente primero). El usuario puede filtrar por tipo (ingreso/gasto), categoría y rango de fechas. Cada movimiento se puede editar o eliminar desde esta vista. HU09 – Exportar reportes

Como usuario, quiero exportar mis reportes de ingresos y gastos en PDF o Excel para guardarlos, compartirlos o analizarlos fuera de la app.

Criterios de aceptación:

El usuario puede elegir el formato de exportación (PDF o Excel). El archivo exportado incluye el rango de fechas seleccionado y el resumen de movimientos. El sistema confirma la descarga exitosa o muestra un error si falla. HU10 – Definir metas de ahorro

Como usuario, quiero crear una meta de ahorro con un monto objetivo y una fecha límite para motivarme a ahorrar para algo específico.

Criterios de aceptación:

El usuario puede crear una meta indicando nombre, monto objetivo y fecha límite. El sistema muestra el progreso actual hacia la meta (monto ahorrado / monto objetivo). El usuario puede registrar aportes manuales a la meta desde su balance disponible.