# ❓ FAQ y Troubleshooting

**¿Por qué usaron JWT y no sesiones normales?**
Porque JWT es *stateless*. El servidor no gasta memoria guardando sesiones, lo cual es ideal para APIs REST modernas. El token viaja en el header `Authorization` en cada petición.

**¿Qué pasa si Mercado Pago manda el webhook dos veces?**
Nuestro `PedidoService.confirmarPago()` es **idempotente**. Si el pedido ya está en estado `PAGADO`, la función corta la ejecución y devuelve `OK`. Esto evita que se descuente el stock dos veces por el mismo pago.

**¿Por qué la imagen 360° no carga a veces?**
El visor 360° requiere que la imagen subida sea exactamente un patrón de **6x6** (36 frames). Si suben una imagen normal de 1 solo frame, el canvas va a recortar mal. En el panel de Admin está aclarado: "Imagen 360 (6x6)".

**El backend tarda en responder la primera vez.**
Asegurarse de que el monitor de **UptimeRobot** esté activo y sin errores. Debe apuntar a `https://bitwars-backend-latest.onrender.com/api/productos`.