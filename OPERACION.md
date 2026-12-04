# Escuela Segura Venezuela — operación v2
## Acceso
Ingresar en https://escuelasegura.movidasst.com/ con la cédula/documento y código de cinco caracteres del Directorio. No se pide correo, contraseña nueva ni registro adicional. La función escuela-segura-login valida las credenciales en Supabase, aplica límites de intentos por documento y crea una sesión vinculada a la identidad existente.
## Voluntariado
1. El integrante solicita incorporación y elige áreas, modalidad, disponibilidad y consentimiento de publicación.
2. Coordinación ingresa con sus credenciales de integrante. El permiso de administración proviene de administradores_portal.
3. En Mi espacio → Coordinación del voluntariado puede buscar, activar, rechazar, suspender o devolver a revisión.
4. Solo los voluntarios activos con consentimiento aparecen en el listado público. Los pendientes o suspendidos no pueden gestionar expedientes escolares.
5. Coordinación asigna otros voluntarios activos desde el expediente de cada escuela.
## Escuelas
Registrar los datos institucionales, población y autorización. Dirección, contacto y observaciones son privados. Coordinación revisa y publica la ficha; modificar datos públicos desde una cuenta no administradora retira su publicación hasta nueva revisión. Los instrumentos técnicos y planes de acción permanecen privados. Nunca registrar información identificable de menores.
## Diseño
Identidad horizontal oficial del HUB, colores #007B85 #00205b #70ad47 #ffb600, tipografía Inter, navegación inferior SVG. Pantallas independientes.
## Verificación y pendientes
La base y las reglas de aprobación están implementadas; se comprobó que el acceso anónimo no puede leer expedientes ni ejecutar la función de credenciales, y que un integrante no puede autoaprobarse. Falta prueba de ingreso con una cuenta real y confirmación visual del dominio. Mapa geográfico, credenciales/QR y Moodle se posponen. La imagen Open Graph apunta a preview.jpg, que debe estar subida al repositorio.
