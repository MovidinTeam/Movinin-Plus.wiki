\# Guía rápida para correr Movin’ In en Windows 11



Esta guía sirve para levantar el proyecto \*\*Movin’ In\*\* usando Docker en Windows 11.



\## 1. Instalar Docker Desktop



Descarga e instala Docker Desktop para Windows:



\- Docker Desktop para Windows



Durante la instalación, asegúrate de habilitar \*\*WSL 2\*\* si el instalador lo solicita.



1\. Reinicia la computadora cuando termine.

2\. Abre PowerShell o Windows Terminal y verifica la instalación:



```bash

docker --version

docker compose version

```



Deberías ver las versiones instaladas de Docker y Docker Compose.



\---



\## 2. Entrar a la carpeta del proyecto



Si el proyecto está en Descargas:



```powershell

cd "$HOME\\Downloads\\movinin-main"

```



Si está en Escritorio:



```powershell

cd "$HOME\\Desktop\\movinin-main"

```



Verifica que exista el archivo:



```powershell

dir docker-compose.dev.yml

```



\---



\## 3. Crear los archivos de configuración



El proyecto trae archivos de ejemplo, pero Docker necesita los archivos reales `.env.docker`.



\### Opción A (PowerShell)



```powershell

Copy-Item backend\\.env.docker.example backend\\.env.docker

Copy-Item admin\\.env.docker.example admin\\.env.docker

Copy-Item frontend\\.env.docker.example frontend\\.env.docker

```



\### Opción B (CMD)



```cmd

copy backend\\.env.docker.example backend\\.env.docker

copy admin\\.env.docker.example admin\\.env.docker

copy frontend\\.env.docker.example frontend\\.env.docker

```



Verifica que se hayan creado:



```powershell

dir backend\\.env.docker

dir admin\\.env.docker

dir frontend\\.env.docker

```



\---



\## 4. Levantar la aplicación



Desde la carpeta raíz del proyecto:



```bash

docker compose -f docker-compose.dev.yml up --build

```



La primera ejecución puede tardar varios minutos porque Docker descargará imágenes y construirá los contenedores.



\---



\## 5. Abrir la aplicación en el navegador



\### Página principal



```text

http://localhost:8081

```



\### Panel de administración



```text

http://localhost:3003

```



\### API / Backend



```text

http://localhost:4004

```



\### Mongo Express (si está habilitado)



```text

http://localhost:8084

```



\---



\## 6. Usuario administrador



\*\*Email:\*\* `admin@movinin.io`



\*\*Password:\*\* `M00vinin`



\---



\## 7. Apagar el proyecto



En la terminal donde Docker está ejecutándose:



```text

Ctrl + C

```



O desde otra terminal:



```bash

docker compose -f docker-compose.dev.yml down

```



\---



\## 8. Levantarlo en segundo plano



Para dejar los contenedores ejecutándose sin ocupar la terminal:



```bash

docker compose -f docker-compose.dev.yml up -d

```



Verificar contenedores activos:



```bash

docker ps

```



Ver logs:



```bash

docker compose -f docker-compose.dev.yml logs -f

```



\---



\## Resumen



1\. Instalar Docker Desktop.

2\. Abrir PowerShell o Windows Terminal.

3\. Crear los archivos `.env.docker` a partir de los `.example`.

4\. Ejecutar:



```bash

docker compose -f docker-compose.dev.yml up --build

```



5\. Acceder a:



\- \*\*Frontend:\*\* `http://localhost:8081`

\- \*\*Admin:\*\* `http://localhost:3003`

\- \*\*Backend:\*\* `http://localhost:4004`



> No es necesario modificar el código fuente de la aplicación.

