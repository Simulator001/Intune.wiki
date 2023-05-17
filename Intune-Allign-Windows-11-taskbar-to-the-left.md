Hi,

This is my first Github Article not sure if the right place for this but hopefully I can help somebody with this. 

If you want the windows taskbar alligned to the left run this script in powershell you can add this in intune 

$KeyPath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced"
$ValueName = "TaskbarAl"
$ValueData = "0"

if (Test-Path $KeyPath) {
    try {
        Get-ItemProperty -Path $KeyPath -Name $ValueName -ErrorAction Stop | Set-ItemProperty -Name $ValueName -Value $ValueData
    }
    catch [System.Management.Automation.ItemNotFoundException] {
        New-Item -Path $KeyPath -Force
        New-ItemProperty -Path $KeyPath -Name $ValueName -Value $ValueData -Force
    }
    catch {
        New-ItemProperty -Path $KeyPath -Name $ValueName -Value $ValueData -Type dword -Force
    }
}
else {
    New-Item -Path $KeyPath -Force
    New-ItemProperty -Path $KeyPath -Name $ValueName -Value $ValueData -Force
}


