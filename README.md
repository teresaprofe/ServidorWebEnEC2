# Práctica 4.1: Crear un servidor Web en una instancia EC2

**Entorno:** AWS Academy Learner Lab (región us-east-1)

---

## 1. Objetivo

Familiarizarte con el ciclo de vida de una instancia EC2 (crear, conectarse, parar, arrancar y terminar) y con los conceptos que necesitarás en la práctica de Moodle: tipos de instancia, Security Groups, pares de claves, IP pública frente a IP elástica y almacenamiento.

## 2. Escenario

Una pequeña empresa te pide un servidor web de pruebas en AWS. Antes de desplegar ningún servicio real, debes demostrar que sabes crear y gestionar la máquina, abrir únicamente los puertos necesarios y publicar una página web sencilla.

---

## 3. Tareas

### Tarea 1. Lanzar la instancia

1. Inicia el Learner Lab (**Start Lab**) y abre la consola de EC2 cuando el círculo junto a AWS esté en verde.
2. Lanza una instancia creando un **nuevo par de claves** con estas características:

| Parámetro | Valor |
| --- | --- |
| Nombre | `practica0-TUNOMBRE` |
| AMI | Ubuntu Server 24.04 LTS |
| Tipo | `t3.micro` |
| Par de claves | `practica0-key.pem` |
| Disco | 8 GiB gp3 |
| Security Group | nuevo, `sg-practica0`, con **SSH (22)** abierto únicamente a tu IP |

> 📸 **CAPTURA 1:** Resumen de la configuración de la instancia antes de lanzarla.

> 📸 **CAPTURA 2:** Instancia en estado *En ejecución* en la consola de EC2.

### Tarea 2. Conectarte y explorar el sistema

1. Conéctate por SSH con el usuario `ubuntu`:

```bash
icacls "practica0-key.pem" /inheritance:r
icacls "practica0-key.pem" /grant:r "$($env:USERNAME):(R)"
ssh -i practica0-key.pem ubuntu@IP_PUBLICA
```

> 📸 **CAPTURA 3:** Terminal conectada a la instancia mostrando el prompt `ubuntu@ip-...`.

2. Ejecuta y anota el resultado de:

```bash
hostnamectl
lscpu | head -n 15
free -h
df -h
ip a
```

> 📸 **CAPTURA 4:** Salida de los comandos de exploración (puede ser en varias capturas).

3. Consulta los metadatos de la instancia con IMDSv2:

```bash
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/instance-id
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/public-ipv4
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/local-ipv4
```

Anota los valores:

- Instance ID: `____________________`
- IP pública: `____________________`
- IP privada: `____________________`

> 📸 **CAPTURA 5:** Salida de las consultas de metadatos.

### Tarea 3. Publicar una web

1. Instala Apache:

```bash
sudo apt update && sudo apt install -y apache2
```

2. Intenta abrir `http://IP_PUBLICA` en el navegador. **No funcionará.** Explica por qué en la pregunta 2.

> 📸 **CAPTURA 6:** Navegador sin poder acceder a la web (antes de modificar el Security Group).

3. Modifica el Security Group `sg-practica0` para permitir **HTTP (80)** desde cualquier origen (0.0.0.0/0).

> 📸 **CAPTURA 7:** Reglas de entrada del Security Group tras el cambio.

4. Comprueba que ya se ve la página por defecto de Apache.

5. Sustituye el contenido de `/var/www/html/index.html` por la página que está en el repositorio **practica0-ec2.html**. Una vez cargada, modifica la página para que aparezca tu nombre, cambia los colores. Hazla tuya.

```bash
sudo nano /var/www/html/index.html
```

> 📸 **CAPTURA 8:** Página web personalizada en el navegador.

### Tarea 4. Ciclo de vida y direcciones IP

1. Anota la IP pública actual: `____________________`
2. **Para** la instancia (*Estado de la instancia → Detener*) y vuelve a **arrancarla**.
3. Comprueba cuál es ahora la IP pública y si tu web sigue accesible en la dirección anterior.

> 📸 **CAPTURA 9:** IP pública antes y después de parar y arrancar la instancia.

4. Asigna una **IP elástica** (EC2 → Direcciones IP elásticas → Asignar) y asóciala a la instancia.
5. Para y arranca de nuevo la instancia y verifica que la IP ya no cambia.

> 📸 **CAPTURA 10:** IP elástica asociada a la instancia.


### Tarea 5. Limpieza

1. Libera la IP elástica.
2. **Termina** la instancia y elimina los volúmenes y snapshots sobrantes.
3. Comprueba en la consola que no queda ningún recurso activo.


---

## 4. Preguntas

**1. ¿Qué diferencia hay entre parar y terminar una instancia? ¿Qué ocurre con los datos del disco en cada caso?**

---

**2. ¿Por qué la web no se veía antes de modificar el Security Group? ¿El firewall de Ubuntu tenía algo que ver?**

---

**3. ¿Qué diferencia hay entre la IP pública, la IP privada y la IP elástica?**

---

**4. ¿Qué significa el nombre `t3.micro`? Indica qué representan la letra, el número y el tamaño.**

---

**5. ¿Por qué es mala práctica abrir el puerto 22 a `0.0.0.0/0`?**

---


## 5. Lista de comprobación

- [ ] La instancia se creó con la configuración indicada.
- [ ] SSH solo estaba permitido desde mi IP.
- [ ] He explorado el sistema y consultado los metadatos.
- [ ] La web personalizada se ve desde el navegador.
- [ ] He comprobado el cambio de IP al parar y arrancar.
- [ ] La IP elástica quedó asociada.
- [ ] He liberado todos los recursos al terminar.


## 6. Entrega

Entrega un documento con:

1. Portada con tu nombre, título de la práctica, imagen, curso.
2. Objetivo de la práctica.
3. Las **10 capturas** numeradas y rotuladas.
4. Las respuestas a las 5 preguntas.
5. Una breve reflexión (3-5 líneas): ¿qué es lo que más te ha costado?



