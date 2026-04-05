---
name: tune
description: >
  Cross-platform PC/Mac performance cleanup, optimization, and hardware diagnostics skill.
  Use this whenever the user says "tune", "optimize", "speed up", "my PC is slow",
  "clean up my laptop", "fix performance", "make it faster", "my Mac is slow",
  "check my battery", "can I upgrade my RAM", "how much RAM can I add", "is my battery dying",
  "battery drains fast", or anything related to Windows or macOS performance, hardware health,
  battery life, RAM upgrades, lag, slowness, or bloat.
  Supports modes: /tune (full), /tune quick, /tune deep, /tune dry, /tune battery, /tune hardware
  Works on Windows, macOS Intel, and macOS Apple Silicon (M1/M2/M3/M4).
---

# Tune — Cross-Platform Performance Optimizer & Hardware Advisor

## Modes

Check if the user specified a mode in their message:

| Mode | What it does |
|------|-------------|
| `/tune` or `/tune deep` | Full cleanup + hardware report (default) |
| `/tune quick` | Fast pass: kill processes, flush DNS, clear small caches only |
| `/tune dry` | Preview only — show what WOULD be done, nothing runs |
| `/tune battery` | Battery health and upgrade advice only |
| `/tune hardware` | Hardware diagnostics and upgrade advice only |
| `/tune cache` | Cache and browser cleanup only |
| `/tune startup` | Startup/login items only |

In dry-run mode, prefix every action with `[DRY RUN]` and describe what would happen without executing.

---

## Step 0: Detect OS and Architecture

```bash
uname -s 2>/dev/null || echo "Windows"
uname -m 2>/dev/null || echo "unknown"
```

- `Darwin` + `arm64` → **macOS Apple Silicon path**
- `Darwin` + `x86_64` → **macOS Intel path**
- `Windows` or command fails → **Windows path**

---

## WINDOWS PATH

Run all commands via `powershell -Command "..."` through the Bash tool.

### W0: Capture baseline + hardware info
```powershell
# RAM baseline
$os = Get-CimInstance Win32_OperatingSystem
$free = [math]::Round($os.FreePhysicalMemory / 1MB, 2)
$total = [math]::Round($os.TotalVisibleMemorySize / 1MB, 2)
Write-Host "BEFORE — RAM free: $free GB / $total GB"

# CPU and system model
$cpu = (Get-CimInstance Win32_Processor).Name
$model = (Get-CimInstance Win32_ComputerSystem).Model
$mfr = (Get-CimInstance Win32_ComputerSystem).Manufacturer
Write-Host "System: $mfr $model"
Write-Host "CPU: $cpu"
```

### W1: Hardware diagnostics — RAM upgrade potential
```powershell
# Current RAM sticks
$sticks = Get-CimInstance Win32_PhysicalMemory | Select-Object Capacity, Speed, MemoryType, FormFactor
$sticks | ForEach-Object {
    $gb = [math]::Round($_.Capacity / 1GB, 0)
    Write-Host "RAM stick: $gb GB @ $($_.Speed) MHz"
}

# Max supported RAM and slots
$maxRAM = (Get-CimInstance Win32_PhysicalMemoryArray).MaxCapacity
$slots = (Get-CimInstance Win32_PhysicalMemoryArray).MemoryDevices
$usedSlots = ($sticks | Measure-Object).Count
$maxGB = [math]::Round($maxRAM / 1MB, 0)
$currentGB = [math]::Round(($sticks | Measure-Object -Property Capacity -Sum).Sum / 1GB, 0)

Write-Host "RAM slots: $usedSlots used / $slots total"
Write-Host "Current RAM: $currentGB GB"
Write-Host "Max supported RAM: $maxGB GB"

if ($maxGB -gt $currentGB) {
    $upgradeable = $maxGB - $currentGB
    Write-Host "UPGRADE POSSIBLE: Can add up to $upgradeable GB more RAM"
    if ($usedSlots -lt $slots) {
        Write-Host "  Free slots: $(($slots - $usedSlots)) slot(s) available"
    } else {
        Write-Host "  Note: All slots used — must replace existing sticks to upgrade"
    }
} else {
    Write-Host "RAM is already at maximum for this model"
}
```

### W2: Battery health diagnostics
```powershell
$battery = Get-CimInstance Win32_Battery -ErrorAction SilentlyContinue
if ($battery) {
    $statusMap = @{1="Discharging";2="AC Power (plugged in)";3="Fully Charged";4="Low";5="Critical";6="Charging";7="Charging+High";8="Charging+Low";9="Charging+Critical";10="Undefined";11="Partially Charged"}
    Write-Host "Battery status : $($statusMap[$battery.BatteryStatus])"

    # Generate full battery report
    $reportPath = "$env:TEMP\battery_report.html"
    powercfg /batteryreport /output $reportPath 2>$null
    $html = Get-Content $reportPath -Raw -ErrorAction SilentlyContinue

    if ($html) {
        # Parse design capacity
        $designMatch = [regex]::Match($html, 'DESIGN CAPACITY[^0-9]*([0-9,]+)\s*mWh')
        $designMwh = [int]($designMatch.Groups[1].Value -replace ',','')

        # Parse cycle count
        $cycleMatch = [regex]::Match($html, 'CYCLE COUNT[^0-9]*([0-9]+)')
        $cycles = $cycleMatch.Groups[1].Value

        # Parse capacity history — last 10 entries (date : fullCharge / design)
        $histMatches = [regex]::Matches($html, '([0-9]{4}-[0-9]{2}-[0-9]{2})[^0-9]*([0-9,]+)\s*mWh[^0-9]*([0-9,]+)\s*mWh')
        $recentFull = 0
        if ($histMatches.Count -gt 0) {
            $last = $histMatches[$histMatches.Count - 2]  # second-to-last avoids anomalous final entry
            $recentFull = [int]($last.Groups[2].Value -replace ',','')
            $lastDate = $last.Groups[1].Value
        }

        Write-Host "Design capacity: $designMwh mWh"
        Write-Host "Current full charge: $recentFull mWh (as of $lastDate)"
        Write-Host "Cycle count: $cycles"

        if ($designMwh -gt 0 -and $recentFull -gt 0) {
            $health = [math]::Round(($recentFull / $designMwh) * 100, 1)
            Write-Host "Battery health: $health%"

            if ($health -lt 20) {
                Write-Host "STATUS: BATTERY DEAD — holds almost no charge. Laptop will shut down immediately when unplugged or last only minutes. Replace now."
                Write-Host "IMPACT: This is why your laptop needs to stay plugged in all the time."
            } elseif ($health -lt 40) {
                Write-Host "STATUS: BATTERY FAILING — replace soon. Expect less than 30 min unplugged."
            } elseif ($health -lt 60) {
                Write-Host "STATUS: BATTERY DEGRADED — noticeably shorter runtime, replace within a few months."
            } elseif ($health -lt 80) {
                Write-Host "STATUS: BATTERY WORN — plan for replacement within 6 months."
            } else {
                Write-Host "STATUS: BATTERY HEALTHY"
            }

            # Cycle count warning
            if ([int]$cycles -gt 1000) {
                Write-Host "NOTE: High cycle count ($cycles) — batteries typically rated for 500-1000 cycles."
            } elseif ([int]$cycles -lt 500 -and $health -lt 50) {
                Write-Host "NOTE: Low cycle count ($cycles) but high degradation — battery likely damaged by heat or deep discharge, not normal wear."
            }
        }

        # Capacity degradation history (last 5 entries)
        Write-Host "`nCapacity history (recent):"
        $histMatches | Select-Object -Last 5 | ForEach-Object {
            $fc = [int]($_.Groups[2].Value -replace ',','')
            $pct = if ($designMwh -gt 0) { [math]::Round($fc / $designMwh * 100, 0) } else { 0 }
            Write-Host "  $($_.Groups[1].Value) : $fc mWh ($pct% of original)"
        }

        # Lookup battery model number from system for replacement advice
        $systemModel = (Get-CimInstance Win32_ComputerSystem).Model
        Write-Host "`nSystem model: $systemModel"
        Write-Host "Full battery report: $reportPath"
    }
} else {
    Write-Host "No battery detected (desktop PC or battery not reporting via WMI)"
}
```

After running the battery check, provide a **plain-English battery assessment** in the report:
- State the health % clearly
- Explain what it means in real-world terms (e.g. "this is why you need to stay plugged in")
- Give the specific battery model number to buy for this laptop (look it up based on the system model)
- Give an estimated replacement cost range
- Rate the urgency: Replace Now / Replace Soon / Monitor / Healthy

### W3: Disk health check (SMART)
```powershell
$disks = Get-PhysicalDisk | Select-Object FriendlyName, MediaType, HealthStatus, OperationalStatus, Size
$disks | ForEach-Object {
    $sizeGB = [math]::Round($_.Size / 1GB, 0)
    Write-Host "Disk: $($_.FriendlyName) | $($_.MediaType) | $sizeGB GB | Health: $($_.HealthStatus) | Status: $($_.OperationalStatus)"
    if ($_.HealthStatus -ne "Healthy") {
        Write-Host "  WARNING: Disk health issue detected — back up data immediately!"
    }
}

# Disk space
Get-PSDrive -PSProvider FileSystem | Where-Object { $_.Used -gt 0 } | ForEach-Object {
    $usedGB = [math]::Round($_.Used / 1GB, 1)
    $freeGB = [math]::Round($_.Free / 1GB, 1)
    $totalGB = [math]::Round(($_.Used + $_.Free) / 1GB, 1)
    $usedPct = [math]::Round(($_.Used / ($_.Used + $_.Free)) * 100, 0)
    Write-Host "Drive $($_.Name): $usedGB GB used / $totalGB GB ($usedPct% full | $freeGB GB free)"
    if ($usedPct -gt 90) { Write-Host "  WARNING: Drive almost full — performance will suffer!" }
}
```

### W4: Large file scanner (>500MB)
```powershell
Write-Host "Scanning for large files (>500MB)..."
$largePaths = @("$env:USERPROFILE\Downloads", "$env:USERPROFILE\Documents", "$env:USERPROFILE\Desktop", "$env:USERPROFILE\Videos")
foreach ($path in $largePaths) {
    if (Test-Path $path) {
        Get-ChildItem $path -Recurse -File -ErrorAction SilentlyContinue |
            Where-Object { $_.Length -gt 500MB } |
            Sort-Object Length -Descending |
            Select-Object -First 5 |
            ForEach-Object {
                $sizeGB = [math]::Round($_.Length / 1GB, 2)
                Write-Host "  $sizeGB GB — $($_.FullName)"
            }
    }
}
```

### W5: Kill unnecessary background processes
```powershell
$targets = @('RiotClientServices','vgtray','RiotClientCrashHandler','EpicGamesLauncher','EpicWebHelper')
foreach ($proc in $targets) {
    if (Get-Process -Name $proc -ErrorAction SilentlyContinue) {
        Stop-Process -Name $proc -Force
        Write-Host "Killed: $proc"
    }
}
```

### W6: Disable startup programs
```powershell
$keys = @('Steam','RiotClient','EpicGamesLauncher','Discord',
          'MicrosoftEdgeAutoLaunch_5B322E5793BA0C13F7438A3EB30CBCD1',
          'Docker Desktop','Figma Agent','com.squirrel.Teams.Teams')
foreach ($key in $keys) {
    try {
        Remove-ItemProperty -Path 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Run' -Name $key -ErrorAction Stop
        Write-Host "Startup disabled: $key"
    } catch { Write-Host "Skipped: $key" }
}
```

### W7: Disable background services
```powershell
foreach ($svc in @('DiagTrack','SysMain','MapsBroker')) {
    Stop-Service -Name $svc -Force -ErrorAction SilentlyContinue
    Set-Service -Name $svc -StartupType Disabled -ErrorAction SilentlyContinue
    Write-Host "Service disabled: $svc"
}
```

### W8: Power plan to High Performance
```powershell
powercfg /setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c
Write-Host "Power plan: High Performance"
```

### W9: Visual effects — Best Performance
```powershell
$vfx = 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\VisualEffects'
if (!(Test-Path $vfx)) { New-Item -Path $vfx -Force | Out-Null }
Set-ItemProperty $vfx -Name 'VisualFXSetting' -Value 2 -Type DWord
Set-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced' -Name 'TaskbarAnimations' -Value 0 -Type DWord
Set-ItemProperty 'HKCU:\Software\Microsoft\Windows\DWM' -Name 'EnableAeroPeek' -Value 0 -Type DWord -ErrorAction SilentlyContinue
Write-Host "Visual effects: Best Performance"
```

### W10: Browser cache cleanup
```powershell
$browserCaches = @(
    "$env:LOCALAPPDATA\Google\Chrome\User Data\Default\Cache",
    "$env:LOCALAPPDATA\Google\Chrome\User Data\Default\Code Cache",
    "$env:LOCALAPPDATA\Microsoft\Edge\User Data\Default\Cache",
    "$env:LOCALAPPDATA\Microsoft\Edge\User Data\Default\Code Cache",
    "$env:APPDATA\Mozilla\Firefox\Profiles"
)
$freed = 0
foreach ($path in $browserCaches) {
    if (Test-Path $path) {
        $size = (Get-ChildItem $path -Recurse -Force -ErrorAction SilentlyContinue | Measure-Object Length -Sum).Sum
        Get-ChildItem $path -Recurse -Force -ErrorAction SilentlyContinue |
            Remove-Item -Force -Recurse -ErrorAction SilentlyContinue
        $freed += $size
        Write-Host "Browser cache cleared: $path"
    }
}
Write-Host "Browser caches freed: ~$([math]::Round($freed/1MB,1)) MB"
```

### W11: Developer tool cache cleanup
```powershell
$devCaches = @(
    @{ Path = "$env:APPDATA\npm-cache"; Name = "npm" },
    @{ Path = "$env:LOCALAPPDATA\pip\Cache"; Name = "pip" },
    @{ Path = "$env:LOCALAPPDATA\Yarn\Cache"; Name = "yarn" },
    @{ Path = "$env:USERPROFILE\.gradle\caches"; Name = "Gradle" },
    @{ Path = "$env:USERPROFILE\.m2\repository"; Name = "Maven" }
)
foreach ($cache in $devCaches) {
    if (Test-Path $cache.Path) {
        $size = (Get-ChildItem $cache.Path -Recurse -Force -ErrorAction SilentlyContinue | Measure-Object Length -Sum).Sum
        Write-Host "$($cache.Name) cache: ~$([math]::Round($size/1MB,0)) MB (located at $($cache.Path))"
    }
}
Write-Host "(Dev caches listed above — remove manually or say 'clear npm cache' etc. to clean specific ones)"
```

### W12: Docker cleanup (if installed)
```powershell
if (Get-Command docker -ErrorAction SilentlyContinue) {
    $dockerInfo = docker system df 2>$null
    Write-Host "Docker disk usage:"
    Write-Host $dockerInfo
    # Prune only stopped containers and dangling images (safe)
    docker container prune -f 2>$null | Out-Null
    docker image prune -f 2>$null | Out-Null
    Write-Host "Docker: stopped containers and dangling images pruned"
} else {
    Write-Host "Docker: not installed"
}
```

### W13: Disable Edge background + flush DNS
```powershell
$edge = 'HKCU:\Software\Policies\Microsoft\Edge'
if (!(Test-Path $edge)) { New-Item -Path $edge -Force | Out-Null }
Set-ItemProperty $edge -Name 'BackgroundModeEnabled' -Value 0 -Type DWord
ipconfig /flushdns | Out-Null
Write-Host "Edge background: Disabled | DNS: Flushed"
```

### W14: Windows Update status
```powershell
$updateSession = New-Object -ComObject Microsoft.Update.Session -ErrorAction SilentlyContinue
if ($updateSession) {
    $searcher = $updateSession.CreateUpdateSearcher()
    try {
        $result = $searcher.Search("IsInstalled=0 and Type='Software'")
        $count = $result.Updates.Count
        if ($count -gt 0) {
            Write-Host "Windows Updates: $count update(s) pending — run Windows Update"
        } else {
            Write-Host "Windows Updates: Up to date"
        }
    } catch {
        Write-Host "Windows Updates: Could not check (try manually)"
    }
}
```

### W15: Clean temp files
```powershell
$freed = 0
foreach ($path in @($env:TEMP, 'C:\Windows\Temp', "$env:LOCALAPPDATA\Temp")) {
    if (Test-Path $path) {
        Get-ChildItem $path -Recurse -Force -ErrorAction SilentlyContinue | ForEach-Object {
            try { $freed += $_.Length; Remove-Item $_.FullName -Force -Recurse -ErrorAction SilentlyContinue } catch {}
        }
    }
}
Write-Host "Temp files cleaned: ~$([math]::Round($freed/1MB,1)) MB freed"
```

### W16: GPU driver info
```powershell
Get-CimInstance Win32_VideoController | Select-Object Name, DriverVersion, DriverDate | ForEach-Object {
    Write-Host "GPU: $($_.Name) | Driver: $($_.DriverVersion) | Date: $($_.DriverDate)"
}
Write-Host "(Check GeForce Experience or AMD Software for latest driver updates)"
```

### W17: Final RAM report
```powershell
$os = Get-CimInstance Win32_OperatingSystem
$free = [math]::Round($os.FreePhysicalMemory / 1MB, 2)
$total = [math]::Round($os.TotalVisibleMemorySize / 1MB, 2)
Write-Host "AFTER — RAM free: $free GB / $total GB"
```

---

## MACOS PATH

Run all steps via Bash. Some steps need `sudo` — note these clearly and ask the user if needed.

### M0: System info + RAM baseline
```bash
# System model
system_profiler SPHardwareDataType | grep -E "Model Name|Model Identifier|Chip|Memory|Serial"

# RAM baseline
vm_stat | perl -ne '/Pages free:\s+(\d+)/ and $f=$1; /Pages active:\s+(\d+)/ and $a=$1;
  /Pages inactive:\s+(\d+)/ and $i=$1; /Pages wired down:\s+(\d+)/ and $w=$1;
  END { $ps=4096; printf "BEFORE — Free: %.2f GB | Used: %.2f GB\n",
  $f*$ps/1073741824, ($a+$i+$w)*$ps/1073741824 }'

# Memory pressure
memory_pressure 2>/dev/null | head -1 || true
```

### M1: Hardware diagnostics — RAM upgrade potential
```bash
arch=$(uname -m)
if [[ "$arch" == "arm64" ]]; then
    echo "Apple Silicon detected — RAM (Unified Memory) is soldered to the chip and NOT upgradeable."
    echo "Current unified memory:"
    system_profiler SPHardwareDataType | grep Memory
    echo "To get more RAM, you would need a new Mac."
else
    echo "Intel Mac — RAM may be upgradeable depending on model."
    system_profiler SPMemoryDataType | grep -E "Size|Speed|Type|Status|Upgradeable"
    # Check if upgradeable
    system_profiler SPMemoryDataType | grep -i "upgradeable" || echo "Check iFixit or Apple specs for your model's max RAM."
fi
```

### M2: Battery health — detailed diagnostics
```bash
echo "=== Battery Health Report ==="
system_profiler SPPowerDataType | grep -E "Cycle Count|Condition|Maximum Capacity|Full Charge|Design Capacity|State of Charge|Battery Installed|Charging"

# Parse condition
condition=$(system_profiler SPPowerDataType | grep "Condition" | awk '{print $NF}')
cycles=$(system_profiler SPPowerDataType | grep "Cycle Count" | awk '{print $NF}')
maxcap=$(system_profiler SPPowerDataType | grep "Maximum Capacity" | awk '{print $NF}' | tr -d '%')

echo ""
echo "=== Battery Assessment ==="
echo "Condition: $condition"
echo "Cycle count: $cycles"
if [ -n "$maxcap" ]; then
    echo "Remaining capacity: $maxcap% of original"
    if [ "$maxcap" -lt 40 ]; then
        echo "STATUS: BATTERY FAILING — laptop may shut down or not work unplugged. Replace immediately."
    elif [ "$maxcap" -lt 60 ]; then
        echo "STATUS: BATTERY DEGRADED — runtime is significantly shorter. Replace soon."
    elif [ "$maxcap" -lt 80 ]; then
        echo "STATUS: BATTERY WORN — noticeable drop in battery life. Plan for replacement."
    else
        echo "STATUS: BATTERY HEALTHY"
    fi
fi
if [ -n "$cycles" ] && [ "$cycles" -gt 1000 ]; then
    echo "NOTE: High cycle count ($cycles) — most batteries rated for 500-1000 cycles."
fi
if [[ "$condition" == *"Service"* ]] || [[ "$condition" == *"Replace"* ]]; then
    echo "ACTION NEEDED: macOS recommends battery service. Take to Apple Store or authorized repair."
fi

# Check if plugged in
pmset -g batt | grep -E "AC Power|Battery Power|charging|discharging"
```

### M3: Disk health and space
```bash
echo "=== Disk Health ==="
diskutil list
df -h | grep -v tmpfs

# SMART status
for disk in $(diskutil list | grep "^/dev/disk" | awk '{print $1}'); do
    smart=$(diskutil info $disk 2>/dev/null | grep "SMART Status")
    echo "$disk: $smart"
    if echo "$smart" | grep -qi "failing\|error\|bad"; then
        echo "  WARNING: SMART failure detected on $disk — back up immediately!"
    fi
done
```

### M4: Large file scanner (>500MB)
```bash
echo "=== Large Files (>500MB) ==="
find ~ -maxdepth 6 -type f -size +500M 2>/dev/null \
  -not -path "*/Library/Developer/CoreSimulator/*" \
  | while read f; do
      size=$(du -sh "$f" 2>/dev/null | awk '{print $1}')
      echo "  $size — $f"
    done | sort -rh | head -20
```

### M5: Kill background bloat processes
```bash
bloat_procs=("Microsoft Teams" "Discord" "Slack" "Dropbox" "OneDrive" "GoogleDriveFS" "EpicGamesLauncher" "Steam" "FigmaAgent" "Notion" "Spotify")
for proc in "${bloat_procs[@]}"; do
    if pgrep -x "$proc" > /dev/null 2>&1; then
        pkill -x "$proc" && echo "Killed: $proc"
    fi
done
```

### M6: Rosetta 2 process check (Apple Silicon only)
```bash
if [[ $(uname -m) == "arm64" ]]; then
    echo "=== Rosetta 2 (x86 translated) processes ==="
    echo "These apps run slower because they are Intel apps on Apple Silicon:"
    ps aux | while read line; do
        pid=$(echo $line | awk '{print $2}')
        arch_check=$(arch -x86_64 true 2>/dev/null && file /proc/$pid/exe 2>/dev/null || true)
        if file $(which $(echo $line | awk '{print $11}') 2>/dev/null) 2>/dev/null | grep -q "x86_64"; then
            echo "  x86 (Rosetta): $(echo $line | awk '{print $11}')"
        fi
    done
    # Simpler approach
    lsappinfo list 2>/dev/null | grep -A5 "x86" | grep -E "bundleid|name" | head -20 || \
    echo "(To check: Activity Monitor > Architecture column shows 'Intel' for Rosetta apps)"
fi
```

### M7: Flush DNS + network reset
```bash
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder
echo "DNS cache flushed"
```

### M8: Clear user and system caches
```bash
echo "=== Cache Cleanup ==="

# User caches
cache_before=$(du -sk ~/Library/Caches 2>/dev/null | awk '{print $1}')
find ~/Library/Caches -mindepth 1 -maxdepth 2 -exec rm -rf {} + 2>/dev/null
cache_after=$(du -sk ~/Library/Caches 2>/dev/null | awk '{print $1}')
freed=$(( (cache_before - cache_after) / 1024 ))
echo "User caches cleared: ~${freed} MB freed"

# System log cleanup
sudo rm -rf /private/var/log/asl/*.asl 2>/dev/null && echo "System logs cleared"

# Xcode DerivedData
if [ -d ~/Library/Developer/Xcode/DerivedData ]; then
    size=$(du -sh ~/Library/Developer/Xcode/DerivedData 2>/dev/null | awk '{print $1}')
    rm -rf ~/Library/Developer/Xcode/DerivedData
    echo "Xcode DerivedData cleared: $size freed"
fi

# iOS device backups (can be huge)
if [ -d ~/Library/Application\ Support/MobileSync/Backup ]; then
    size=$(du -sh ~/Library/Application\ Support/MobileSync/Backup 2>/dev/null | awk '{print $1}')
    echo "iOS backups found: $size at ~/Library/Application Support/MobileSync/Backup"
    echo "(Delete old backups in Finder > Window > Devices to free space)"
fi

# Mail attachments cache
if [ -d ~/Library/Mail ]; then
    size=$(du -sh ~/Library/Mail 2>/dev/null | awk '{print $1}')
    echo "Mail cache: $size — (manage in Mail > Mailbox > Erase Junk/Deleted)"
fi
```

### M9: Browser cache cleanup
```bash
echo "=== Browser Cache Cleanup ==="

# Chrome
chrome_cache=~/Library/Caches/Google/Chrome
if [ -d "$chrome_cache" ]; then
    size=$(du -sh "$chrome_cache" 2>/dev/null | awk '{print $1}')
    rm -rf "$chrome_cache"
    echo "Chrome cache cleared: $size"
fi

# Safari
safari_cache=~/Library/Caches/com.apple.Safari
if [ -d "$safari_cache" ]; then
    size=$(du -sh "$safari_cache" 2>/dev/null | awk '{print $1}')
    rm -rf "$safari_cache"
    echo "Safari cache cleared: $size"
fi

# Firefox
firefox_cache=~/Library/Caches/Firefox
if [ -d "$firefox_cache" ]; then
    size=$(du -sh "$firefox_cache" 2>/dev/null | awk '{print $1}')
    rm -rf "$firefox_cache"
    echo "Firefox cache cleared: $size"
fi

# Edge
edge_cache=~/Library/Caches/Microsoft\ Edge
if [ -d "$edge_cache" ]; then
    size=$(du -sh "$edge_cache" 2>/dev/null | awk '{print $1}')
    rm -rf "$edge_cache"
    echo "Edge cache cleared: $size"
fi
```

### M10: Developer tool cache cleanup
```bash
echo "=== Developer Cache Sizes ==="

# Homebrew cleanup
if command -v brew &>/dev/null; then
    brew_size=$(du -sh $(brew --cache) 2>/dev/null | awk '{print $1}')
    echo "Homebrew cache: $brew_size"
    brew cleanup --prune=all 2>/dev/null && echo "Homebrew: cleaned"
fi

# npm
if [ -d ~/.npm ]; then
    size=$(du -sh ~/.npm 2>/dev/null | awk '{print $1}')
    echo "npm cache: $size"
    npm cache clean --force 2>/dev/null && echo "npm cache: cleared"
fi

# pip
pip_cache=~/Library/Caches/pip
if [ -d "$pip_cache" ]; then
    size=$(du -sh "$pip_cache" 2>/dev/null | awk '{print $1}')
    rm -rf "$pip_cache"
    echo "pip cache cleared: $size"
fi

# Yarn
if [ -d ~/.yarn ]; then
    size=$(du -sh ~/.yarn 2>/dev/null | awk '{print $1}')
    echo "Yarn cache: $size"
    yarn cache clean 2>/dev/null && echo "Yarn cache: cleared"
fi

# CocoaPods
if [ -d ~/Library/Caches/CocoaPods ]; then
    size=$(du -sh ~/Library/Caches/CocoaPods 2>/dev/null | awk '{print $1}')
    rm -rf ~/Library/Caches/CocoaPods
    echo "CocoaPods cache cleared: $size"
fi
```

### M11: Docker cleanup (if installed)
```bash
if command -v docker &>/dev/null; then
    echo "=== Docker Disk Usage ==="
    docker system df 2>/dev/null
    docker container prune -f 2>/dev/null && echo "Docker: stopped containers removed"
    docker image prune -f 2>/dev/null && echo "Docker: dangling images removed"
else
    echo "Docker: not installed"
fi
```

### M12: Login items (list for user review)
```bash
echo "=== Login Items (review and disable unwanted ones) ==="
osascript -e 'tell application "System Events" to get the name of every login item' 2>/dev/null
echo "(Manage in: System Settings > General > Login Items)"
```

### M13: Power settings optimization
```bash
arch=$(uname -m)

# Disable Power Nap (wakes Mac unnecessarily in sleep)
sudo pmset -a powernap 0 && echo "Power Nap: Disabled"

# Disable wake on network access
sudo pmset -a womp 0 && echo "Wake on LAN: Disabled"

# Disk sleep after 10 min
sudo pmset -a disksleep 10 && echo "Disk sleep: 10 min"

if [[ "$arch" == "x86_64" ]]; then
    # Intel only: disable sudden motion sensor if SSD
    if system_profiler SPStorageDataType 2>/dev/null | grep -q "Solid State"; then
        sudo pmset -a sms 0 && echo "Sudden Motion Sensor: Disabled (not needed for SSD)"
    fi
fi

# Show current power settings
pmset -g | grep -E "powernap|womp|sleep|disksleep|lowpowermode"
```

### M14: Font cache + Trash
```bash
sudo atsutil databases -remove 2>/dev/null && echo "Font cache cleared"
osascript -e 'tell application "Finder" to empty trash' 2>/dev/null && echo "Trash emptied"
sudo rm -rf /private/tmp/* 2>/dev/null && echo "/tmp cleared"
```

### M15: Time Machine check
```bash
echo "=== Time Machine ==="
tmutil latestbackup 2>/dev/null || echo "No Time Machine backup found"
last_backup=$(tmutil latestbackup 2>/dev/null)
if [ -n "$last_backup" ]; then
    backup_date=$(echo "$last_backup" | grep -oE '[0-9]{4}-[0-9]{2}-[0-9]{2}')
    days_ago=$(( ( $(date +%s) - $(date -jf "%Y-%m-%d" "$backup_date" +%s 2>/dev/null || echo 0) ) / 86400 ))
    echo "Last backup: $backup_date ($days_ago days ago)"
    if [ "$days_ago" -gt 7 ]; then
        echo "WARNING: No backup in $days_ago days — connect your backup drive!"
    fi
fi
```

### M16: macOS updates check
```bash
echo "=== macOS Updates ==="
softwareupdate -l 2>/dev/null | grep -E "^\*|Title|Size" | head -20
```

### M17: Final memory report
```bash
vm_stat | perl -ne '/Pages free:\s+(\d+)/ and $f=$1; /Pages active:\s+(\d+)/ and $a=$1;
  /Pages inactive:\s+(\d+)/ and $i=$1; /Pages wired down:\s+(\d+)/ and $w=$1;
  END { $ps=4096; printf "AFTER — Free: %.2f GB | Used: %.2f GB\n",
  $f*$ps/1073741824, ($a+$i+$w)*$ps/1073741824 }'

# Apple Silicon thermal state
if [[ $(uname -m) == "arm64" ]]; then
    pmset -g thermlog 2>/dev/null | tail -5 || true
fi
```

---

## Save report to file

After all steps, save a summary report to the Desktop:

```
tune-report-YYYY-MM-DD.txt
```

Include: OS, model, RAM before/after, battery health, disk health, upgrade advice, what was cleaned and how much was freed.

---

## Output format

Present a clean summary to the user after all steps:

```
## Tune Complete — [Windows 11 | macOS Sonoma - Apple Silicon M2]

### Hardware Report
| Component | Details | Status |
|-----------|---------|--------|
| Model | [Manufacturer Model] | — |
| CPU | [CPU name] | — |
| RAM | [X GB installed / X GB max] | [Upgrade possible: +X GB available] or [Maxed out] |
| Storage | [SSD/HDD, size] | [Healthy / WARNING] |
| GPU | [GPU name, driver date] | [Up to date / Update recommended] |
| Battery | [X% health, X cycles] | [Healthy / Worn / Degraded / FAILING] |

### Battery Assessment
Always write this in plain human language, not just numbers. Include:
- Health % and what it means in real life ("your battery is essentially dead")
- Why this is happening to them right now ("this is why you need to keep it plugged in")
- Urgency level: **Replace Now** / **Replace Soon** / **Monitor** / **Healthy**
- Specific replacement battery model number for their exact laptop (look it up)
- Where to buy and estimated cost (local equivalent e.g. Shopee/Lazada for PH users)
- Difficulty of replacement (easy/moderate/hard, DIY or shop)

Example for a bad battery:
> "Your battery health is at **9.7%** — it is essentially dead. The original capacity was 42,157 mWh
> and it now only holds about 4,077 mWh. This is why your laptop shuts off immediately when unplugged
> or needs to stay connected to power at all times. Your cycle count is only 237, which is low —
> the battery degraded from heat or being left at 0%/100% for long periods, not from normal use.
>
> **Action: Replace Now.**
> Battery model: **C21N1807** (compatible with ASUS VivoBook X430FN/S430FN)
> Cost: approximately ₱800–₱1,500 on Shopee/Lazada
> Difficulty: Easy — remove back panel (8 screws), disconnect old battery, plug in new one."

Example for a healthy battery:
> "Your battery health is at **91%** with only 143 cycles. It's in great condition and should
> last another 1–2 years of normal use before needing attention. No action needed."

### RAM Upgrade Advice
Always verify against real manufacturer specs — do not rely solely on WMI `MaxCapacity` which can be inaccurate.
Write in plain English:
- How much RAM is installed, in which slots
- Whether any RAM is soldered (cannot be removed)
- True maximum RAM for this specific model (look it up if uncertain)
- Exact upgrade options with stick sizes and estimated cost
- Whether all slots are already full (must replace vs can add)

Example (one soldered + one slot):
> "Your laptop has 4 GB soldered to the motherboard (permanent, cannot be removed) plus one
> SO-DIMM slot currently holding 8 GB. The maximum for this slot is 8 GB, meaning you are already
> at the highest RAM this model supports (12 GB total). No upgrade is possible."

Example (upgradeable):
> "You have 8 GB installed (1 stick in slot A, slot B is empty). This model supports up to 32 GB.
> You can add a second 16 GB DDR4 SO-DIMM stick to reach 24 GB — cost is around ₱1,200–₱1,800."

### Cleanup Summary
| Action | Result |
|--------|--------|
| Background processes killed | [list] |
| Startup programs disabled | [list] |
| Services disabled | [list] |
| Browser caches | ~X MB freed |
| Dev tool caches | ~X MB freed |
| Temp/system files | ~X MB freed |
| Docker | [pruned / not installed] |
| DNS cache | Flushed |
| Power settings | [High Performance / Power Nap off] |
| Pending OS updates | [X updates / Up to date] |
| Time Machine | [Last backup X days ago / WARNING] |

**RAM: X.X GB free → X.X GB free (of X.X GB total)**
**Total disk space freed: ~X GB**

> Report saved to Desktop/tune-report-[date].txt
> Restart recommended to fully apply all changes.
```

**Battery section is critical** — if health is below 60%, explain it in plain human terms.
Example: "Your battery is failing. It holds only 35% of its original charge. This is why your laptop
dies quickly or needs to stay plugged in all the time. A replacement battery is recommended."

Always give actionable next steps, not just numbers.
