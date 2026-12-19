# WorkNova · Suite de Talento

Sistema de gestión de RR.HH. que corre 100 % en el navegador, sin servidor ni Base44.
Se publica con GitHub Pages: la página de inicio (`index.html`) lleva con "Iniciar sesión" al sistema (`sistema.html`). Todos los archivos van en la raíz del repositorio, sin carpetas.

## Secciones
**General:** Dashboard (gráficos, alertas, ausentes del día, cumpleaños y feriados) · Mi Portal (personal y de departamento) · Chat · Calendario · Asistencia (fichadas) · Organigrama
**Gestión de talento:** Empleados (ficha, recibos, exportar a Excel, liquidar el mes) · Reclutamiento (tablero arrastrable) · Permisos · Evaluaciones · Objetivos · Capacitación · Documentos · Aprobaciones · Sucesión
**Administración:** Reportes (indicadores y exportaciones) · Empresa (datos y respaldo) · Usuarios y roles · Historial de cambios

## Novedades v2
- Roles: Administrador, Recursos Humanos, Jefe de área y Empleado.
- Restablecer contraseñas con clave temporal y cierre de sesión tras 30 min sin actividad.
- Historial de cambios: quién creó, modificó o eliminó cada registro.
- Modo oscuro y buscador global (Ctrl + K).
- Asistencia con reloj de fichada, carga manual y exportación mensual.
- Calendario con feriados nacionales 2026 (editables), ausencias, cumpleaños y capacitaciones.
- Recibos con aportes automáticos (Jubilación 11 %, Ley 19.032 3 %, Obra social 3 %, cuota sindical opcional). Es una liquidación simplificada: no reemplaza a un sistema de sueldos ni el asesoramiento contable.
- Exportación a Excel (CSV) de empleados, permisos, evaluaciones, recibos, candidatos, capacitaciones, asistencia e historial.

## Cómo funciona
- **Primer uso:** la primera cuenta que se crea en un navegador es la del administrador. Las siguientes quedan pendientes hasta que el administrador las aprueba en "Aprobación Usuarios".
- **Roles:** Administrador (todo), Recursos Humanos (toda la gestión salvo usuarios e historial), Jefe de área (además del portal personal, el Portal Departamento y la asistencia de su área) y Empleado. Quien tiene un puesto de Director/Gerente/Jefe/Coordinador también ve el Portal Departamento.
- **Datos:** se guardan en el `localStorage` del navegador. Cada computadora/navegador tiene su propia base. Para pasar datos de una a otra, o como copia de seguridad: Empresa → Respaldo de datos → Descargar / Restaurar.
- **Límites:** al no haber servidor, el chat y las aprobaciones sólo se comparten entre usuarios que entran en el mismo navegador, y los archivos subidos tienen un máximo de 2 MB.

## Portal Departamento (v3)
Resumen del área con presentes del día, alertas, próximas ausencias y cumpleaños · Equipo con antigüedad, desempeño y matriz de habilidades · Asistencia semanal · Comunicados con confirmación de lectura · Chat del área integrado · Aprobaciones con aviso de superposición de ausencias y revisión de documentos · Inscripción del equipo a capacitaciones · Informe del área en Excel.

## Novedades v4
- **Saldo de vacaciones (LCT arts. 150 a 153):** 14, 21, 28 o 35 días corridos según antigüedad al 31/12; 1 día cada 20 trabajados si ingresó en la segunda mitad del año. Se puede fijar a mano por empleado (convenio). Se ve en Mi Portal y en la ficha, avisa si una solicitud supera el saldo, y en Permisos → "Saldos de vacaciones" hay una tabla exportable.
- **Aguinaldo (SAC):** Empleados → Aguinaldo. Calcula el 50 % de la mejor remuneración bruta del semestre (recibos cargados o salario de la ficha), proporcional a los días trabajados, con vista previa antes de generar los recibos. El Dashboard avisa cuando falta liquidarlo. Liquidación simplificada: verificarla con el contador.
- **Fechas en hora local:** antes, después de las 21 h el sistema tomaba el día siguiente (fichadas, vencimientos, ausentes de hoy).
- Confirmaciones en ventana propia (en vez del cuadro del navegador) y las ventanas se cierran al cambiar de sección.

## Novedades v5 (materiales de la cátedra)
- **Evaluaciones con planillas Modelo A y Modelo B:** el Modelo A usa la escala Malo / Regular / Bueno / Muy bueno sobre 5 aptitudes. El Modelo B califica 7 factores de 1 a 10 y da el resultado (Bajo desempeño, Regular, Bueno, Muy bueno, Superior). Se suma el campo "Necesidades de capacitación" y la planilla se imprime con espacio para las firmas.
- **Perfiles de puesto** (Reclutamiento → Perfiles de puesto): misión, funciones, competencias, estudios, idiomas, experiencia y canales de convocatoria, para imprimir. Vienen cargados Coordinador/a de Atención al Cliente y Coordinador/a de Formación y Desarrollo.
- **Auditoría de RR.HH.** (Administración): el cuestionario completo, con 8 secciones y 41 preguntas. Cada pregunta lleva una valoración y el resultado, se calcula el % de cumplimiento por sección y se puede sacar el informe en PDF o Excel.
- **Propuesta de capacitación:** cada programa guarda el diagnóstico, las técnicas de relevamiento, los objetivos general y específicos, la estructura, los contenidos, la metodología y la evaluación del proceso, e imprime la propuesta.
- **Baja de empleados con motivo y fecha:** el legajo queda inactivo en lugar de borrarse. Reportes suma el gráfico "Bajas por motivo".

## Archivos
- `index.html` — página de inicio
- `sistema.html` — punto de entrada del sistema
- `app.js` — sesión, menú, acceso y utilidades
- `views.js` — todas las secciones
- `db.js` — datos locales y datos de ejemplo
- `styles.css` — estilos
- `lucide.min.js` — íconos
