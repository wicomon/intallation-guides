# 0. Asegúrate de tener instalado UFW
sudo apt update && sudo apt install ufw -y

# 1. Abre el SSH PRIMERO que cualquier otra cosa
sudo ufw allow 22/tcp

# 2. Establece las reglas por defecto
sudo ufw default deny incoming
sudo ufw default allow outgoing

# 3. Abre los demás puertos (Web y tu IP para Mongo)
sudo ufw allow http
sudo ufw allow https
sudo ufw allow from <IP_NUMBER> to any port 27017 proto tcp

# 4. Enciende el firewall
sudo ufw enable


# 5. Verifica el estado del firewall
sudo ufw status verbose
sudo ufw show added