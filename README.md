# Parcial2
# Parcial 2 - Automatización con Ansible y Docker

## Objetivo de la práctica

El objetivo de esta práctica es aplicar los conocimientos de automatización utilizando Ansible sobre servidores ejecutados en contenedores Docker. Mediante un playbook se realizan tareas administrativas como mostrar información del sistema, crear directorios y archivos, utilizar ciclos (loops) y ejecutar tareas condicionales, permitiendo administrar varios servidores de manera automática y eficiente.

---

## Archivos del proyecto

- `docker-compose.yml`: Define los contenedores Docker que serán administrados.
- `inventory.ini`: Contiene el inventario de servidores utilizados por Ansible.
- `playbook.yaml`: Playbook encargado de ejecutar las tareas solicitadas.
- `README.md`: Documentación del proyecto.

---

## Comandos para iniciar los contenedores

Levantar los contenedores:

```bash
docker compose up -d
```

Verificar que estén en ejecución:

```bash
docker ps
```

---

## Comando para ejecutar el playbook

```bash
ansible-playbook -i inventory.ini playbook.yaml
```

---

## Funcionalidades implementadas

El playbook realiza las siguientes tareas:

- Muestra el nombre del host.
- Muestra el sistema operativo.
- Crea el directorio `/tmp/ansible-demo`.
- Crea el archivo `info.txt`.
- Escribe en el archivo el nombre del servidor y el sistema operativo.
- Crea mediante un loop los directorios:
  - `logs`
  - `backup`
  - `config`
- Muestra un mensaje únicamente cuando el sistema operativo es Ubuntu.

---

## Evidencia de ejecución

A continuación se muestra la ejecución exitosa del playbook.

![Ejecución exitosa del playbook](Captura_exitosa_Playbook.png)