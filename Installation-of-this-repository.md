A simple MQTT-based controller to remotely start and stop the AWS Systems Manager (SSM) agent on your device.
---

## Prerequisites

- AWS IoT Core Endpoint and certificates
- Raspberry Pi (or a Linux-based system)


## Installation
1. Open the terminal of your raspberry and navigate to workspace.
```bash
cd ~/workspace
```
2. Clone the repository
```bash
git clone https://github.com/ClimateNetTumoLabs/ssm_status_controller.git
```
3. Navigate to `app/` directory
```bash
cd ssm_status_controller/app/
```
4. Copy `env_template` to `.env`
```bash
cp env_template .env
vim .env
```
OR

```bash
echo "IOT_ENDPOINT=dqfhk" > .env
```
> [!IMPORTANT]  
> Replace the `IOT_ENDPOINT` with your _`IoT Core endpoint`_ which you can find in [Domain Configurations](https://us-east-1.console.aws.amazon.com/iot/home?region=us-east-1#/domain-configuration-hub).
5. Copy certificates from `raspberry_soft` to this application
```bash
cp -r /home/raspberry/workspace/raspberry_soft/app/utils/certificates/ /home/raspberry/workspace/ssm_status_controller/app/
```
6. Run the installation script: Run the installation script with sudo privilage:
```bash
cd /home/raspberry/workspace/ssm_status_controller/
chmod +x install.sh 
sudo ./install.sh
```
7. Disable the amazon agent so it won't restart on boot.
```bash
sudo systemctl stop amazon-ssm-agent.service
sudo systemctl disable amazon-ssm-agent.service
```
