# MERGENIYE-AUV-ALACAKART

Arduino / ALACAKART control firmware for the MERGENIYE AUV project (2025 season, archived). Includes depth sensing, acceleration output, PID control, and thruster drive modules.

## Files

- `TG-HKU-AUV.ino` — Main control sketch
- `setup_Ayarla.ino` — Initialization and startup setup
- `derinlik_Ayarla.ino` — Depth sensor reading
- `ivme_Goster.ino` — Acceleration data output
- `pid_Ayarla.ino`, `pid_Guncelle.ino` — PID control functions
- `motor_Ayarla.ino` — Thruster motor control
- `veri_Isleme.ino` — Serial data parsing
- `ekranda_Goster.ino` — Status and telemetry display
