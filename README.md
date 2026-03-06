# Manual copy driver from host to vm

```
# mount image
Mount-VHD -Path "C:\ProgramData\Microsoft\Windows\Virtual Hard Disks\Win11.vhdx"

# remove old directory
takeown /f "E:\Windows\System32\DriverStore" /r /d y
icacls "E:\Windows\System32\DriverStore" /grant administrators:F /t
Remove-Item -Path "E:\Windows\System32\DriverStore\FileRepository\nv\*" -Recurse -Force

# copy from host to vm
Copy-Item -Path "C:\Windows\System32\DriverStore\FileRepository\nv*" -Destination "E:\Windows\System32\DriverStore\FileRepository\" -Recurse -Force
Copy-Item -Path "C:\Windows\System32\nv*" -Destination "E:\Windows\System32\" -Recurse -Force
Copy-Item -Path "C:\Windows\System32\drivers\nv\*" -Destination "E:\Windows\System32\drivers" -Recurse -Force

# unmount image
Dismount-VHD -Path "C:\ProgramData\Microsoft\Windows\Virtual Hard Disks\Win11.vhdx"

# export base vm
Export-VM -Name "Win10" -Path "C:\ProgramData\Microsoft\Windows\Virtual Hard Disks"
Import-VM -Path "C:\ProgramData\Microsoft\Windows\Virtual Hard Disks\Win10" -Copy -GenerateNewId -VhdDestinationPath "C:\ProgramData\Microsoft\Windows\Virtual Hard Disks"

# clone vm
Import-VM -Path "Win10" -Copy -GenerateNewId -VhdDestinationPath .
Rename-VM -Name "Win10" -NewName "Win11"
```
