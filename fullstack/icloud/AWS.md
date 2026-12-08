Ran extract executed commands from transcript · Exited with code 1
Created extract_commands.py
Ran run extract_commands.py
Ran filter commands from step 1530 onwards
Ran print exact provisioning commands

Aquí tienes la **Hoja de Referencia Rápida (Cheat Sheet)** y el **Historial Cronológico Completo** de todos los comandos ejecutados para aprovisionar la infraestructura en AWS EC2, configurar la Elastic IP estática, preparar la llave SSH y levantar Dokploy.

---

# Parte 1: Cheat Sheet de Referencia Rápida (Por Categoría)

### 1. Variables Globales de Entorno (PowerShell)
```powershell
# Ruta del ejecutable de AWS CLI v2 en Windows
$aws = "$env:LOCALAPPDATA\Programs\Amazon\AWSCLIV2\aws.exe"

# Parámetros de Infraestructura
$vpcId      = "vpc-00c9a1986296d21b4"
$sgId       = "sg-0ba9ad08434d2477e"
$amiId      = "ami-09cdee81def788c75"       # Ubuntu 24.04 LTS (Noble) en us-east-2
$keyName    = "lilith-key"
$instanceId = "i-0be6f9286c178719d"
$elasticIp  = "3.141.248.125"
$sshKey     = "C:\Users\krodr\.ssh\lilith-key.pem"
```

---

### 2. AWS Security Group (`chronos-dss-sg`)
```powershell
# Crear el grupo de seguridad
& $aws ec2 create-security-group `
    --group-name "chronos-dss-sg" `
    --description "Security Group for CHRONOS DSS (UATF) on EC2" `
    --vpc-id $vpcId `
    --output text

# Abrir puertos de acceso público
& $aws ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 22 --cidr 0.0.0.0/0          # SSH
& $aws ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 80 --cidr 0.0.0.0/0          # HTTP Traefik
& $aws ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 443 --cidr 0.0.0.0/0         # HTTPS Traefik
& $aws ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 3000-3010 --cidr 0.0.0.0/0   # Dokploy & Frontends
& $aws ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 8000 --cidr 0.0.0.0/0        # Auth Service
& $aws ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 8080-8090 --cidr 0.0.0.0/0   # Keycloak, Hop, OLAP, DW
& $aws ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 15672 --cidr 0.0.0.0/0       # RabbitMQ Management
& $aws ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 5435 --cidr 0.0.0.0/0        # PostgreSQL OLTP
& $aws ec2 authorize-security-group-ingress --group-id $sgId --protocol -1 --source-group $sgId                  # Tráfico interno
```

---

### 3. Lanzamiento de la Instancia EC2 (`m7i-flex.large`, 60 GB gp3)
```powershell
# 1. Definir Mapeo de Disco EBS (60 GB gp3 en archivo JSON temporal)
$mapping = '[{"DeviceName":"/dev/sda1","Ebs":{"VolumeSize":60,"VolumeType":"gp3","DeleteOnTermination":true}}]'
Set-Content -Path "$env:TEMP\mapping.json" -Value $mapping -Encoding Ascii

# 2. Lanzar la Instancia con Tags y User-Data
& $aws ec2 run-instances `
    --image-id $amiId `
    --instance-type m7i-flex.large `
    --key-name $keyName `
    --security-group-ids $sgId `
    --block-device-mappings "file://$env:TEMP\mapping.json" `
    --user-data "file://$env:TEMP\ec2-dokploy-userdata.sh" `
    --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=chronos-dss-aws},{Key=Project,Value=CHRONOS-DSS-UATF}]" `
    --output json

# 3. Esperar a que pase a estado Running
& $aws ec2 wait instance-running --instance-ids $instanceId
```

---

### 4. Asignación de IP Estática (Elastic IP)
```powershell
# 1. Solicitar la Elastic IP a AWS
$allocJson = & $aws ec2 allocate-address `
    --domain vpc `
    --tag-specifications "ResourceType=elastic-ip,Tags=[{Key=Name,Value=chronos-dss-eip},{Key=Project,Value=CHRONOS-DSS-UATF}]" `
    --output json

# 2. Asociar la IP a la Instancia
& $aws ec2 associate-address `
    --instance-id $instanceId `
    --allocation-id "eipalloc-077c651deeaf673c2" `
    --output json
```

---

### 5. Configuración de Permisos de Llave SSH en Windows (OpenSSH)
> [!IMPORTANT]
> Windows hereda permisos de grupo que OpenSSH rechaza con el error `UNPROTECTED PRIVATE KEY FILE`. Se corrige así:
```powershell
$key = "C:\Users\krodr\.ssh\lilith-key.pem"
icacls.exe $key /reset
icacls.exe $key /inheritance:r
icacls.exe $key /grant:r "$($env:USERNAME):(R)"
```

---

### 6. Operaciones Remotas vía SSH & Diagnóstico
```powershell
# Conectar por SSH
ssh -i "C:\Users\krodr\.ssh\lilith-key.pem" ubuntu@3.141.248.125

# Ver memoria física y Swap
ssh -i "C:\Users\krodr\.ssh\lilith-key.pem" ubuntu@3.141.248.125 "free -h && uptime"

# Ver contenedores activos de Dokploy
ssh -i "C:\Users\krodr\.ssh\lilith-key.pem" ubuntu@3.141.248.125 "docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'"

# Ver logs de inicialización del sistema (User-Data)
ssh -i "C:\Users\krodr\.ssh\lilith-key.pem" ubuntu@3.141.248.125 "tail -n 40 /var/log/user-data.log"

# Probar respuesta HTTP desde la máquina cliente
python -c "import urllib.request; res = urllib.request.urlopen('http://3.141.248.125:3000', timeout=5); print('Dokploy Status:', res.getcode())"
```

---

# Parte 2: Historial Cronológico de Comandos Ejecutados (Paso a Paso)

A continuación se detalla cada comando en el orden exacto en el que fue ejecutado:

### Paso 1: Auditoría de la Cuenta AWS y Cuotas de Cómputo
* **Objetivo:** Verificar identidad IAM, VPC por defecto, subredes, Key Pairs existentes y cuota de vCPUs en `us-east-2`.
```powershell
$aws = "$env:LOCALAPPDATA\Programs\Amazon\AWSCLIV2\aws.exe"

# Ver instancias activas
& $aws ec2 describe-instances --query "Reservations[*].Instances[*].[InstanceId,InstanceType,State.Name,PublicIpAddress]" --output table

# Ver VPC por defecto
& $aws ec2 describe-vpcs --filters "Name=isDefault,Values=true" --query "Vpcs[*].[VpcId,CidrBlock,IsDefault]" --output table

# Ver Key Pairs registrados
& $aws ec2 describe-key-pairs --query "KeyPairs[*].[KeyName,KeyPairId]" --output table

# Consultar cuota de vCPUs estándar
& $aws service-quotas get-service-quota --service-code ec2 --quota-code L-1216C47A --query "Quota.[QuotaName,Value]" --output table

# Buscar la AMI más reciente de Ubuntu 24.04 LTS (Noble)
& $aws ec2 describe-images --owners 099720109477 --filters "Name=name,Values=ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*" --query "reverse(sort_by(Images, &CreationDate))[0].[ImageId,Name]" --output table
```
* **Resultado:** VPC `vpc-00c9a1986296d21b4`, KeyPair `lilith-key`, cuota de 8.0 vCPUs, AMI `ami-09cdee81def788c75`.

---

### Paso 2: Creación del Security Group `chronos-dss-sg`
* **Objetivo:** Crear el firewall virtual y abrir los puertos requeridos para todos los servicios del proyecto.
```powershell
# Crear grupo
$sgId = & $aws ec2 create-security-group `
    --group-name "chronos-dss-sg" `
    --description "Security Group for CHRONOS DSS (UATF) on EC2" `
    --vpc-id "vpc-00c9a1986296d21b4" `
    --query "GroupId" --output text

# Configurar reglas de entrada
& $aws ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 22 --cidr 0.0.0.0/0
& $aws ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 80 --cidr 0.0.0.0/0
& $aws ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 443 --cidr 0.0.0.0/0
& $aws ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 3000-3010 --cidr 0.0.0.0/0
& $aws ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 8000 --cidr 0.0.0.0/0
& $aws ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 8080-8090 --cidr 0.0.0.0/0
& $aws ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 15672 --cidr 0.0.0.0/0
& $aws ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 5435 --cidr 0.0.0.0/0
& $aws ec2 authorize-security-group-ingress --group-id $sgId --protocol -1 --source-group $sgId
```
* **Resultado:** Creado con ID `sg-0ba9ad08434d2477e`.

```
aws ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 18443 --cidr 0.0.0.0/0
```

---

### Paso 3: Generación del Script de Inicialización (`user-data.sh`)
* **Objetivo:** Automatizar la creación de 8 GB de memoria Swap en SSD, instalar dependencias esenciales y Docker Engine al bootear la VM.
```powershell
$userData = @"
#!/bin/bash
set -e
exec > >(tee /var/log/user-data.log|logger -t user-data -s 2>/dev/console) 2>&1

echo "=== [1/3] Configuring 8GB Swapfile ==="
if [ ! -f /swapfile ]; then
    fallocate -l 8G /swapfile || dd if=/dev/zero of=/swapfile bs=1M count=8192
    chmod 600 /swapfile
    mkswap /swapfile
    swapon /swapfile
    echo '/swapfile none swap sw 0 0' >> /etc/fstab
    sysctl vm.swappiness=20
    echo 'vm.swappiness=20' >> /etc/sysctl.conf
fi

echo "=== [2/3] Installing dependencies ==="
export DEBIAN_FRONTEND=noninteractive
apt-get update -y
apt-get install -y curl wget git htop unzip ca-certificates gnupg lsb-release

echo "=== [3/3] Installing Docker Engine ==="
curl -fsSL https://get.docker.com -o /tmp/get-docker.sh
sh /tmp/get-docker.sh
usermod -aG docker ubuntu
systemctl enable docker
systemctl start docker
"@

Set-Content -Path "$env:TEMP\ec2-dokploy-userdata.sh" -Value $userData -Encoding Ascii
```

---

### Paso 4: Ajuste de Tipo de Instancia según Políticas de la Cuenta
* **Objetivo:** La política de la cuenta exigió tipos con elegibilidad Free-Tier. Se filtró el catálogo de tipos permitidos:
```powershell
& $aws ec2 describe-instance-types `
    --filters "Name=free-tier-eligible,Values=true" `
    --query "InstanceTypes[*].[InstanceType,VCpuInfo.DefaultVCpus,MemoryInfo.SizeInMiB,ProcessorInfo.SupportedArchitectures[0]]" `
    --output table
```
* **Resultado:** Se seleccionó `m7i-flex.large` (2 vCPUs x86_64, 8 GB RAM física + 8 GB Swap = 16 GB memoria total).

---

### Paso 5: Lanzamiento de la Instancia EC2
* **Objetivo:** Provisionar la máquina con 60 GB SSD gp3, User-Data y Security Group.
```powershell
$mapping = '[{"DeviceName":"/dev/sda1","Ebs":{"VolumeSize":60,"VolumeType":"gp3","DeleteOnTermination":true}}]'
Set-Content -Path "$env:TEMP\mapping.json" -Value $mapping -Encoding Ascii

$instanceJson = & $aws ec2 run-instances `
    --image-id "ami-09cdee81def788c75" `
    --instance-type m7i-flex.large `
    --key-name "lilith-key" `
    --security-group-ids "sg-0ba9ad08434d2477e" `
    --block-device-mappings "file://$env:TEMP\mapping.json" `
    --user-data "file://$env:TEMP\ec2-dokploy-userdata.sh" `
    --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=chronos-dss-aws},{Key=Project,Value=CHRONOS-DSS-UATF}]" `
    --output json

# Esperar a que la instancia esté en estado running
& $aws ec2 wait instance-running --instance-ids "i-0be6f9286c178719d"
```
* **Resultado:** Instancia creada con ID `i-0be6f9286c178719d` y disco `vol-0fcf549e104c83713` (60 GB gp3).

---

### Paso 6: Configuración de Permisos NTFS de la Llave SSH en Windows
* **Objetivo:** Corregir permisos en la llave `lilith-key.pem` para satisfacer las exigencias de OpenSSH.
```powershell
$keyPath = "C:\Users\krodr\Downloads\lilith-key.pem"
icacls.exe $keyPath /reset
icacls.exe $keyPath /inheritance:r
icacls.exe $keyPath /grant:r "$($env:USERNAME):(R)"

# Mover la llave al directorio estándar .ssh
Move-Item -Path "C:\Users\krodr\Downloads\lilith-key.pem" -Destination "C:\Users\krodr\.ssh\lilith-key.pem" -Force
```

---

### Paso 7: Instalación de Dokploy en la Instancia Remota
* **Objetivo:** Ejecutar el instalador oficial de Dokploy para Swarm, Traefik y PostgreSQL interno.
```powershell
ssh -i "C:\Users\krodr\.ssh\lilith-key.pem" -o StrictHostKeyChecking=no ubuntu@18.188.98.3 "curl -sSL https://dokploy.com/install.sh | sudo sh"
```
* **Resultado:** Dokploy v0.31.4, Traefik v3.7.19 y Dokploy-Postgres 16 instalados y saludables.

---

### Paso 8: Asignación y Asociación de la Elastic IP
* **Objetivo:** Evitar la pérdida de IP al apagar/iniciar la instancia asignando una dirección pública fija.
```powershell
# 1. Asignar Elastic IP en la región us-east-2
$allocJson = & $aws ec2 allocate-address `
    --domain vpc `
    --tag-specifications "ResourceType=elastic-ip,Tags=[{Key=Name,Value=chronos-dss-eip},{Key=Project,Value=CHRONOS-DSS-UATF}]" `
    --output json

# 2. Asociar Elastic IP a la instancia
& $aws ec2 associate-address `
    --instance-id "i-0be6f9286c178719d" `
    --allocation-id "eipalloc-077c651deeaf673c2" `
    --output json
```
* **Resultado:** IP pública permanente asignada: **`3.141.248.125`** (`eipassoc-05a8685e0f81a7dd5`).

---

### Paso 9: Verificación de Conectividad End-to-End
* **Objetivo:** Confirmar que tanto el puerto web 3000 (Dokploy) como el puerto 22 (SSH) responden a través de la nueva IP estática.
```powershell
# 1. Test HTTP sobre la IP estática
python -c "import urllib.request; res = urllib.request.urlopen('http://3.141.248.125:3000', timeout=5); print('Dokploy UI on Elastic IP:', res.getcode())"

# 2. Test SSH sobre la IP estática
ssh -i "C:\Users\krodr\.ssh\lilith-key.pem" -o StrictHostKeyChecking=no ubuntu@3.141.248.125 "echo 'SSH Connected!' && docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'"
```
* **Resultado:** HTTP 200 OK y todos los contenedores de Dokploy (`dokploy-traefik`, `dokploy`, `dokploy-postgres`) reportados como UP y saludables.