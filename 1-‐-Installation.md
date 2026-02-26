## Framework Engine
To use Naftiko Framework, you must install and then run its engine.

### Docker usage
#### Prerequisites
* You need Docker or, if you are on macOS or Windows their Docker Desktop version. To do so, follow the official documentation:
  * [For Mac](https://docs.docker.com/desktop/setup/install/mac-install/)
  * [For Linux](https://docs.docker.com/desktop/setup/install/linux/)
  * [For Windows](https://docs.docker.com/desktop/setup/install/windows-install/)

* Be sure that Docker (or Docker Desktop) is running

#### Pull the Naftiko Framework Engine docker image
* Naftiko provides a docker image hosted in GitHub packages plateform. It is public, so you can easily pull it locally.
  ```bash
  docker pull ghcr.io/naftiko/framework:latest
  ```
  Then, you should see the image 'ghcr.io/naftiko/framework' in your Docker Desktop with the tag 'latest'. You can also display local images with this command:
  ```bash
  docker image ls
  ```

#### Configure your own capability
* Create your capability configuration file.\
  The Framework Engine runs capabilities. For that, it uses a capability configuration file. You first have to create this file locally according to the [specification](https://github.com/naftiko/framework/wiki/4-%E2%80%90-Specifications). This file must be a yaml or json file (yaml, yml, and json extensions are supported).

* Local hosts in your capability configuration file.\
  If your capability reffers to some local hosts, be carefull to not use 'localhost', but 'host.docker.internal' instead. This is because your capability will run into an isolated docker container, so 'localhost' will reffer to the container and not your local machine.
  For example:
  ```bash
  baseUri: "http://host.docker.internal:8080/api/"
  ```

#### Run the Framework Engine as a docker container
* Use a docker volume.\
  As you have to provide your local capability configuration file to the docker container, you must use a volume. This will be done using the '-v' option of the docker run command.

* Use port formwarding.\
  According to your configuration file, your capability will be exposed on a given port. Keep in mind that the framework engine runs in a container context, so this port won't be accessible from your local machine. You must use the port forwarding. This will be done using the '-p' option of the docker run command.

* Run Framework Engine using your capability.\
  Given a capability configuration file 'test.capability.yaml' and an exposition on port 8081, here is the command you have to execute to run the Framework Engine:
  ```bash
  docker run -p 8081:8081 -v full_path_to_your_capability_folder/test.capability.yaml:/app/test.capability.yaml ghcr.io/naftiko/framework:latest /app/test.capability.yaml
  ```
  Then you should be able to request your capability at http://localhost:8081

## CLI tool
The Naftiko framework provides a CLI tool.\
The goal of this CLI is to simplify configuration and validation. While everything can be done manually, the CLI provides helper commands.

## Installation
### macOS
For the moment, CLI is only provided for Apple Silicon (with M chip).
**Apple Silicon (M1/M2/M3/M4):**
```bash
# Download the binary
curl -L https://github.com/naftiko/framework/releases/latest/download/naftiko-cli-macos-arm64 -o naftiko

# Set binary as executable
chmod +x naftiko

# Delete the macOS quarantine (temporary step, because the binary is not signed yet)
xattr -d com.apple.quarantine naftiko

# Install
sudo mv naftiko /usr/local/bin/
```
### Linux
```bash
# Download the binary
curl -L https://github.com/naftiko/framework/releases/latest/download/naftiko-cli-linux-amd64 -o naftiko

# Set binary as executable
chmod +x naftiko

# Install
sudo mv naftiko /usr/local/bin/
```
### Windows
PowerShell installation is recommended.

**Open PowerShell as admin and execute:**
```powershell
# Create installation folder
New-Item -ItemType Directory -Force -Path "C:\Program Files\Naftiko"

# Download the binary
Invoke-WebRequest -Uri "https://github.com/naftiko/framework/releases/latest/download/naftiko-cli-windows-amd64.exe" -OutFile "C:\Program Files\Naftiko\naftiko.exe"

# Add to the system PATH
$oldPath = [Environment]::GetEnvironmentVariable('Path', 'Machine')
$newPath = $oldPath + ';C:\Program Files\Naftiko'
[Environment]::SetEnvironmentVariable('Path', $newPath, 'Machine')
```

## Test
After installation, you may have to restart your terminal. Then run this command to check the CLI is well installed:
```bash
naftiko --help
```
You should see the help of the command.

