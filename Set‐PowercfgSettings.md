Sets powercfg settings.

# Syntax
```powershell
Set-PowercfgSettings
   [-ComputerName <String>]
   [[-PowerScheme] <String>]
   [-SubGroup] <String>
   [-Setting] <String>
   [-Value] <Int32>
   [-SetAC ]
   [-SetDC ]
   [-Force ]
   [-WhatIf ]
   [-Confirm ]
   [<CommonParameters>]
```
```powershell
Set-PowercfgSettings
   [-ComputerName <String>]
   [-Value] <Int32>
   [-p_Setting <PowerCfgSetting>]
   [-SetAC ]
   [-SetDC ]
   [-Force ]
   [-WhatIf ]
   [-Confirm ]
   [<CommonParameters>]
```
# Description
Set setting values to PowerCfg or pipe settings from Get-PowercfgSettings and set values.
# Example 1: Set AC and DC values of a setting
```powershell
Set-PowercfgSettings -ComputerName $computername -PowerScheme 'High Performance' -SubGroup display -setting 'Turn off' -SetAC -SetDC -Value 120
```
On a remote computer, sets the 'Turn off display' setting of the 'Display' subgroup on the 'High Performance' power scheme to 120 seconds on both AC and DC configurations.
# Example 2: Piping from Get-PowerCfgSettings
```powershell
Get-PowerCfgSettings -SubGroup display -Setting "Display Brightness" | Set-PowerCfgSettings -SetAC -Value 400 -Force
```
Gets the "Display Brightness" setting from the "Display" Subgroup and passes it to Set-PowerCfgSettings where it's AC value is set to 400.
# Parameters
### -ComputerName
Target a specified computer. When piping results from Get-PowercfgSettings, the original targeted computer is retained and this parameter is not necessary.
|Attribute|Value|
|---------|-----|
|Type:    |[String](https://learn.microsoft.com/en-us/dotnet/api/system.string)|
|Required?|false|
|Position?|named|
|Default value| |
|Accept pipeline input?|false|
|Accept wildcard characters?|false|
### -PowerScheme
Specify the PowerScheme of which settings to be modified. When not used, the currently active power plan is used by default.
|Attribute|Value|
|---------|-----|
|Type:    |[String](https://learn.microsoft.com/en-us/dotnet/api/system.string)|
|Required?|false|
|Position?|1|
|Default value| |
|Accept pipeline input?|false|
|Accept wildcard characters?|false|
### -SubGroup
Specified SubGroup that holds the settings that can be changed.
|Attribute|Value|
|---------|-----|
|Type:    |[String](https://learn.microsoft.com/en-us/dotnet/api/system.string)|
|Required?|true|
|Position?|2|
|Default value| |
|Accept pipeline input?|false|
|Accept wildcard characters?|false|
### -Setting
The setting to be modified. See Get-PowercfgSettings to see valid ranges and options.
|Attribute|Value|
|---------|-----|
|Type:    |[String](https://learn.microsoft.com/en-us/dotnet/api/system.string)|
|Required?|true|
|Position?|3|
|Default value| |
|Accept pipeline input?|false|
|Accept wildcard characters?|false|
### -Value
Value of which to set the specified setting to.
|Attribute|Value|
|---------|-----|
|Type:    |[Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32)
|Required?|true|
|Position?|4|
|Default value|0|
|Accept pipeline input?|false|
|Accept wildcard characters?|false|
### -SetAC
Set value to the AC mode. Can be used with SetDC to modify both values.
|Attribute|Value|
|---------|-----|
|Type:    |[Switch](https://learn.microsoft.com/en-us/dotnet/api/system.management.automation.switchparameter)
|Required?|false|
|Position?|named|
|Default value|False|
|Accept pipeline input?|false|
|Accept wildcard characters?|false|
### -SetDC
Set value to the DC mode. Can be used with SetAC to modify both values.
|Attribute|Value|
|---------|-----|
|Type:    |[Switch](https://learn.microsoft.com/en-us/dotnet/api/system.management.automation.switchparameter)
|Required?                    |false|
|Position?                    |named|
|Default value                |False|
|Accept pipeline input?       |false|
|Accept wildcard characters?  |false|
### -Force
Ignore prompt from ShouldProcess, attempt to complete action silently.
|Attribute|Value|
|---------|-----|
|Type:    |[Switch](https://learn.microsoft.com/en-us/dotnet/api/system.management.automation.switchparameter)
|Required?                    |false|
|Position?                    |named|
|Default value                |False|
|Accept pipeline input?       |false|
|Accept wildcard characters?  |false|
### -WhatIf
|Attribute|Value|
|---------|-----|
|Type:    |[Switch](https://learn.microsoft.com/en-us/dotnet/api/system.management.automation.switchparameter)
|Required?                    |false|
|Position?                    |named|
|Default value                | |
|Accept pipeline input?       |false|
|Accept wildcard characters?  |false|
### -Confirm
|Attribute|Value|
|---------|-----|
|Type:    |[Switch](https://learn.microsoft.com/en-us/dotnet/api/system.management.automation.switchparameter)
|Required?                    |false|
|Position?                    |named|
|Default value                | |
|Accept pipeline input?       |false|
|Accept wildcard characters?  |false|
# Inputs
ComputerName
PowerScheme
SubGroup
Setting
[PowerCfgSetting]
# Outputs
[PowerCfgSetting] 