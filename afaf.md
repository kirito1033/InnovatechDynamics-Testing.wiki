Guía Paso a Paso: Instalar Docker en Debian
Paso 1: Actualizar el sistema
Abre la terminal y ejecuta:

bash
sudo apt update
sudo apt upgrade -y
Paso 2: Instalar dependencias necesarias
bash
sudo apt install apt-transport-https ca-certificates curl software-properties-common gnupg lsb-release -y
Paso 3: Añadir la clave GPG de Docker
bash
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
Paso 4: Añadir el repositorio oficial de Docker
bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
Paso 5: Actualizar la lista de paquetes
bash
sudo apt update
Paso 6: Instalar Docker Engine
bash
sudo apt install docker-ce docker-ce-cli containerd.io -y
Paso 7: Verificar la instalación
bash
docker --version
Salida esperada:

text
Docker version 24.x.x, build xxxxxxx
Paso 8: Habilitar Docker para que inicie automáticamente
bash
sudo systemctl enable docker
sudo systemctl start docker
Paso 9: Verificar que Docker está corriendo
bash
sudo systemctl status docker
Deberías ver algo como:

text
● docker.service - Docker Application Container Engine
   Active: active (running)
Paso 10: Permitir usar Docker sin sudo (IMPORTANTE)
Por defecto, solo root puede ejecutar Docker. Para usarlo sin sudo:

bash
sudo usermod -aG docker $USER
Importante: Cierra sesión e inicia de nuevo para aplicar el cambio.

Paso 11: Probar que Docker funciona
bash
docker run hello-world
Salida esperada:

text
Hello from Docker!
This message shows that your installation appears to be working correctly.
¡Listo! Docker está instalado
Ahora puedes ejecutar comandos como:

bash
# Ver contenedores activos
docker ps

# Descargar una imagen
docker pull nginx

# Ejecutar un contenedor
docker run -d -p 8080:80 nginx

# Acceder en navegador
http://localhost:8080
Resumen (todos los comandos juntos):
bash
# 1. Actualizar sistema
sudo apt update && sudo apt upgrade -y

# 2. Instalar dependencias
sudo apt install apt-transport-https ca-certificates curl software-properties-common gnupg lsb-release -y

# 3. Añadir clave GPG
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# 4. Añadir repositorio
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 5. Actualizar lista de paquetes
sudo apt update

# 6. Instalar Docker
sudo apt install docker-ce docker-ce-cli containerd.io -y

# 7. Habilitar Docker
sudo systemctl enable docker
sudo systemctl start docker

# 8. Permitir usar sin sudo
sudo usermod -aG docker $USER

# 9. Cerrar sesión y reiniciar

# 10. Probar
docker run hello-world