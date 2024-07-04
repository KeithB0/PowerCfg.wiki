Gets powercfg configuration data with object-oriented output.

# Syntax
```powershell
Get-PowercfgSettings
   [-ComputerName <String>]
   [[-PowerScheme] <String>]
   [[-SubGroup] <String>]
   [[-Setting] <String>]
   [<CommonParameters>]
```
```powershell
Get-PowercfgSettings
   [-List ]
   [-ComputerName <String>]
   [<CommonParameters>]
```
# DESCRIPTION
Can list power schemes, list subgroups of a selected power scheme, and list settings of subgroups as well as their available and current settings.
# EXAMPLE 1: List power schemes
```powershell
Get-PowercfgSettings -List
```
Output example:
```powershell
Name                    Active
----                    ------
Balanced                True
High performance        False
Power saver             False
```
All available power plans will be listed. As where cmd's active scheme is marked with a `*`, this one uses boolean values where only one can be **True**.  
Output data type is PowerCfgPlan
# EXAMPLE 2: List SubGroups of a specified power scheme
```powershell
Get-PowercfgSettings -PowerScheme Balanced
```
Outputs the table of available subgroups for that power scheme. The **Settings** column is a list of objects where the actual setting values can be shown for any specified subgroup.  
Output data type is PowerCfgSubGroup
# EXAMPLE 3: List Settings of a specified subgroup on a remote computer
```powershell
Get-PowercfgSettings -ComputerName $computerName -PowerScheme "High Performance" -SubGroup Sleep
```
The **ComputerName** parameter runs an `Invoke-Command` to a target system, pulling it's powercfg data. The result is a list of settings, in this case, from the "Sleep" subgroup of the "High Performance" power scheme. When no power scheme is specified, the active power plan is defaulted to.  
Output data type is PowerCfgSetting
# Parameters
### -List
Lists power schemes available on the system.
|Attribute|Value|
|---------|-----|
|Type:|[SwitchParameter](https://learn.microsoft.com/en-us/dotnet/api/system.management.automation.switchparameter)|
|Required?|false|
|Position?|named|
|Default value|False|
|Accept pipeline input?|false|
|Accept wildcard characters?|false|
### -ComputerName
Allows for targeting a remote system in which queries are made over WinRM.
|Attribute|Value|
|---------|-----|
|Type:    |[String](https://learn.microsoft.com/en-us/dotnet/api/system.string)|
|Required?|false|
|Position?|named|
|Default value|False|
|Accept pipeline input?|false|
|Accept wildcard characters?|false|
### -PowerScheme
Specify a power plan of which to list the subgroup data. This view doesn't offer much on its own, but provides a layer of which to filter and find settings. When none is specified, it uses the currently active scheme.
|Attribute|Value|
|---------|-----|
|Type:|[String](https://learn.microsoft.com/en-us/dotnet/api/system.string)|
|Required?|false|
|Position?|1|
|Default value| |
|Accept pipeline input?|false|
|Accept wildcard characters?|false|
### -SubGroup
Shows the subgroup's available settings, their optional values, ranges, and current settings.
|Attribute|Value|
|---------|-----|
|Type:|[String](https://learn.microsoft.com/en-us/dotnet/api/system.string)|
|Required?|false|
|Position?|2|
|Default value| |
|Accept pipeline input?|false|
|Accept wildcard characters?|false|
### -Setting
Selects a single specified setting to show of those available in the subgroup. Useful for piping the object to Set-PowercfgSettings for manipulation.
|Attribute|Value|
|---------|-----|
|Type:|[String](https://learn.microsoft.com/en-us/dotnet/api/system.string)|
|Required?|false|
|Position?|3|
|Default value| |
|Accept pipeline input?|false|
|Accept wildcard characters?|false|
# INPUTS
[Switch]List  
[String]ComputerName  
[String]PowerScheme  
[String]SubGroup  
# OUTPUTS
[Array]  
[Hashtable]  
[PowerCfgSetting]  
[PowerCfgPlan]  
[PowerCfgSubGroup]  
