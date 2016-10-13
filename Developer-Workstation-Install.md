# Setting up for development on AutoRest.

Expected time around 100 minutes to install.

- 90 minutes for VS Community
- 10 minutes for everything else 😭 

### Software Installed/operations:
- Windows 10 Anniversary - (has PackageManagement, developer mode and supports WSL.)
- JDK 8
- Android SDK
- NodeJS
- Gulp
- Ruby 2.3
- Ruby Devkit
  Including missing CA Roots for Ruby
- Python 2.7
- Python 3.5
- Tox
- Gradle
- Go 
- Glide
- Git (copies git to x86 program files too. )
- allows java, node, ruby, go, glide thru the firewall.
- vs community (full install) 
  **NOTE**: If you want a different SKU of Visual Studio, install it first, before running this script!
- disables strong name verification on assemblies
- vs code
- dotnet cli 
- Reboot

## Process
- Enable Developer Mode 
  In Cortana, search for `developer settings`
  click "Developer Mode", answer "yes"
  scroll down, and click apply, apply, apply
  Close Settings.
  Reboot (win-r `shutdown -r -t 0`)

- After Reboot, login then:
  Win-x , `cmd prompt (admin)` -- (ELEVATED!)
  start Powershell and run this command:

``` powershell
   # See the actual script at: https://github.com/Azure/autorest/blob/master/Tools/setup-developerworkstation.ps1 
   # download the install script and run it.
   iwr https://raw.githubusercontent.com/Azure/autorest/master/Tools/setup-developerworkstation.ps1 -OutFile c:\install-software.ps1 ; c:\install-software.ps1
```