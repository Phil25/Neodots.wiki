# Random tips for environment setups


### Windows 10 map Caps Lock to Esc:

In administrator PowerShell:
```powershell
$hexified = "00,00,00,00,00,00,00,00,02,00,00,00,01,00,3a,00,00,00,00,00".Split(',') | % { "0x$_"};
$kbLayout = 'HKLM:\System\CurrentControlSet\Control\Keyboard Layout';
New-ItemProperty -Path $kbLayout -Name "Scancode Map" -PropertyType Binary -Value ([byte[]]$hexified);
```
source (but outdated?): https://superuser.com/a/997448