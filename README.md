# Laboratorio 2: WordPress con balanceo de carga, Redis y tolerancia a fallos

**Curso:** Sistemas Operativos Avanzado  
**Plataforma:** Ubuntu 24.04 en WSL, Docker Engine y Docker Compose  
**Estudiante:** Jeffrey Valerio  

---

## Evidencias

### Evidencia 1 — Estado de los servicios (`docker compose ps`)

``` bash
jeffreyvalerio@fedora:~/Documents/projects/wordpress-ha-lab$ ! docker compose ps
NAME                         IMAGE                  COMMAND                  SERVICE   CREATED          STATUS                    PORTS
wordpress-ha-lab-haproxy-1   haproxy:3.2-alpine     "docker-entrypoint.s…"   haproxy   26 seconds ago   Up 15 seconds             0.0.0.0:8404->8404/tcp, [::]:8404->8404/tcp, 0.0.0.0:803->80/tcp, [::]:803->80/tcp
wordpress-ha-lab-mariadb-1   mariadb:11.4           "docker-entrypoint.s…"   mariadb   27 seconds ago   Up 26 seconds (healthy)   3306/tcp
wordpress-ha-lab-redis-1     redis:7.4-alpine       "docker-entrypoint.s…"   redis     27 seconds ago   Up 26 seconds (healthy)   6379/tcp
wordpress-ha-lab-web1-1      wordpress-ha-php:8.3   "wordpress-entrypoin…"   web1      26 seconds ago   Up 15 seconds (healthy)   80/tcp
wordpress-ha-lab-web2-1      wordpress-ha-php:8.3   "wordpress-entrypoin…"   web2      26 seconds ago   Up 15 seconds (healthy)   80/tcp
```

---

### Evidencia 2 — Identidad de `www-data` en `web1` y `web2`

```bash
docker compose exec web1 id www-data
docker compose exec web2 id www-data
```

```bash
jeffreyvalerio@fedora:~/Documents/projects/wordpress-ha-lab$ ! docker compose exec web1 id www-data && docker compose exec web2 id www-data
uid=1003(www-data) gid=1003(www-data) groups=1003(www-data)
```

---

### Evidencia 3 — Propiedad de archivos en `/home/orh`

```bash
sudo stat -c '%U:%G %u:%g %a %n' /home/orh
sudo stat -c '%U:%G %u:%g %a %n' /home/orh/wp-login.php
```

```bash
orh:orh 1003:1003 750 /home/orh
orh:orh 1003:1003 640 /home/orh/wp-login.php
```

---

### Evidencia 4 — Diez solicitudes alternadas entre `web1` y `web2`

```bash
for i in $(seq 1 10); do
    printf "Solicitud %02d: " "$i"
    curl -sI \
      -H 'Connection: close' \
      "http://localhost:803/?probe=$i" \
    | awk -F': ' '
        tolower($1) == "x-backend" {
            gsub("\r", "", $2);
            print $2
        }
      '
done
```

```bash
Solicitud 01: web1
Solicitud 02: web2
Solicitud 03: web1
Solicitud 04: web2
Solicitud 05: web1
Solicitud 06: web2
Solicitud 07: web1
Solicitud 08: web2
Solicitud 09: web1
Solicitud 10: web2
```

---

### Evidencia 5 — HAProxy con ambos backends `UP`

> Captura de `http://localhost:8404/stats`

![HAProxy Stats](evidencias/haproxy-stats.png)

---

### Evidencia 6 — Redis Object Cache conectado

> Captura de wp-admin → Ajustes → Redis

![Redis Connected](evidencias/redis-connected.png)

---

### Evidencia 7 — `web1` detenido, `web2` atendiendo

```bash
docker compose stop web1
curl -sI http://localhost:803/ | grep -i x-backend
```

```
x-backend: web2
```

> Captura de HAProxy stats mostrando `web1: DOWN`

![web1 Down](evidencias/web1-down.png)

---

### Evidencia 8 — Usuario continúa autenticado tras el fallo

> Captura del navegador mostrando sesión activa mientras `web1` está detenido

![Sesión activa](evidencias/sesion-activa.png)

---

### Evidencia 9 — `web2` detenido, `web1` atendiendo

```bash
docker compose start web1
docker compose stop web2
curl -sI http://localhost:803/ | grep -i x-backend
```

```
x-backend: web1
```

---

### Evidencia 10 — Preguntas de análisis

**1. ¿Por qué es relevante que `www-data` tenga UID 1003 dentro de ambos contenedores?**

> Porque Linux controla los permisos usando números, no nombres. Si `www-data` tuviera un UID diferente al del propietario de los archivos en `/home/orh` (que es `1003`), Apache no podría leer ni escribir esos archivos. Al forzar que `www-data` tenga UID `1003` en ambos contenedores, los dos backends pueden acceder al mismo contenido sin errores de permisos.

**2. ¿Qué ventaja ofrece ajustar el UID/GID en el `entrypoint` en lugar de incorporarlo como `ARG` de construcción?**

> Si el UID estuviera en el `Dockerfile` como `ARG`, tendría que reconstruir la imagen cada vez que cambie el propietario del sitio. Con el `entrypoint`, la imagen es genérica y el UID/GID se inyecta en tiempo de ejecución a través de variables de entorno. Así puedo usar la misma imagen para múltiples sitios con diferentes propietarios, solo cambiando el `.env`.

**3. ¿Qué ocurriría si `web1` utilizara UID 33 y `web2` UID 1003?**

> Habría inconsistencia en los permisos. `web1` con UID `33` no podría escribir archivos en `/home/orh` porque el directorio pertenece a UID `1003`. Además, si `web1` lograra crear algún archivo, aparecería como propietario `33` en el host y `web2` podría tener problemas para leerlo. El comportamiento del sitio sería impredecible dependiendo de qué backend atienda cada solicitud.

**4. ¿Por qué Redis Object Cache no es, por sí solo, el responsable de mantener el inicio de sesión nativo de WordPress?**

> WordPress no usa `$_SESSION` de PHP para autenticar usuarios. En cambio, usa una cookie que contiene un token cifrado que se valida contra la base de datos. Redis acelera el acceso a objetos cacheados, pero la autenticación funciona porque ambas réplicas comparten la misma base de datos, el mismo `wp-config.php` y los mismos salts criptográficos. Sin Redis, la sesión seguiría funcionando, aunque más lento.

**5. ¿Qué datos deben ser idénticos o compartidos para que cualquier réplica valide la cookie de autenticación?**

> - La misma base de datos MariaDB con los tokens de sesión.
> - El mismo `wp-config.php` con las claves `AUTH_KEY`, `LOGGED_IN_KEY` y los demás salts.
> - La misma URL pública (`WP_HOME` y `WP_SITEURL`).
> - Los mismos archivos de WordPress en `/home/orh`.
>
> Si cualquiera de estos difiere entre réplicas, la cookie no se puede validar correctamente.

**6. ¿Qué diferencia existe entre balanceo de carga y alta disponibilidad?**

> El balanceo de carga distribuye el tráfico entre varios servidores para optimizar el rendimiento. La alta disponibilidad garantiza que el servicio siga funcionando aunque fallen componentes. En este laboratorio tenemos balanceo de carga con cierta tolerancia a fallos en la capa web, pero no alta disponibilidad real porque MariaDB, Redis y HAProxy siguen siendo puntos únicos de fallo.

**7. ¿Por qué esta solución no es completamente tolerante a fallos?**

> Porque solo se duplicó la capa web (`web1` y `web2`). Si falla el host, Docker Engine, HAProxy, MariaDB, Redis o el sistema de archivos que contiene `/home/orh`, el servicio cae completamente. La tolerancia a fallos real requeriría redundancia en todos esos componentes, no solo en los servidores web.

**8. ¿Qué ocurre si falla MariaDB?**

> Todo el sitio deja de funcionar. WordPress no puede cargar páginas porque necesita consultar la base de datos para casi todo: publicaciones, usuarios, opciones, tokens de sesión. Los usuarios pierden la autenticación y ninguna réplica web puede servir contenido dinámico aunque ambas estén activas.

**9. ¿Qué ocurre si falla Redis? Distinga entre caché de objetos y sesiones PHP de plugins.**

> Si falla Redis, el plugin Redis Object Cache pierde la conexión y WordPress empieza a consultar MariaDB directamente para cada objeto, lo que aumenta la carga en la base de datos y ralentiza el sitio, pero este sigue funcionando. En cuanto a las sesiones PHP de plugins que usan `session_start()`, se perderían las sesiones activas de esos plugins específicos, aunque la autenticación nativa de WordPress no se vería afectada porque no depende de Redis.

**10. ¿Qué limitación presenta `/home/orh` si las réplicas se trasladan a hosts distintos?**

> Un bind mount local como `/home/orh` solo existe en el host donde corre el contenedor. Si `web1` y `web2` estuvieran en máquinas diferentes, cada uno montaría su propio directorio local y los archivos no estarían sincronizados. Una actualización de plugin hecha desde `web1` no aparecería en `web2`. Se necesitaría almacenamiento compartido como NFS, GlusterFS o un volumen distribuido.

**11. ¿Qué función cumplen `fall 1` y `rise 2` en HAProxy?**

> `fall 1` significa que HAProxy marca un backend como `DOWN` después de 1 comprobación de salud fallida, retirándolo rápidamente de la rotación. `rise 2` significa que necesita 2 comprobaciones exitosas consecutivas para volver a marcarlo como `UP` y reincorporarlo. Esto evita que un backend inestable entre y salga del pool constantemente.

**12. ¿Por qué no se expone MariaDB ni Redis mediante `ports`?**

> Porque son servicios internos que solo necesitan comunicarse con los contenedores web dentro de la red Docker `webnet`. Exponerlos al host crearía una superficie de ataque innecesaria: cualquier proceso del host o de la red local podría intentar conectarse directamente a la base de datos o al servidor de caché sin pasar por la aplicación.

**13. ¿Qué riesgo representa que un usuario pertenezca al grupo `docker`?**

> El socket de Docker (`/var/run/docker.sock`) da acceso completo al daemon. Un usuario en el grupo `docker` puede lanzar contenedores con privilegios de `root`, montar el sistema de archivos del host, leer archivos sensibles como `/etc/shadow` o `wp-config.php`, y escalar privilegios fácilmente. En la práctica, pertenecer al grupo `docker` equivale a tener acceso `root` al host.

**14. ¿Por qué una solicitud que estaba en ejecución podría fallar aunque exista otra réplica?**

> Porque HAProxy ya había enrutado esa solicitud a un backend específico. Si ese backend cae mientras la solicitud está en curso, la conexión TCP se rompe. HAProxy solo puede redirigir nuevas solicitudes al backend sano; no puede migrar una solicitud que ya está en vuelo. La opción `redispatch` intenta reenviar solicitudes no iniciadas, pero las ya en proceso se pierden.

**15. ¿Qué componentes deberían duplicarse para eliminar los puntos únicos de fallo?**

> - **HAProxy**: agregar un segundo balanceador con IP virtual (keepalived/VRRP).
> - **MariaDB**: usar Galera Cluster o replicación con failover automático.
> - **Redis**: implementar Redis Sentinel o Redis Cluster.
> - **Almacenamiento**: reemplazar el bind mount por almacenamiento distribuido o replicado.
> - **Host**: distribuir los contenedores en múltiples nodos físicos.
> - **Red**: redundancia de interfaces y switches.

**16. ¿Cómo cambiaría este laboratorio al implementarlo en Docker Swarm o Kubernetes?**

> Con **Docker Swarm**, los servicios `web1` y `web2` se definirían como un único servicio con `replicas: 2` y Swarm manejaría automáticamente la distribución entre nodos, el balanceo interno y el reinicio ante fallos. Con **Kubernetes**, se usaría un `Deployment` con 2 réplicas, un `Service` para el balanceo y un `PersistentVolumeClaim` para el almacenamiento compartido. En ambos casos desaparece la necesidad de configurar HAProxy manualmente, se gana reprogramación automática de pods/contenedores caídos y se puede escalar horizontalmente con un solo comando.
# LAB1-Sistemas-Operativos
