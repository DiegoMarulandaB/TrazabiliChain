# Sprint 3 — Recorrido extremo a extremo y paquete de evidencia

## Objetivo

Este entregable documenta la validación del recorrido de trazabilidad en
Stellar Testnet y prepara la evidencia reproducible solicitada para la entrega.
El alcance comprende:

1. probar el anclaje autorizado y el rechazo de una operación no autorizada;
2. comprobar que la consulta pública no revela datos privados;
3. corregir fallos encontrados en la aplicación o el contrato;
4. registrar resultados, configuración y límites conocidos.

## Estado de revisión

Revisión realizada el `2026-12-03` sobre el estado actual del repositorio:

- Contrato: `CDQ3KMIYUH76AVRII2CCR2CEXYRRL5HYAWSMB4VRZ6ZFHYGFU2NFDM5T`.
- Pruebas del contrato: `3` aprobadas, con autorización, revocación, historial
  append-only y TTL verificados.
- Cliente TypeScript: `pnpm typecheck` aprobado sin errores.
- Artefacto WASM confirmado: `3439 bytes`.
- SHA-256 confirmado:
  `554eca407534c5ae22e0fd9c6bae59b977aa67d705037618d9a485f63febb253`.
- Configuración pública de Testnet presente en `.env.example` y en el cliente.
- Pendiente final: aislamiento RLS probado entre dos cuentas Supabase
  autenticadas distintas.

## Configuración Testnet

- Red: `Stellar Testnet`.
- RPC: `https://soroban-testnet.stellar.org`.
- Contrato: `CDQ3KMIYUH76AVRII2CCR2CEXYRRL5HYAWSMB4VRZ6ZFHYGFU2NFDM5T`.
- Explorador: [contrato en Stellar Expert](https://stellar.expert/explorer/testnet/contract/CDQ3KMIYUH76AVRII2CCR2CEXYRRL5HYAWSMB4VRZ6ZFHYGFU2NFDM5T).
- Administrador: identidad local `alice`, dirección `GATUSNRO74TQOYAVPNBPANK7RYGAVBJ4HBN65HN3BBK7RYRSE5TR5QBX`.
- Aplicación pública: [https://trazabilichain.vercel.app/](https://trazabilichain.vercel.app/).

Variables públicas requeridas:

```env
NEXT_PUBLIC_STELLAR_NETWORK=testnet
NEXT_PUBLIC_SOROBAN_RPC_URL=https://soroban-testnet.stellar.org
NEXT_PUBLIC_TRACEABILITY_CONTRACT_ID=CDQ3KMIYUH76AVRII2CCR2CEXYRRL5HYAWSMB4VRZ6ZFHYGFU2NFDM5T
```

No reutilizar este ID ni estas configuraciones en Mainnet. Las pruebas
destruyen o revocan actores temporales y no deben usar datos privados reales.

## Artefacto verificable

- Archivo WASM: `frontend/soroban-TrazabiliChain/target/wasm32v1-none/release/traceability_registry.wasm`.
- Tamaño optimizado: `3439 bytes`.
- SHA-256 local/desplegado: `554eca407534c5ae22e0fd9c6bae59b977aa67d705037618d9a485f63febb253`.
- Contrato anterior usado como referencia: `CBOJPR4LUMXN3YMO5QAM76XPIMYHFL23OYBGB5HHYSS45WCIXREQETNZ`.
- SHA-256 del contrato anterior: `dce43fd12375dc01cf858563c1130410e33d107601b3099e13e6b202a49598bb`.

Comando reproducible:

```bash
sha256sum frontend/soroban-TrazabiliChain/target/wasm32v1-none/release/traceability_registry.wasm
```

## Resultados de pruebas

### Pruebas locales

- `cargo test --package traceability-registry`: 3 pruebas aprobadas.
- `pnpm typecheck`: sin errores.
- Los casos cubren el historial append-only, actor autorizado/no autorizado,
  revocación y extensión de TTL.

### Consulta pública en Testnet

Se ejecutó una consulta real contra el contrato vigente para un lote sin datos:

```text
lot_id = sprint3-public-query
event_count = 0
```

También se simuló una consulta de `event_hash` sobre un lote inexistente:

```text
lot_id = sprint3-private
event_index = 0
resultado = null
```

La consulta confirmó que una lotización desconocida no devuelve un hash privado
ni expone metadatos personales. Cualquier persona puede leer un índice público,
pero el contrato solo almacena lotización, índice y hash de 32 bytes.

## Recorrido de autorización

La validación previa del contrato verificó el siguiente flujo con una cuenta
temporal eliminada después de la prueba:

1. un actor no autorizado intentó registrar el evento y recibió
   `HostError: Error(Contract, #1)`;
2. el administrador autorizó al actor;
3. el actor registró un hash y el lote pasó a tener una entrada;
4. el administrador revocó al actor;
5. el mismo actor recibió nuevamente `HostError: Error(Contract, #1)`;
6. el conteo del lote permaneció en `1`.

Evidencia on-chain existente:

- Autorización temporal: [2a76c647320272af313b6f838980037f273253db7c83cd1efe96ac95f1858695](https://stellar.expert/explorer/testnet/tx/2a76c647320272af313b6f838980037f273253db7c83cd1efe96ac95f1858695).
- Registro temporal: [dd1f332e4aa058672afb7f010238a9385928a66dc901e1735d6bfce48f9ec613](https://stellar.expert/explorer/testnet/tx/dd1f332e4aa058672afb7f010238a9385928a66dc901e1735d6bfce48f9ec613).
- Revocación temporal: [96060b1596a03dd33331d314c2bd9962224de00e1740c0a44f69e51fd2477ec5](https://stellar.expert/explorer/testnet/tx/96060b1596a03dd33331d314c2bd9962224de00e1740c0a44f69e51fd2477ec5).

- Instalación/upload del WASM: [682fd8c7ceff9b58a711f91810af66d2523ad91c34f573f10d9b496816cf164f](https://stellar.expert/explorer/testnet/tx/682fd8c7ceff9b58a711f91810af66d2523ad91c34f573f10d9b496816cf164f).
- Despliegue/instancia: [bde712df97e911231cfad2c4b2e680cccc6c3cec9c821b55d82f6cc8ffbd495c](https://stellar.expert/explorer/testnet/tx/bde712df97e911231cfad2c4b2e680cccc6c3cec9c821b55d82f6cc8ffbd495c).

## Flujo funcional demostrado

La aplicación apunta al contrato desplegado en Testnet y permite:

- conectar una wallet compatible;
- comprobar que la passphrase coincide con Testnet;
- ocultar el anclaje si el último hash coincide;
- simular y firmar el registro;
- consultar el conteo y el último hash;
- rechazar en la interfaz a wallets no autorizadas;
- autorizar o revocar actores desde la wallet administradora.

La interfaz no trata los perfiles como identidades verificadas ni sustituye la
autorización on-chain. Comprador, Auditor y Consumidor son perfiles de consulta
o preparación y no deben firmar un anclaje.

## Privacidad y consulta pública

- El contrato no almacena nombre de persona, correo, imagen ni datos privados
  de Supabase.
- La consulta pública conoce únicamente el `lot_id`, el índice y el hash.
- La tabla privada de Supabase debe estar protegida por RLS
  (`owner_id = auth.uid()`).
- La vista pública debe devolver solo lotes publicados y campos permitidos.
- Publicar un lote hace públicos los detalles habilitados por esa acción;
  no hacer público el lote no lo incluye en la ficha QR pública.

### Resultado de consulta pública

Se consultó desde el rol anónimo la ficha pública del lote
`c4c6ba7a-6429-4018-91c8-2143d6f28e6d`. La vista pública respondió HTTP 200 y
devolvió la proyección permitida (`product`, `characteristics`, `origin`,
`organization`, `events`, `certificates` y hashes), sin campos de propietario,
correo, usuario, credenciales ni rutas de almacenamiento. No se encontraron
datos con formato de correo en los valores de texto revisados.

La misma consulta anónima a la tabla privada `traceability_lots` respondió
HTTP 401. La política RLS de la migración limita el acceso autenticado a
`owner_id = auth.uid()`.

**Límite de publicación:** esta ficha tiene `isPublic = true`; la proyección
incluye `photoDataUrl`, por lo que la foto del producto es pública en este lote.
Solo debe publicarse una imagen aprobada para difusión. Los archivos privados
de eventos/certificados no forman parte de la vista, que expone sus hashes.
La prueba adicional de aislamiento entre dos cuentas autenticadas queda
pendiente; no se presenta como validada.

## Evidencia del flujo actualizado

Se actualizó `NEXT_PUBLIC_TRACEABILITY_CONTRACT_ID` en Vercel y se redeplegó la
aplicación. La revisión de los bundles JavaScript de producción confirma que
ahora contienen el ID vigente
`CDQ3KMIYUH76AVRII2CCR2CEXYRRL5HYAWSMB4VRZ6ZFHYGFU2NFDM5T`; ya no se encontró el
ID anterior en los bundles revisados.

Capturas del flujo desde la aplicación publicada:

![Imagén del lote](image.png)

![Autorización de una wallet de trabajo desde el perfil Administrador](image-7.png)

![Confirmación de wallet para registrar el lote](image-8.png)

![Estado del anclaje consultado en la aplicación](image-9.png)

![QR de consulta](image-3.png)

### Autorización y anclaje en el contrato vigente

Las siguientes transacciones fueron confirmadas como exitosas en Stellar
Testnet. La decodificación de sus operaciones confirma que ambas invocaron el
contrato vigente `CDQ3KMIYUH76AVRII2CCR2CEXYRRL5HYAWSMB4VRZ6ZFHYGFU2NFDM5T`:

- Administrador: `GATUSNRO74TQOYAVPNBPANK7RYGAVBJ4HBN65HN3BBK7RYRSE5TR5QBX`.
- Wallet de trabajo autorizada: `GDYH53SHHFH4PEIP5G6KV5NONXCGVTKR4MBED7LYJJW5ULWNT6RLQVIX`.
- [Autorización confirmada (`authorize_actor`)](https://stellar.expert/explorer/testnet/tx/1db7ed524abb7c29ad9c7d416f49524f7bd61b1fd2030364e4c40a0e76c49945).
- [Anclaje confirmado (`record_event`)](https://stellar.expert/explorer/testnet/tx/6f7744561c8349b409251268606b1258a1de97d0122e30456ea83a2801bf2aaa).
- Lote: `c4c6ba7a-6429-4018-91c8-2143d6f28e6d`.
- Índice del evento: `0`.
- Hash registrado: `8a4c41e1e8ecf6803749f90c253d0d287125ce146d1f7ece542a81e6e3f73b94`.
- La consulta desde la aplicación mostró un anclaje y que la última huella
  coincide con la información actual del lote (captura [Estado del anclaje consultado en la aplicación](image-9.png)).

Capturas en stellar.expert [Wallet autorizada](image-10.png) e [Huella confirmada para café orgánico y QR de consulta](image-11.png) corresponden a
operaciones del contrato vigente
`CDQ3KMIYUH76AVRII2CCR2CEXYRRL5HYAWSMB4VRZ6ZFHYGFU2NFDM5T`;

### Rechazo de operación no autorizada en Testnet

Después de confirmar el anclaje, el administrador revocó la wallet temporal con la transacción
[3cd1f3fbf0ddb188f004a5dda7871c0c21cce30056aee0d2318968b30f94fb6f](https://stellar.expert/explorer/testnet/tx/3cd1f3fbf0ddb188f004a5dda7871c0c21cce30056aee0d2318968b30f94fb6f).
Al simular otro `record_event` desde esa wallet, Stellar rechazó la operación
con `HostError: Error(Contract, #1)`. La simulación falló antes del envío: no
se generó una transacción de escritura ni se añadió un evento.

Después del rechazo, la consulta mantuvo `event_count = 1` y el hash del índice
`0` siguió siendo
`8a4c41e1e8ecf6803749f90c253d0d287125ce146d1f7ece542a81e6e3f73b94`. La wallet
temporal queda revocada al finalizar la prueba.

### Prueba CLI previa (no usar para comparar el hash del lote)

Una prueba directa anterior en el contrato vigente registró el valor
`006174be5dc21024103ceaebd7ed7e55665d89db5ec997b4f7f1525758bf265b` para otro
ID de lote. El argumento hexadecimal enviado a esa prueba estaba incompleto y
el valor no coincide con el hash mostrado por la aplicación; por tanto, no se
usa como evidencia de coincidencia. El flujo posterior desde la aplicación,
documentado arriba, es la evidencia válida para el lote actual.

Las pruebas locales y la consulta pública del lote inexistente están verificadas:

- `cargo test --package traceability-registry`: 3 pruebas aprobadas.
- `pnpm typecheck`: aprobado.
- Consulta pública realizada: lote `sprint3-public-query`, `event_count = 0`.
- Transacción de consulta: [d85563203dae2ae479604a3a38dce0ed189af0f8865bebb7c64f8eac0c24b927](https://stellar.expert/explorer/testnet/tx/d85563203dae2ae479604a3a38dce0ed189af0f8865bebb7c64f8eac0c24b927).

Evidencia adicional pendiente para el cierre administrativo:

- probar el aislamiento RLS entre dos cuentas Supabase autenticadas; la
  consulta anónima ya fue rechazada en la tabla privada y la vista pública fue
  inspeccionada.

## Comandos reproducibles

```bash
cd frontend/soroban-TrazabiliChain
cargo test --package traceability-registry
pnpm typecheck
stellar contract invoke \
  --id CDQ3KMIYUH76AVRII2CCR2CEXYRRL5HYAWSMB4VRZ6ZFHYGFU2NFDM5T \
  --source-account alice \
  --network testnet \
  -- event_count --lot_id sprint3-public-query

# Test negativo: requiere que sprint3-actor ya esté revocado.
stellar contract invoke \
  --id CDQ3KMIYUH76AVRII2CCR2CEXYRRL5HYAWSMB4VRZ6ZFHYGFU2NFDM5T \
  --source-account sprint3-actor \
  --network testnet \
  -- record_event \
  --actor GDYH53SHHFH4PEIP5G6KV5NONXCGVTKR4MBED7LYJJW5ULWNT6RLQVIX \
  --lot_id c4c6ba7a-6429-4018-91c8-2143d6f28e6d \
  --event_hash aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
```

## Lista de verificación

- [x] Contrato vigente identificado y enlazado.
- [x] WASM localizado y SHA-256 registrado.
- [x] Pruebas unitarias de autorización aprobadas.
- [x] Cliente TypeScript validado con `pnpm typecheck`.
- [x] Consulta pública a un lote inexistente ejecutada.
- [x] Resultado público sin hash privado comprobado.
- [x] Instalación y despliegue del contrato registrados.
- [x] Configuración Testnet documentada.
- [x] Limitaciones conocidas documentadas.
- [x] Prueba de autorización y revocación de actor en el contrato vigente.
- [x] Wallet de trabajo autorizada desde la aplicación publicada.
- [x] Anclaje desde la aplicación publicado con el hash exacto del lote.
- [x] Consulta confirma que el hash on-chain coincide con el hash de la aplicación.
- [x] Operación no autorizada rechazada en Testnet sin alterar el historial.
- [x] Tabla privada rechaza acceso anónimo; vista pública inspeccionada.
- [x] Vercel redeplegado y bundle de producción con el ID del contrato vigente.
- [x] Capturas del flujo de aplicación adjuntas.
- [ ] Prueba manual de aislamiento RLS entre dos cuentas Supabase autenticadas.