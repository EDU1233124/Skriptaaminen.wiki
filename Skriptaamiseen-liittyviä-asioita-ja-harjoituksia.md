 Luo exelin avulla alla olevan kuvan mukainen taulukko 
<img width="1352" height="296" alt="image" src="https://github.com/user-attachments/assets/f2cc91a2-fa2b-4c5e-9085-8e5508560601" />

# Skripti, jolla luodaan käyttäjätilit CSV-tiedostosta

$Password = ConvertTo-SecureString "Q2werty7" -AsPlainText -Force

$UserData = Import-Csv -Path "C:\Users\Administrator\Documents\NewUsers.csv" `
-Delimiter ";" -Encoding Default

$UserData | Out-GridView

$UserData | New-ADUser -AccountPassword $Password -Enabled 1
`
