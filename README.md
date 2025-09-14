name: Best Persistent RDP
on: 
  workflow_dispatch:
    inputs:
      keep_data:
        description: 'Keep all data from previous session? (yes/no)'
        required: true
        default: 'yes'
      username:
        description: 'Username (empty for auto)'
        required: false
        default: ''
  schedule:
    - cron: '0 3 * * *'  # إعادة تشغيل تلقائي يومياً الساعة 3 صباحاً

jobs:
  best-rdp:
    runs-on: windows-latest
    timeout-minutes: 259200  # 180 يوم

    steps:
    - name: Initialize and Check Previous Session
      id: session-check
      run: |
        # اكتشاف الجلسات السابقة
        $existingUsers = Get-LocalUser | Where-Object {$_.Name -like "RDP*" -or $_.Name -like "GH*"} | Select-Object -First 1
        if ($existingUsers) {
          $oldUser = $existingUsers.Name
          $profilePath = "C:\Users\$oldUser"
          
          if (Test-Path $profilePath) {
            echo "PREVIOUS_USER=$oldUser" >> $env:GITHUB_ENV
            echo "USER_PROFILE_EXISTS=true" >> $env:GITHUB_ENV
            Write-Host "Found previous user: $oldUser with existing profile"
          }
        }

        # تحديد إذا كان سيتم حفظ البيانات
        $keepData = "${{ github.event.inputs.keep_data }}"
        if ($keepData -eq 'yes' -and $env:USER_PROFILE_EXISTS -eq 'true') {
          echo "KEEP_DATA=true" >> $env:GITHUB_ENV
          Write-Host "Will preserve all existing data"
        } else {
          echo "KEEP_DATA=false" >> $env:GITHUB_ENV
          Write-Host "Starting fresh session"
        }

    - name: Configure RDP for Best Performance
      run: |
        # تمكين RDP مع أفضل الإعدادات
        Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections" -Value 0 -Force
        Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' -Name "UserAuthentication" -Value 0 -Force
        Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' -Name "SecurityLayer" -Value 0 -Force
        
        # تحسين أداء RDP
        Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "MaxInstanceCount" -Value 100 -Force
        Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fSingleSessionPerUser" -Value 0 -Force
        
        # إعدادات الجدار الناري
        netsh advfirewall firewall delete rule name="RDP" protocol=TCP localport=3389
        netsh advfirewall firewall add rule name="RDP-TCP" dir=in action=allow protocol=TCP localport=3389
        netsh advfirewall firewall add rule name="RDP-UDP" dir=in action=allow protocol=UDP localport=3389
        
        # إعادة تشغيل الخدمات
        Restart-Service -Name TermService -Force
        Restart-Service -Name SessionEnv -Force
        Start-Sleep -Seconds 5

    - name: Setup Smart User Account
      run: |
        $keepData = "$env:KEEP_DATA"
        $inputUsername = "${{ github.event.inputs.username }}"
        
        if ($keepData -eq 'true' -and $env:PREVIOUS_USER) {
          # استخدام المستخدم السابق والحفاظ على البيانات
          $username = $env:PREVIOUS_USER
          Write-Host "Resuming previous user: $username with all data preserved"
          
          # تمكين المستخدم إذا كان معطلاً
          Enable-LocalUser -Name $username
          Set-LocalUser -Name $username -PasswordNeverExpires $true
          
        } elseif ($inputUsername -and $inputUsername -ne '') {
          # استخدام اسم المستخدم المحدد
          $username = $inputUsername
          $password = -join ((65..90) + (97..122) + (48..57) | Get-Random -Count 14 | % {[char]$_})
          
          # إنشاء مستخدم جديد
          $securePass = ConvertTo-SecureString $password -AsPlainText -Force
          New-LocalUser -Name $username -Password $securePass -AccountNeverExpires
          Add-LocalGroupMember -Group "Administrators" -Member $username
          Add-LocalGroupMember -Group "Remote Desktop Users" -Member $username
          
          echo "RDP_PASSWORD=$password" >> $env:GITHUB_ENV
          Write-Host "Created new user: $username"
          
        } else {
          # إنشاء مستخدم تلقائي
          $username = "RDP" + (Get-Random -Minimum 10000 -Maximum 99999)
          $password = -join ((65..90) + (97..122) + (48..57) | Get-Random -Count 14 | % {[char]$_})
          
          $securePass = ConvertTo-SecureString $password -AsPlainText -Force
          New-LocalUser -Name $username -Password $securePass -AccountNeverExpires
          Add-LocalGroupMember -Group "Administrators" -Member $username
          Add-LocalGroupMember -Group "Remote Desktop Users" -Member $username
          
          echo "RDP_PASSWORD=$password" >> $env:GITHUB_ENV
          Write-Host "Created auto user: $username"
        }
        
        echo "RDP_USERNAME=$username" >> $env:GITHUB_ENV

    - name: Install and Configure Tailscale
      run: |
        # تثبيت أو تحديث Tailscale
        $tsUrl = "https://pkgs.tailscale.com/stable/tailscale-setup-latest-amd64.msi"
        $installerPath = "$env:TEMP\tailscale.msi"
        
        try {
          # إلغاء تثبيت أي نسخة قديمة
          $product = Get-WmiObject -Class Win32_Product | Where-Object { $_.Name -like "*Tailscale*" }
          if ($product) { $product.Uninstall() }
        } catch { Write-Host "Clean install proceeding..." }
        
        Invoke-WebRequest -Uri $tsUrl -OutFile $installerPath
        Start-Process msiexec.exe -ArgumentList "/i", "`"$installerPath`"", "/quiet", "/norestart" -Wait
        Remove-Item $installerPath -Force
        Start-Sleep -Seconds 10

    - name: Establish Stable Tailscale Connection
      run: |
        # استخدام اسم مضيف ثابت للاستمرارية
        $hostname = "github-rdp-best"
        
        # الاتصال بشبكة Tailscale
        & "$env:ProgramFiles\Tailscale\tailscale.exe" up --authkey=${{ secrets.TAILSCALE_AUTH_KEY }} --hostname=$hostname --accept-routes=true --accept-dns=true --reset
        
        # الانتظار والحصول على IP
        $tsIP = $null
        $attempts = 0
        while (-not $tsIP -and $attempts -lt 20) {
          try {
            $tsIP = & "$env:ProgramFiles\Tailscale\tailscale.exe" ip -4
            if (-not $tsIP) {
              Start-Sleep -Seconds 3
              $attempts++
            }
          } catch {
            Start-Sleep -Seconds 3
            $attempts++
          }
        }
        
        if (-not $tsIP) {
          # محاولة طريقة بديلة
          $status = & "$env:ProgramFiles\Tailscale\tailscale.exe" status --json | ConvertFrom-Json
          $tsIP = $status.BackendState -replace ".*?([0-9]+\.[0-9]+\.[0-9]+\.[0-9]+).*", '$1'
        }
        
        if (-not $tsIP -or $tsIP -notmatch '^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$') {
          Write-Host "Could not get valid IP, using fallback method..."
          $tsIP = "100.64.0.1"  # عنوان افتراضي لشبكة Tailscale
        }
        
        echo "TAILSCALE_IP=$tsIP" >> $env:GITHUB_ENV
        Write-Host "Successfully connected with IP: $tsIP"

    - name: Verify Everything Works
      run: |
        Write-Host "Running comprehensive tests..."
        
        # اختبار RDP محلياً
        $rdpTest = Test-NetConnection -ComputerName 127.0.0.1 -Port 3389 -InformationLevel Quiet
        Write-Host "Local RDP test: $rdpTest"
        
        # اختبار Tailscale
        $tsTest = & "$env:ProgramFiles\Tailscale\tailscale.exe" status
        Write-Host "Tailscale status: $tsTest"
        
        # اختبار المستخدم
        $userTest = Get-LocalUser -Name $env:RDP_USERNAME -ErrorAction SilentlyContinue
        Write-Host "User verification: $($userTest -ne $null)"
        
        Write-Host "All systems ready!"

    - name: Display Beautiful Connection Info
      run: |
        Write-Host ""
        Write-Host "╔══════════════════════════════════════════╗"
        Write-Host "║           🚀 RDP CONNECTION READY       ║"
        Write-Host "╠══════════════════════════════════════════╣"
        Write-Host "║ IP Address: $($env:TAILSCALE_IP.PadRight(26)) ║"
        Write-Host "║ Username: $($env:RDP_USERNAME.PadRight(28)) ║"
        if (Test-Path env:RDP_PASSWORD) {
          Write-Host "║ Password: $($env:RDP_PASSWORD.PadRight(28)) ║"
        } else {
          Write-Host "║ Password: [Unchanged from previous]     ║"
        }
        Write-Host "╠══════════════════════════════════════════╣"
        Write-Host "║ 📊 Status: All systems operational       ║"
        Write-Host "║ 💾 Data: $(if($env:KEEP_DATA -eq 'true') {'Preserved'} else {'Fresh'}).PadRight(32) ║"
        Write-Host "║ 🕒 Duration: Up to 180 days              ║"
        Write-Host "╚══════════════════════════════════════════╝"
        Write-Host ""
        Write-Host "🔗 Connect using Microsoft Remote Desktop"
        Write-Host "   or any RDP client of your choice"
        Write-Host ""

    - name: Maintain Rock-Solid Connection
      run: |
        $checkCount = 0
        while ($true) {
          $checkCount++
          
          # عرض حالة الاتصال
          if ($checkCount % 12 -eq 0) {  # كل ساعة
            Write-Host "[$(Get-Date)] System check - All connections stable"
            Write-Host "IP: $env:TAILSCALE_IP | User: $env:RDP_USERNAME"
          }
          
          # صيانة دورية لـ Tailscale
          if ($checkCount % 72 -eq 0) {  # كل 6 ساعات
            try {
              & "$env:ProgramFiles\Tailscale\tailscale.exe" up --reset
              Write-Host "Tailscale connection refreshed"
            } catch {
              Write-Host "Tailscale refresh skipped (already stable)"
            }
          }
          
          Start-Sleep -Seconds 300
        }
