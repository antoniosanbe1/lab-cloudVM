# lab-cloudVM

Repositorio del **Laboratorio 8: Cloud. Una introducción a GCP VMs** (laboratorio VM de GCP) de la asignatura *Cloud, HPC & Bio* (Máster en Bioinformática, Universidad de Murcia, curso 2026-27). Usuario del clúster GACOP: `alumno20`.

Todo se realizó en una sesión del laboratorio de Google Cloud Skills Boost **GSP001 Creating a Virtual Machine** (proyecto temporal, región `us-west1`, zona `us-west1-c`, VMs `e2-medium` con Debian 12 *bookworm*).

## Contenido

| Apartado | Captura | Qué muestra |
|---|---|---|
| 3.1 | `lab-cloud-activities1-alumno20.png` | Laboratorio GSP001 completado (100/100) |
| 3.1 | `lab-cloud-activities2-alumno20.png` | VM `web-startup` creada con script de inicio (`install-web.sh`, Apache) sirviendo la página por HTTP |
| 3.1 | `lab-cloud-error-firewall-alumno20.png` | Error de permisos al crear la regla de firewall `allow-http` (observación 2) |
| 3.2 | `lab-cloud-activities3-alumno20.png` | Servidor FastAPI (`main.py` + Uvicorn) en la VM `fastapi-vm`, puerto 80 |
| 3.2 | `lab-cloud-activities4-alumno20.png` | Detalles de la VM `fastapi-vm` en la consola de GCP |
| 3.3 | `lab-cloud-extra1-alumno20.png` | Saludo de la app modificado |
| 3.3 | `lab-cloud-extra2-alumno20.png` | Documentación automática de la app (`/docs`, Swagger UI) |
| 3.3 | `lab-cloud-extra3-alumno20.png` | App en el puerto 8080 accesible mediante un túnel SSH y la *Web Preview* de Cloud Shell |

## Comandos principales (Cloud Shell)

```bash
# 3.1: VM con script de inicio y etiqueta http-server
gcloud compute instances create web-startup --zone=us-west1-c --machine-type=e2-medium \
    --tags=http-server --metadata-from-file=startup-script=install-web.sh

# 3.2: VM para FastAPI; dentro de ella (gcloud compute ssh fastapi-vm --zone=us-west1-c):
gcloud compute instances create fastapi-vm --zone=us-west1-c --machine-type=e2-medium --tags=http-server
python3 -m venv ~/venv-fastapi
~/venv-fastapi/bin/pip install fastapi "uvicorn[standard]"
sudo ~/venv-fastapi/bin/uvicorn main:app --reload --host=0.0.0.0 --port 80

# 3.3: saludo, puerto 8080 y túnel SSH
sed -i 's/Hello World/Hola desde la VM de Antonio (alumno20) en Google Cloud/' main.py
~/venv-fastapi/bin/uvicorn main:app --host=0.0.0.0 --port 8080          # en la VM
gcloud compute ssh fastapi-vm --zone=us-west1-c -- -N -L 8080:localhost:8080   # en Cloud Shell
```

Los scripts se crearon directamente en Cloud Shell y en la VM (heredoc) en lugar de subir los ficheros del zip, para evitar problemas con los saltos de línea de Windows (CRLF).

## Observaciones

**1. Script de inicio.** La VM `web-startup` instala Apache y crea su página sin que nadie entre en ella: el script se pasa como metadato (`--metadata-from-file=startup-script=...`) y Compute Engine lo ejecuta como root en el arranque (por eso no lleva `sudo`, pero sí `apt -y`, ya que no hay nadie para confirmar).

**2. Permisos IAM: no se pudo crear la regla `allow-http`.** El comando del enunciado `gcloud compute firewall-rules create allow-http ...` falló con `Required 'compute.firewalls.create' permission`: la cuenta temporal del laboratorio no tiene permiso para crear reglas de firewall. Es el principio de mínimo privilegio de IAM: el laboratorio solo concede los permisos necesarios para el GSP001. Aun así, la web funcionó porque ya existía la regla `default-allow-http` (INGRESS, `tcp:80`, para las VMs con la etiqueta `http-server`), la misma que activa la casilla *Allow HTTP traffic* de la consola; bastó con crear la VM con `--tags=http-server`.

**3. Reglas de firewall y prioridades.** `gcloud compute firewall-rules list` muestra que, desde Internet, solo están abiertos los puertos 22 (SSH) y 80 (HTTP). En GCP la regla con número de prioridad más bajo gana: `deny-rdp-ingress` (prioridad 100) bloquea el puerto 3389 aunque exista `default-allow-rdp` (65534), y para el tráfico saliente `deny-all-egress` (1000) lo bloquea todo salvo lo que permite `allow-http-https-dns-egress` (900: puertos 80, 443 y DNS), suficiente para que `apt` y `pip` descarguen paquetes.

**4. El script `install-python-web.sh` del zip no funciona en Debian 12.** Instala paquetes con `sudo pip` en el Python del sistema, y Debian 12 lo impide (error `externally-managed-environment`, PEP 668), como avisa la nota 3 del enunciado; además, su `apt-get install` no lleva `-y`. Se usó una versión corregida con un **entorno virtual** (`python3 -m venv ~/venv-fastapi`) en el que se instalaron FastAPI y Uvicorn. Como el puerto 80 exige ser root, Uvicorn se lanzó con `sudo` y la ruta completa del entorno virtual (`sudo ~/venv-fastapi/bin/uvicorn ...`), ya que `sudo uvicorn` no encontraría el del entorno.

**5. Extra: cambiar el puerto sin poder abrir el firewall.** Con la app escuchando en el puerto 8080, `http://IP_EXTERNA:8080` no responde (se comprobó en el navegador, aunque no se guardó captura de ese intento): no hay regla que permita la entrada por ese puerto, y la cuenta del laboratorio no puede crearla (observación 2). Como alternativa se abrió un **túnel SSH** desde Cloud Shell (`gcloud compute ssh fastapi-vm -- -N -L 8080:localhost:8080`): el tráfico viaja cifrado dentro de SSH (puerto 22, permitido) y sale en el puerto 8080 de la propia VM; la *Web Preview* de Cloud Shell en el puerto 8080 muestra la app. Es la misma técnica que la usada para acceder al JupyterHub de bohr desde casa (`ssh -L 8888:...`). El cambio de saludo se aplicó sin reiniciar el servidor gracias a la opción `--reload` de Uvicorn, y la página `/docs` la genera FastAPI automáticamente a partir del código.
