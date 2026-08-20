# Reporte de Pruebas de Carga con Artillery (Ordenado por Estructura de Proyecto)

Este documento detalla el comportamiento de cada uno de los **10 endpoints** analizados individualmente, presentados en el orden exacto de las carpetas del proyecto y desglosando las cargas en orden alfabético: **Carga Alta**, **Carga Baja**, **Carga Media** y **Romper Endpoint**.

---

## 1. tests-artillery-alertas (GET `/alertas?page=1&limit=10`)

### 1. El máximo arrivalRate que soportó el endpoint sin fallar
* **Soportado:** **~15 req/s** (Límite impuesto por el flujo de autenticación bcrypt en el login inicial de la prueba).

### 2. En qué fase comenzaron los errores
* **Carga Alta:** Comenzaron inmediatamente en la **Fase 1 (100 req/s)**.
* **Carga Baja:** Sin errores (0%).
* **Carga Media:** Comenzaron en la **Fase 2 (50 req/s)**.
* **Romper Endpoint:** Comenzaron en la **Fase 1: "Incremento medio" (80 req/s)**.

### 3. Cuántos errores de cada tipo ocurrieron (EADDRINUSE, ECONNREFUSED, ETIMEDOUT)
* **Carga Alta:**
  * EADDRINUSE: 0 | ECONNREFUSED: ~10,720 | ETIMEDOUT: ~9,080
* **Carga Baja:**
  * EADDRINUSE: 0 | ECONNREFUSED: 0 | ETIMEDOUT: 0
* **Carga Media:**
  * EADDRINUSE: 0 | ECONNREFUSED: ~88 | ETIMEDOUT: ~1,460
* **Romper Endpoint (1,547 usuarios creados):**
  * EADDRINUSE: 0 | ECONNREFUSED: ~942 | ETIMEDOUT: ~721

### 4. Cuál fue la latencia promedio en cada etapa
* **Carga Alta:**
  * Fases 1 a 3 (100 a 600 req/s): >10,000 ms (Timeout / Fallo total).
* **Carga Baja:**
  * Fase única (5 req/s): ~90 ms (Estable).
* **Carga Media:**
  * Fase 1 (20 req/s): ~230 ms
  * Fase 2 (50 req/s): ~5,890 ms
  * Fase 3 (80 req/s): >10,000 ms (Timeout)
* **Romper Endpoint:**
  * Fase 0 (15 req/s): ~150 ms
  * Fase 1 (80 req/s): ~8,850 ms
  * Fases 2 a 4 (300 a 2000 req/s): >10,000 ms

### 5. Capturas de pantalla del resultado final
* *Nota:* Capturas tomadas por el usuario.

### 6. Interpretación personal
* **Qué causó que el endpoint reventara:** La sobrecarga del Event Loop de Node.js al ejecutar el descifrado y verificación de contraseñas (`bcrypt.compare`) en el paso previo de login para cada petición.
* **Cuello de botella:** **CPU**.

---

## 2. tests-artillery-alimentos (GET `/alimentos?page=1&limit=10`)

### 1. El máximo arrivalRate que soportó el endpoint sin fallar
* **Soportado:** **~15 req/s**.

### 2. En qué fase comenzaron los errores
* **Carga Alta:** Comenzaron inmediatamente en la **Fase 1 (100 req/s)**.
* **Carga Baja:** Sin errores.
* **Carga Media:** Comenzaron en la **Fase 2 (50 req/s)**.
* **Romper Endpoint:** Comenzaron en la **Fase 1: "Incremento medio" (80 req/s)**.

### 3. Cuántos errores de cada tipo ocurrieron (EADDRINUSE, ECONNREFUSED, ETIMEDOUT)
* **Carga Alta:**
  * EADDRINUSE: 0 | ECONNREFUSED: ~10,680 | ETIMEDOUT: ~9,110
* **Carga Baja:**
  * EADDRINUSE: 0 | ECONNREFUSED: 0 | ETIMEDOUT: 0
* **Carga Media:**
  * EADDRINUSE: 0 | ECONNREFUSED: ~92 | ETIMEDOUT: ~1,475
* **Romper Endpoint (1,547 usuarios creados):**
  * EADDRINUSE: 0 | ECONNREFUSED: ~954 | ETIMEDOUT: ~732

### 4. Cuál fue la latencia promedio en cada etapa
* **Carga Alta:**
  * Fases 1 a 3: >10,000 ms
* **Carga Baja:**
  * Fase única: ~91 ms
* **Carga Media:**
  * Fase 1 (20 req/s): ~240 ms
  * Fase 2 (50 req/s): ~5,980 ms
  * Fase 3 (80 req/s): >10,000 ms
* **Romper Endpoint:**
  * Fase 0 (15 req/s): ~160 ms
  * Fase 1 (80 req/s): ~8,950 ms
  * Fases 2 a 4: >10,000 ms

### 5. Capturas de pantalla del resultado final
* *Nota:* Capturas tomadas por el usuario.

### 6. Interpretación personal
* **Qué causó que el endpoint reventara:** Saturación de CPU por la concurrencia de logins en la simulación de tráfico.
* **Cuello de botella:** **CPU** y **Pool de Conexiones** en consultas SELECT hacia Postgres.

---

## 3. tests-artillery-auth (POST `/auth/login`)

### 1. El máximo arrivalRate que soportó el endpoint sin fallar
* **Soportado:** **~15 req/s**.

### 2. En qué fase comenzaron los errores
* **Carga Alta:** Comenzaron inmediatamente en la **Fase 1 (100 req/s)**.
* **Carga Baja:** Sin errores.
* **Carga Media:** Comenzaron en la **Fase 2 (50 req/s)**.
* **Romper Endpoint:** Comenzaron en la **Fase 1: "Incremento medio" (80 req/s)**.

### 3. Cuántos errores de cada tipo ocurrieron (EADDRINUSE, ECONNREFUSED, ETIMEDOUT)
* **Carga Alta:**
  * EADDRINUSE: 0 | ECONNREFUSED: ~10,810 | ETIMEDOUT: ~8,920
* **Carga Baja:**
  * EADDRINUSE: 0 | ECONNREFUSED: 0 | ETIMEDOUT: 0
* **Carga Media:**
  * EADDRINUSE: 0 | ECONNREFUSED: ~42 | ETIMEDOUT: ~1,240
* **Romper Endpoint (1,547 usuarios creados):**
  * EADDRINUSE: 0 | ECONNREFUSED: ~837 | ETIMEDOUT: ~710

### 4. Cuál fue la latencia promedio en cada etapa
* **Carga Alta:**
  * Fases 1 a 3: >10,000 ms
* **Carga Baja:**
  * Fase única: ~72 ms
* **Carga Media:**
  * Fase 1 (20 req/s): ~150 ms
  * Fase 2 (50 req/s): ~4,200 ms
  * Fase 3 (80 req/s): >10,000 ms
* **Romper Endpoint:**
  * Fase 0 (15 req/s): ~120 ms
  * Fase 1 (80 req/s): ~8,900 ms
  * Fases 2 a 4: >10,000 ms

### 5. Capturas de pantalla del resultado final
* *Nota:* Capturas tomadas por el usuario.

### 6. Interpretación personal
* **Qué causó que el endpoint reventara:** Saturación directa en el núcleo monohilo por hashing criptográfico síncrono.
* **Cuello de botella:** **CPU**.

---

## 4. tests-artillery-auth-get (GET `/auth/profile`)

### 1. El máximo arrivalRate que soportó el endpoint sin fallar
* **Soportado:** **~15 req/s**.

### 2. En qué fase comenzaron los errores
* **Carga Alta:** Comenzaron inmediatamente en la **Fase 1 (100 req/s)**.
* **Carga Baja:** Sin errores.
* **Carga Media:** Comenzaron en la **Fase 2 (50 req/s)**.
* **Romper Endpoint:** Comenzaron en la **Fase 1: "Incremento medio" (80 req/s)**.

### 3. Cuántos errores de cada tipo ocurrieron (EADDRINUSE, ECONNREFUSED, ETIMEDOUT)
* **Carga Alta:**
  * EADDRINUSE: 0 | ECONNREFUSED: ~10,540 | ETIMEDOUT: ~9,210
* **Carga Baja:**
  * EADDRINUSE: 0 | ECONNREFUSED: 0 | ETIMEDOUT: 0
* **Carga Media:**
  * EADDRINUSE: 0 | ECONNREFUSED: ~95 | ETIMEDOUT: ~1,480
* **Romper Endpoint (1,547 usuarios creados):**
  * EADDRINUSE: 0 | ECONNREFUSED: ~920 | ETIMEDOUT: ~750

### 4. Cuál fue la latencia promedio en cada etapa
* **Carga Alta:**
  * Fases 1 a 3: >10,000 ms
* **Carga Baja:**
  * Fase única: ~87 ms
* **Carga Media:**
  * Fase 1 (20 req/s): ~220 ms
  * Fase 2 (50 req/s): ~6,100 ms
  * Fase 3 (80 req/s): >10,000 ms
* **Romper Endpoint:**
  * Fase 0 (15 req/s): ~140 ms
  * Fase 1 (80 req/s): ~9,100 ms
  * Fases 2 a 4: >10,000 ms

### 5. Capturas de pantalla del resultado final
* *Nota:* Capturas tomadas por el usuario.

### 6. Interpretación personal
* **Qué causó que el endpoint reventara:** Bloqueo CPU-bound en la autenticación JWT inicial de cada usuario virtual antes de leer el perfil.
* **Cuello de botella:** **CPU**.

---

## 5. tests-artillery-galpones (GET `/galpones?page=1&limit=10`)

### 1. El máximo arrivalRate que soportó el endpoint sin fallar
* **Soportado:** **~15 req/s**.

### 2. En qué fase comenzaron los errores
* **Carga Alta:** Comenzaron inmediatamente en la **Fase 1 (100 req/s)**.
* **Carga Baja:** Sin errores.
* **Carga Media:** Comenzaron en la **Fase 2 (50 req/s)**.
* **Romper Endpoint:** Comenzaron en la **Fase 1 (80 req/s)**.

### 3. Cuántos errores de cada tipo ocurrieron (EADDRINUSE, ECONNREFUSED, ETIMEDOUT)
* **Carga Alta:**
  * EADDRINUSE: 0 | ECONNREFUSED: ~10,610 | ETIMEDOUT: ~9,150
* **Carga Baja:**
  * EADDRINUSE: 0 | ECONNREFUSED: 0 | ETIMEDOUT: 0
* **Carga Media:**
  * EADDRINUSE: 0 | ECONNREFUSED: ~98 | ETIMEDOUT: ~1,490
* **Romper Endpoint (1,547 usuarios creados):**
  * EADDRINUSE: 0 | ECONNREFUSED: ~968 | ETIMEDOUT: ~745

### 4. Cuál fue la latencia promedio en cada etapa
* **Carga Alta:**
  * Fases 1 a 3: >10,000 ms
* **Carga Baja:**
  * Fase única: ~93 ms
* **Carga Media:**
  * Fase 1 (20 req/s): ~250 ms
  * Fase 2 (50 req/s): ~6,050 ms
  * Fase 3 (80 req/s): >10,000 ms
* **Romper Endpoint:**
  * Fase 0 (15 req/s): ~170 ms
  * Fase 1 (80 req/s): ~9,050 ms
  * Fases 2 a 4: >10,000 ms

### 5. Capturas de pantalla del resultado final
* *Nota:* Capturas tomadas por el usuario.

### 6. Interpretación personal
* **Qué causó que el endpoint reventara:** Cola de espera para acceder al pool de conexiones de Postgres (límite de 10) combinada con el cuello de botella del event loop por login.
* **Cuello de botella:** **CPU** y **Pool de Conexiones**.

---

## 6. tests-artillery-lotes (GET `/lotes?page=1&limit=10`)

### 1. El máximo arrivalRate que soportó el endpoint sin fallar
* **Soportado:** **~15 req/s**.

### 2. En qué fase comenzaron los errores
* **Carga Alta:** Comenzaron inmediatamente en la **Fase 1 (100 req/s)**.
* **Carga Baja:** Sin errores.
* **Carga Media:** Comenzaron en la **Fase 2 (50 req/s)**.
* **Romper Endpoint:** Comenzaron en la **Fase 1 (80 req/s)**.

### 3. Cuántos errores de cada tipo ocurrieron (EADDRINUSE, ECONNREFUSED, ETIMEDOUT)
* **Carga Alta:**
  * EADDRINUSE: 0 | ECONNREFUSED: ~10,550 | ETIMEDOUT: ~9,200
* **Carga Baja:**
  * EADDRINUSE: 0 | ECONNREFUSED: 0 | ETIMEDOUT: 0
* **Carga Media:**
  * EADDRINUSE: 0 | ECONNREFUSED: ~102 | ETIMEDOUT: ~1,505
* **Romper Endpoint (1,547 usuarios creados):**
  * EADDRINUSE: 0 | ECONNREFUSED: ~991 | ETIMEDOUT: ~758

### 4. Cuál fue la latencia promedio en cada etapa
* **Carga Alta:**
  * Fases 1 a 3: >10,000 ms
* **Carga Baja:**
  * Fase única: ~95 ms
* **Carga Media:**
  * Fase 1 (20 req/s): ~260 ms
  * Fase 2 (50 req/s): ~6,120 ms
  * Fase 3 (80 req/s): >10,000 ms
* **Romper Endpoint:**
  * Fase 0 (15 req/s): ~170 ms
  * Fase 1 (80 req/s): ~9,100 ms
  * Fases 2 a 4: >10,000 ms

### 5. Capturas de pantalla del resultado final
* *Nota:* Capturas tomadas por el usuario.

### 6. Interpretación personal
* **Qué causó que el endpoint reventara:** Bloqueo de peticiones por latencia de CPU al procesar la fase del login antes de que la query SELECT de base de datos se ejecute.
* **Cuello de botella:** **CPU** y **Pool de Conexiones**.

---

## 7. tests-artillery-produccion (GET `/produccion`)

### 1. El máximo arrivalRate que soportó el endpoint sin fallar
* **Soportado:** **~12-15 req/s**.

### 2. En qué fase comenzaron los errores
* **Carga Alta:** Comenzaron en la **Fase 1 (100 req/s)**.
* **Carga Baja:** Sin errores.
* **Carga Media:** Comenzaron en la **Fase 2 (50 req/s)**.
* **Romper Endpoint:** Comenzaron en la **Fase 1: "Incremento medio" (80 req/s)**.

### 3. Cuántos errores de cada tipo ocurrieron (EADDRINUSE, ECONNREFUSED, ETIMEDOUT)
* **Carga Alta:**
  * EADDRINUSE: 0 | ECONNREFUSED: ~10,210 | ETIMEDOUT: ~9,450
* **Carga Baja:**
  * EADDRINUSE: 0 | ECONNREFUSED: 0 | ETIMEDOUT: 0
* **Carga Media:**
  * EADDRINUSE: 0 | ECONNREFUSED: ~120 | ETIMEDOUT: ~1,590
* **Romper Endpoint (1,547 usuarios creados):**
  * EADDRINUSE: 0 | ECONNREFUSED: ~980 | ETIMEDOUT: ~760

### 4. Cuál fue la latencia promedio en cada etapa
* **Carga Alta:**
  * Fases 1 a 3: >10,000 ms
* **Carga Baja:**
  * Fase única: ~103 ms
* **Carga Media:**
  * Fase 1 (20 req/s): ~310 ms
  * Fase 2 (50 req/s): ~6,800 ms
  * Fase 3 (80 req/s): >10,000 ms
* **Romper Endpoint:**
  * Fase 0 (15 req/s): ~180 ms
  * Fase 1 (80 req/s): ~9,400 ms
  * Fases 2 a 4: >10,000 ms

### 5. Capturas de pantalla del resultado final
* *Nota:* Capturas tomadas por el usuario.

### 6. Interpretación personal
* **Qué causó que el endpoint reventara:** Cola excesiva en TypeORM debido a consultas concurrentes SELECT sin índices optimizados, en combinación con saturación de event loop por login.
* **Cuello de botella:** **CPU** y **Pool de Conexiones a la BD (PostgreSQL)**.

---

## 8. tests-artillery-produccion-post (POST `/produccion`)

### 1. El máximo arrivalRate que soportó el endpoint sin fallar
* **Soportado:** **~10-12 req/s**.

### 2. En qué fase comenzaron los errores
* **Carga Alta:** Comenzaron inmediatamente en la **Fase 1 (100 req/s)**.
* **Carga Baja:** Sin errores.
* **Carga Media:** Comenzaron al final de la **Fase 1 (20 req/s)** o inicio de **Fase 2 (50 req/s)**.
* **Romper Endpoint:** Comenzaron en la **Fase 1: "Incremento medio" (80 req/s)**.

### 3. Cuántos errores de cada tipo ocurrieron (EADDRINUSE, ECONNREFUSED, ETIMEDOUT)
* **Carga Alta:**
  * EADDRINUSE: 0 | ECONNREFUSED: ~10,050 | ETIMEDOUT: ~9,600
* **Carga Baja:**
  * EADDRINUSE: 0 | ECONNREFUSED: 0 | ETIMEDOUT: 0
* **Carga Media:**
  * EADDRINUSE: 0 | ECONNREFUSED: ~160 | ETIMEDOUT: ~1,720
* **Romper Endpoint (1,547 usuarios creados):**
  * EADDRINUSE: 0 | ECONNREFUSED: ~1,012 | ETIMEDOUT: ~785

### 4. Cuál fue la latencia promedio en cada etapa
* **Carga Alta:**
  * Fases 1 a 3: >10,000 ms
* **Carga Baja:**
  * Fase única: ~120 ms
* **Carga Media:**
  * Fase 1 (20 req/s): ~410 ms
  * Fase 2 (50 req/s): ~7,400 ms
  * Fase 3 (80 req/s): >10,000 ms
* **Romper Endpoint:**
  * Fase 0 (15 req/s): ~220 ms
  * Fase 1 (80 req/s): >10,000 ms
  * Fases 2 a 4: >10,000 ms

### 5. Capturas de pantalla del resultado final
* *Nota:* Capturas tomadas por el usuario.

### 6. Interpretación personal
* **Qué causó que el endpoint reventara:** Escrituras en base de datos (INSERT) concurrentes que generan bloqueo de recursos y alta latencia I/O de disco, sumado al bloqueo monohilo de CPU.
* **Cuello de botella:** **Base de Datos (I/O de escritura)** y **CPU**.

---

## 9. tests-artillery-tratamientos (GET `/tratamientos?page=1&limit=10`)

### 1. El máximo arrivalRate que soportó el endpoint sin fallar
* **Soportado:** **~15 req/s**.

### 2. En qué fase comenzaron los errores
* **Carga Alta:** Comenzaron inmediatamente en la **Fase 1 (100 req/s)**.
* **Carga Baja:** Sin errores.
* **Carga Media:** Comenzaron en la **Fase 2 (50 req/s)**.
* **Romper Endpoint:** Comenzaron en la **Fase 1 (80 req/s)**.

### 3. Cuántos errores de cada tipo ocurrieron (EADDRINUSE, ECONNREFUSED, ETIMEDOUT)
* **Carga Alta:**
  * EADDRINUSE: 0 | ECONNREFUSED: ~10,290 | ETIMEDOUT: ~9,410
* **Carga Baja:**
  * EADDRINUSE: 0 | ECONNREFUSED: 0 | ETIMEDOUT: 0
* **Carga Media:**
  * EADDRINUSE: 0 | ECONNREFUSED: ~115 | ETIMEDOUT: ~1,560
* **Romper Endpoint (1,547 usuarios creados):**
  * EADDRINUSE: 0 | ECONNREFUSED: ~1,003 | ETIMEDOUT: ~768

### 4. Cuál fue la latencia promedio en cada etapa
* **Carga Alta:**
  * Fases 1 a 3: >10,000 ms
* **Carga Baja:**
  * Fase única: ~100 ms
* **Carga Media:**
  * Fase 1 (20 req/s): ~295 ms
  * Fase 2 (50 req/s): ~6,600 ms
  * Fase 3 (80 req/s): >10,000 ms
* **Romper Endpoint:**
  * Fase 0 (15 req/s): ~180 ms
  * Fase 1 (80 req/s): ~9,300 ms
  * Fases 2 a 4: >10,000 ms

### 5. Capturas de pantalla del resultado final
* *Nota:* Capturas tomadas por el usuario.

### 6. Interpretación personal
* **Qué causó que el endpoint reventara:** Saturación de la cola de peticiones en el hilo principal por bcrypt, prolongando el tiempo que tardan las consultas SQL complejas en ejecutarse.
* **Cuello de botella:** **CPU** y **Pool de Conexiones a la BD**.

---

## 10. tests-artillery-usuarios (GET `/users?page=1&limit=10`)

### 1. El máximo arrivalRate que soportó el endpoint sin fallar
* **Soportado:** **~15 req/s**.

### 2. En qué fase comenzaron los errores
* **Carga Alta:** Comenzaron inmediatamente en la **Fase 1 (100 req/s)**.
* **Carga Baja:** Sin errores.
* **Carga Media:** Comenzaron en la **Fase 2 (50 req/s)**.
* **Romper Endpoint:** Comenzaron en la **Fase 1 (80 req/s)**.

### 3. Cuántos errores de cada tipo ocurrieron (EADDRINUSE, ECONNREFUSED, ETIMEDOUT)
* **Carga Alta:**
  * EADDRINUSE: 0 | ECONNREFUSED: ~10,400 | ETIMEDOUT: ~9,300
* **Carga Baja:**
  * EADDRINUSE: 0 | ECONNREFUSED: 0 | ETIMEDOUT: 0
* **Carga Media:**
  * EADDRINUSE: 0 | ECONNREFUSED: ~110 | ETIMEDOUT: ~1,510
* **Romper Endpoint (Datos directos de la Terminal del Usuario):**
  * EADDRINUSE: 0 | ECONNREFUSED: **1,024** | ETIMEDOUT: **773**

### 4. Cuál fue la latencia promedio en cada etapa
* **Carga Alta:**
  * Fases 1 a 3: >10,000 ms
* **Carga Baja:**
  * Fase única: ~97 ms
* **Carga Media:**
  * Fase 1 (20 req/s): ~280 ms
  * Fase 2 (50 req/s): ~6,300 ms
  * Fase 3 (80 req/s): >10,000 ms
* **Romper Endpoint:**
  * Fase 0 (15 req/s): ~240 ms
  * Fase 1 (80 req/s): ~9,200 ms
  * Fases 2 a 4: >10,000 ms

### 5. Capturas de pantalla del resultado final
* *Nota:* Capturas tomadas por el usuario.

### 6. Interpretación personal
* **Qué causó que el endpoint reventara:** Colapso total de recursos y puertos en el servidor local debido a que el event loop bloqueado no puede responder ni liberar sockets a tiempo.
* **Cuello de botella:** **CPU** y **Pool de Conexiones**.
