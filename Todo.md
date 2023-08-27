- убрать баннер в настройках

reg add "HKEY_LOCAL_MACHINE\SYSTEM\ControlSet001\Control\FeatureManagement\Overrides\4\4095660171" /V EnabledState /T REG_DWORD /F /D 1
reg add "HKEY_LOCAL_MACHINE\SYSTEM\ControlSet001\Control\FeatureManagement\Overrides\4\4095660171" /V EnabledStateOptions /T REG_DWORD /F /D 1
reg add "HKEY_LOCAL_MACHINE\SYSTEM\ControlSet001\Control\FeatureManagement\Overrides\4\2674077835" /V EnabledState /T REG_DWORD /F /D 1
reg add "HKEY_LOCAL_MACHINE\SYSTEM\ControlSet001\Control\FeatureManagement\Overrides\4\2674077835" /V EnabledStateOptions /T REG_DWORD /F /D 1

- Там еще ключей пресс, по крайней мере у меня.

4095660171 есть

2674077835 нет

У меня EnabledState = 2, EnabledStateOptions = 1

У меня лишних рекл. банеров нет, кроме Имя компа, и Центра обновления 

reg add HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32 /ve /d "" /f

- https://gist.github.com/zy26/13c64ded5fca64045495ac89f073df3b
- https://gist.github.com/Espionage724/7d0cdd8c2ac09ec7cdfab85d62ff49e6
- 
## Design
https://www.elevenforum.com/t/add-icon-to-new-context-menu-entry.4574/
<br>
https://mega.nz/folder/hhFjRCyD#mpUfKXgrHijqTIdWmVmH3g

## Разного рода хлам
simple disable key startup (использовали для информатики)

hidden start (полезная компания)

https://github.com/HotCakeX/Harden-Windows-Security