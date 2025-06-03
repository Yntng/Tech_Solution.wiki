📝 PowerShell Backup Script for HDD to SSD Migration
Overview
This PowerShell script is designed to backup user data from an HDD, exclude unnecessary files/folders, and copy the data to a newly installed OS on an SSD. It's especially useful when reinstalling Windows and avoiding repeated manual effort.

🔧 Script Features
Uses robocopy for robust and resumable copying.

Excludes common bypass files and directories (e.g., Downloads, .cache, node_modules, etc.).

Logs the entire operation with timestamps.

Automatically creates the destination directory if it doesn't exist.

📄 PowerShell Script: backup.ps1
powershell
<div>
----------------------------------------------------------------------------------
# CONFIGURATION
$source = "D:\Users\username"
$destination = "E:\Users\username"
$logFile = "D:\backup_restore.log"

# Create destination directory if it doesn't exist
if (-Not (Test-Path $destination)) {
    New-Item -ItemType Directory -Path $destination
}

# Define excluded directories
$excludeDirs = @("Downloads", ".cache", "node_modules", "AppData\Local\Temp", "\.local\share\Trash")
$excludeArgs = $excludeDirs | ForEach-Object { "/XD", (Join-Path $source $_) }

# Logging start time
Add-Content -Path $logFile -Value "`n=== Backup started at $(Get-Date) ==="

# Run robocopy with exclusions
robocopy $source $destination /E /Z /R:3 /W:5 /V /LOG+:$logFile @excludeArgs

# Logging end time
Add-Content -Path $logFile -Value "=== Backup completed at $(Get-Date) ==="

---------------------------------------------------------------------------------------------------------

🛠️ How to Run the Script
Save the script as backup.ps1 in a user-friendly directory (e.g., Desktop).

Open PowerShell and navigate to the script folder:

powershell

**cd $env:USERPROFILE\Desktop**
(Optional) Unblock the script:

powershell

**Unblock-File .\backup.ps1**
Temporarily allow script execution:

powershell

**Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass**

Run the script:

powershell

**.\backup.ps1**
````

🚧 Common Errors & Fixes
Script not found: Make sure you are in the correct directory where backup.ps1 is located.

Execution policy error: Use Set-ExecutionPolicy as shown above to bypass restrictions temporarily.

Permission issues: Always run PowerShell as Administrator when accessing system/user folders.

✅ Customization Tips
To make it interactive: Prompt for $source and $destination using Read-Host.

To run multiple users’ folders: Use a loop and list of usernames.

To add file-type exclusions: Use robocopy's /XF option (e.g., /XF *.tmp).

Let me know if you'd like this turned into a Markdown file or added as a .ps1 + .md combo for GitHub!
