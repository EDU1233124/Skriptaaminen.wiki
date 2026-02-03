 Luo exelin avulla alla olevan kuvan mukainen taulukko 
<img width="1352" height="296" alt="image" src="https://github.com/user-attachments/assets/f2cc91a2-fa2b-4c5e-9085-8e5508560601" />
``
# Skripti, jolla luodaan käyttäjätilit CSV-tiedostosta

$Password = ConvertTo-SecureString "Q2werty7" -AsPlainText -Force

$UserData = Import-Csv -Path "C:\Users\Administrator\Documents\NewUsers.csv" `
-Delimiter ";" -Encoding Default

$UserData | Out-GridView

$UserData | New-ADUser -AccountPassword $Password -Enabled 1
`
## Shedulerin luominen 

# ajastettu ryhmie nja käyttäjien dokumentointi CVS-tiedostoon
``
# Polku ajastetusti ajettavaan skriptiin
$skripti = "C:\Users\Administrator\Documents\DocumentGroupsAndUsers.ps1"
Polku PowerShell-tulkiin
$PSPath = "C:\Windows\System32\windowsPowerShell\v1.0\powershell.exe"

# Luodaan uusi suoritettava toiminto (Action)
$Toiminto = New-ScheduledTaskAction -Execute $PSPath -Argument -`"-NonInteractive -NoLogo -NoProfile -File $skripti"

# Luodaan uusi aikataulu (käynnististin - trigger)
$Aloitus = New-ScheduledTaskTrigger -weekly -Daysofweek Tuesday -At "11:45"]

# Luodaan uusi työ (Task) ajastimen työjonoon
$Työ = New-ScheduledTask -Action $Toiminto -Trigger $Aloitus -Settings(New-ScheduledTaskSettingsSet)

# Työ on lopuksi rekisteröitävä työjonoon
$Työ | Register-ScheduledTask -TaskName "GroupDocumentation" -User "dokumentointi" -Password "Q2werty7"
``