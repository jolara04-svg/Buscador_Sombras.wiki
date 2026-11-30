# Definition of Done (DoD)

**Estado:** propuesta común para usar desde el siguiente cierre de historia.<br>
**Última revisión documental:** 30/11/2026.

Una Historia de Usuario solo se declara **terminada** cuando cumple todos los puntos aplicables de esta lista. Cerrar una issue o completar una tarea no basta, por sí solo, para acreditar la aceptación funcional.

## Lista de comprobación

- [ ] El criterio de aceptación está escrito de forma verificable y no contradice el comportamiento prometido al usuario.
- [ ] El cambio está integrado en la rama principal y se registra el commit, versión o build probado.
- [ ] Se han ejecutado las pruebas automatizadas pertinentes. La Review registra comando, resultado y cualquier prueba no ejecutada.
- [ ] Se ha probado el flujo de usuario en las plataformas afectadas, con dispositivo, sistema operativo/navegador y configuración identificados.
- [ ] Los errores y los casos sin datos tienen una respuesta explícita. No se convierte un valor desconocido en una afirmación de «sol», «sombra» o disponibilidad.
- [ ] Se han actualizado las páginas técnicas, la HU, el backlog y los riesgos afectados. La issue enlaza estas evidencias.
- [ ] No quedan defectos críticos abiertos que impidan el flujo aceptado o puedan ofrecer recomendaciones engañosas.
- [ ] El Product Owner ha comprobado el resultado esperado frente al obtenido y registra su aceptación o los pendientes.

## Evidencia mínima por historia

Registrar en la issue o en la Review:

| Campo | Qué anotar |
|---|---|
| Historia y criterio | ID de HU y criterio comprobado |
| Versión | Commit, rama integrada o build |
| Entorno | Dispositivo/navegador, sistema, configuración y datos usados |
| Entrada | Valores exactos necesarios para repetir la prueba |
| Esperado / obtenido | Resultado esperado y resultado observado |
| Pruebas | Comando, número de pruebas, resultado y limitaciones |
| Decisión | Aceptada, rechazada o pendiente, con responsable de la decisión |

## Comprobaciones específicas del proyecto

### Rutas y sombras

Para comparar rutas, guardar origen, destino, fecha y hora con zona horaria, grafo, modo y preferencia de sombra. Registrar duración, distancia, metros al sol, metros sombreados y metros con cobertura desconocida. Los tramos sin cobertura no se contabilizan como sol ni como sombra. Para HU-14 y HU-15, medir API más renderizado en el dispositivo y build identificados, con diez ejecuciones y percentil 95 de 3 segundos o menos.

### Posición solar y consulta por punto

Probar al menos una fecha de verano y otra de invierno, mediodía y noche, en una ubicación conocida. Documentar la zona horaria de entrada y comparar el resultado con una referencia identificada. La consulta por punto solo puede afirmar sombra diurna si utiliza una máscara geométrica disponible. Sin esa cobertura, debe mostrar «Sombra no calculable».

### Aparcamiento

No aceptar una probabilidad de plaza libre basada solo en el número de solicitudes. La evaluación debe identificar los datos de ocupación, periodo, fórmula/modelo, umbrales de categorías y resultado de validación. Una zona o franja sin datos debe mostrar «Sin datos suficientes» y no un porcentaje sintético.

## Estados recomendados

- **Pendiente:** falta implementar o probar uno o más criterios.
- **En revisión:** implementación integrada, evidencia adjunta y aceptación pendiente.
- **Terminada:** todos los puntos aplicables de la DoD están comprobados y aceptados.
- **Bloqueada:** existe una dependencia o limitación que impide una prueba válida. Debe enlazarse el riesgo o issue que la bloquea.
