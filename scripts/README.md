# Awesome PowerShell Modules Scripts

This folder contains scripts that can be used to interrogate the awesome-powershell-modules readme.md.

## Get-ModuleAuthor

Lists the distinct PowerShell Gallery authors across README.md and how many modules each has on the list.

```powershell
.\Get-ModuleAuthor.ps1 | FT
```
```text
Author                Count
------                -----
Microsoft Corporation    12
Mark Wragg                8
Przemyslaw Klys           7
Jeff Hicks                5
Brandon Olin              3
Friedrich Weinmann        3
Not found                 2
AtlassianPS               2
Douglas Finke             2
Jordan Borean             2
...

```

## Get-ModuleDetails

Lists every module in README.md along with its name, URL, PowerShell Gallery author, and download count.

```powershell
.\Get-ModuleDetails.ps1 | FT

```
```text
Name                               Url                                                Author                     Downloads
----                               ---                                                ------                     ---------
Microsoft.PowerShell.PSResourceGet https://github.com/PowerShell/PSResourceGet#readme Microsoft Corporation      5023128
ModuleFast                         https://github.com/JustinGrote/ModuleFast#readme   Justin Grote @justinwgrote 7183
PSDepend                           https://github.com/PowerShellOrg/PSDepend#readme   Warren Frame               2079799
PSGalleryExplorer                  https://github.com/techthoughts2/PSGalleryExplore… Jake Morrison              16610
Pester                             https://github.com/pester/Pester#readme            Pester Team                40923786
PSScriptAnalyzer                   https://github.com/PowerShell/PSScriptAnalyzer#re… Microsoft Corporation      13672377
PSRule                             https://github.com/microsoft/PSRule#readme         Microsoft Corporation      4331219
Selenium                           https://github.com/adamdriscoll/selenium-powershe… Adam Driscoll              1706807
psake                              https://github.com/psake/psake#readme              James Kovacs               1329011
InvokeBuild                        https://github.com/nightroman/Invoke-Build#readme  Roman Kuzmin               2999721
...
```

## Find-NewGalleryModules

Lists modules published to the PowerShell Gallery 30-37 days ago (by default) that aren't already in README.md, as candidates to review for inclusion. Queries the Gallery's OData feed directly rather than via `Find-Module`, so it stays fast even as the gallery grows.

```powershell
.\Find-NewGalleryModules.ps1 | Format-Table Name, Published, Downloads, ProjectUrl
```
```text
Name                           Published           Downloads ProjectUrl
----                           ---------           --------- ----------
PS_Completers                  08/10/2026 07:06:25         0 https://www.powershellgallery.com/packages/PS_Completers
XMLLab                         08/10/2026 04:24:32        16 https://github.com/brianary/XMLLab/
F5-LTM                         08/10/2026 02:18:30    459178 https://github.com/joel74/POSH-LTM-Rest
PoSh.FluidTemplateEngine       07/10/2026 22:17:08        83 https://github.com/jul-m/PoSh.FluidTemplateEngine
...
```
## Invoke-CandidateScan

Downloads each candidate module from a `Find-NewGalleryModules` JSON export with `Save-PSResource` and statically analyses it without importing or running it: PSScriptAnalyzer (with explicit settings, so a package can't supply its own rules), regex checks for download cradles, encoded commands, base64 blobs, AV/AMSI tampering and persistence, manifest settings that run code on import, and bundled binaries. Also requests each project URL and records whether it exists. Used by the New Modules Check workflow ahead of the AI review.

```powershell
.\Find-NewGalleryModules.ps1 | ConvertTo-Json | Out-File candidates.json
.\Invoke-CandidateScan.ps1 -CandidatesPath candidates.json -DownloadPath scan -OutputPath analysis.json
```

## Add-ReviewedModules

Validates the AI review's JSON output and applies it to README.md: only real candidates can be added (name and URL come from the candidates file), the category must be an existing one, descriptions must be plain single-line text, and anything unscanned, failing security review, or whose project URL the scan found to be missing (404 or 410) is blocked. A project URL the scan couldn't check conclusively is flagged for maintainer attention instead. Writes a markdown report used as the PR body. Used by the New Modules Check workflow's write job.

```powershell
.\Add-ReviewedModules.ps1 -CandidatesPath candidates.json -AnalysisPath analysis.json -ReviewPath review.json -BodyPath report.md
```
