# forex-trading-journey
keep screen-on code
Add-Type @'
using System;
using System.Runtime.InteropServices;

public class KeepAwake {
    [StructLayout(LayoutKind.Sequential)]
    public struct POINT { public int X; public int Y; }

    [DllImport("kernel32.dll")]
    public static extern uint SetThreadExecutionState(uint esFlags);

    [DllImport("user32.dll")]
    public static extern void mouse_event(uint flags, int dx, int dy, int data, UIntPtr extra);

    [DllImport("user32.dll")]
    public static extern bool GetCursorPos(out POINT p);

    [DllImport("user32.dll")]
    public static extern bool SetCursorPos(int x, int y);
}
'@

$ES_CONTINUOUS = [uint32]2147483648   # 0x80000000
$KEEP_ON       = [uint32]2147483651   # continuous + system + display

$steps = 10   # scrolls down before going back up

function Move-Shape {
    $p = New-Object KeepAwake+POINT
    [KeepAwake]::GetCursorPos([ref]$p) | Out-Null
    $sx = $p.X
    $sy = $p.Y

    $r     = Get-Random -Minimum 30 -Maximum 90
    $rot   = (Get-Random -Minimum 0 -Maximum 628) / 100.0
    $n     = Get-Random -Minimum 40 -Maximum 80
    $shape = Get-Random -Minimum 0 -Maximum 4

    for ($k = 1; $k -le $n; $k++) {
        $t = $k / $n
        $a = 2 * [Math]::PI * $t

        switch ($shape) {
            0 { $x = $r * [Math]::Sin($a)
                $y = $r * (1 - [Math]::Cos($a)) }                       # circle
            1 { $x = $r * [Math]::Sin($a)
                $y = $r * [Math]::Sin($a) * [Math]::Cos($a) }           # figure-eight
            2 { $x = 2 * $r * [Math]::Sin([Math]::PI * $t)
                $y = ($r / 3) * [Math]::Sin(3 * $a) }                   # wavy out-and-back
            3 { $x = $r * [Math]::Sin($a) + ($r / 2) * [Math]::Sin(3 * $a)
                $y = $r * (1 - [Math]::Cos(2 * $a)) / 2 }               # looping curve
        }

        $rx = $x * [Math]::Cos($rot) - $y * [Math]::Sin($rot)
        $ry = $x * [Math]::Sin($rot) + $y * [Math]::Cos($rot)

        [KeepAwake]::SetCursorPos($sx + [int]$rx, $sy + [int]$ry) | Out-Null
        Start-Sleep -Milliseconds (Get-Random -Minimum 8 -Maximum 25)
    }
    [KeepAwake]::SetCursorPos($sx, $sy) | Out-Null
}

try {
    [KeepAwake]::SetThreadExecutionState($KEEP_ON) | Out-Null
    Write-Host "Screen stays awake, cursor moves and page scrolls. Press CTRL + C to stop."

    while ($true) {
        $scrolled = @()

        for ($i = 0; $i -lt $steps; $i++) {
            Start-Sleep -Seconds (Get-Random -Minimum 6 -Maximum 11)
            Move-Shape
            $amt = Get-Random -Minimum 240 -Maximum 480
            $scrolled += $amt
            [KeepAwake]::mouse_event(0x0800, 0, 0, -$amt, [UIntPtr]::Zero)
        }

        Start-Sleep -Seconds (Get-Random -Minimum 6 -Maximum 11)

        # scroll back up by the same total
        for ($i = $scrolled.Count - 1; $i -ge 0; $i--) {
            [KeepAwake]::mouse_event(0x0800, 0, 0, $scrolled[$i], [UIntPtr]::Zero)
            Start-Sleep -Milliseconds (Get-Random -Minimum 80 -Maximum 200)
        }
    }
}
finally {
    [KeepAwake]::SetThreadExecutionState($ES_CONTINUOUS) | Out-Null
}
