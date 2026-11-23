# Lista de verificación de liberación

Se completa antes de cada paso de `develop` a `main`. Todo cambio en producción (migraciones, retiro de datos, fusión a `main`) requiere el sí explícito de Fernando. Marca cada punto y anota la fecha.

## 1. Código
- [ ] `develop` tiene todo lo que se quiere liberar y nada más; el árbol de trabajo está limpio.
- [ ] `npm ci` termina sin error con el lockfile actual.
- [ ] `npm run lint` y `npm run typecheck` sin errores.
- [ ] `npm test` en verde (incluye las pruebas de permisos contra la rama de pruebas de Neon).
- [ ] `npm run build` termina sin error.
- [ ] `CHANGELOG.md` describe lo que se libera, incluyendo migraciones.
- [ ] Los commits llevan la identidad de Fernando y ninguna línea de coautoría.

## 2. Base de datos
- [ ] Respaldo: rama de Neon creada desde producción (con fecha en el nombre).
- [ ] `npx prisma migrate status` contra producción: se revisó el **host** de la conexión y qué migraciones faltan.
- [ ] Las migraciones pendientes son aditivas o tienen reversa escrita en su archivo. Una migración destructiva requiere un sí aparte.
- [ ] `npx prisma migrate deploy` aplicado **antes** de desplegar código que dependa de ella.

## 3. Variables de entorno (Vercel, Production)
- [ ] `DATABASE_URL` de producción.
- [ ] `ANTHROPIC_API_KEY` y, si se usa, `ANTHROPIC_MODEL` y `AI_DAILY_LIMIT`.
- [ ] `GOOGLE_CLIENT_ID` y `GOOGLE_CLIENT_SECRET` del cliente de producción.
- [ ] `BETTER_AUTH_SECRET` propio de producción (no el local) y `BETTER_AUTH_URL` con la dirección de producción.
- [ ] **No** existen `ENABLE_TEST_LOGIN` ni `TEST_LOGIN_PASSWORD` (el código los ignora en producción, pero no deben estar).
- [ ] Ningún valor real está en el repositorio.

## 4. Acceso y seguridad
- [ ] Cliente de Google: origen y redirección (`/api/auth/callback/google`) de la dirección de producción.
- [ ] Pantalla de consentimiento: deja entrar a los dominios que se usan (`machineryhunters.com` y, si aplica, `yuriramirezu.com`).
- [ ] Límite mensual de gasto puesto en la consola de la IA (no existe aún un tope global dentro de la app).
- [ ] Cabeceras de seguridad presentes en producción. La política de contenido completa con nonce sigue pendiente.
- [ ] Usuarios dados de alta con el perfil y el nivel correctos; hay al menos un segundo usuario con perfil ADMIN.

## 5. Datos
- [ ] Datos de prueba retirados (no borrados) con motivo, o la reunión «prueba» con un nivel que las usuarias no ven.
- [ ] Alias de personas capturados en producción.

## 6. Después de desplegar
- [ ] La dirección de producción abre y el inicio de sesión con Google funciona.
- [ ] Prueba de humo con una cuenta de asistente: crear reunión, cargar texto, pedir propuesta, aprobar con fecha, ver la acción en la lista y filtrarla.
- [ ] Cuenta de directivo: ve en lectura lo que su nivel permite, y no puede crear ni editar.
- [ ] Revisar errores en los registros de Vercel durante los primeros minutos.

## 7. Reversa
- [ ] **Código:** en Vercel, volver a poner en producción el despliegue anterior.
- [ ] **Datos:** restaurar desde la rama de respaldo de Neon; las migraciones traen su reversa en el propio archivo.
- [ ] Quién autoriza la reversa: Fernando.
