# PID DC Motor STM32F401

Project nay dieu khien motor DC co encoder bang STM32F401RCTx/STM32F401CCU6. Chuong trinh duoc viet theo huong cau hinh thanh ghi truc tiep cho cac ngoai vi chinh, su dung PID de dieu khien toc do va vi tri, dong thoi co UART de test/tune va LCD1602 I2C de hien thi trang thai.

## Cac noi dung da lam

- Cau hinh clock he thong 84 MHz tu HSI + PLL.
- Tao PWM 20 kHz tren TIM1_CH1 de dieu khien driver motor.
- Doc encoder A/B bang TIM2 encoder mode.
- Tao chu ky dieu khien 10 ms bang ngat TIM3.
- Xay dung PID controller rieng cho toc do va vi tri.
- Them anti-windup bang gioi han thanh phan tich phan cua PID.
- Them feed-forward PWM theo setpoint RPM de motor vuot qua vung chet tot hon.
- Loc toc do RPM tu encoder de giam nhay so do.
- Them ramp setpoint toc do de motor tang/giam mem hon.
- Them cac lenh UART de test motor, dat toc do, dat goc, tune PID va xem status.
- Them hien thi LCD1602 qua I2C1/PCF8574.
- Them module bao ve loi: sai so toc do lon, qua toc, ket motor.
- Them LED bao loi voi mau nhay khac nhau theo tung nhom loi.

## Cau truc thu muc

```text
Core/
  Inc/                 Header cua cac module ung dung
  Src/                 Ma nguon chinh cua project
  Startup/             Startup file STM32F401

Drivers/
  CMSIS/               Thu vien CMSIS
  STM32F4xx_HAL_Driver/ Thanh phan HAL/CMSIS do CubeMX sinh ra

Debug/
  makefile             Makefile build Debug

Simulation/
  Thu muc danh cho file mo phong neu can them sau
```

## Module chinh

- `Core/Src/main.c`: khoi tao clock, GPIO, TIM1 PWM, TIM2 encoder, TIM3 timer, USART1, I2C1, xu ly command va vong dieu khien.
- `Core/Src/pid_controller.c`: PID voi Kp/Ki/Kd, gioi han output va gioi han integrator.
- `Core/Src/motor_control.c`: dieu khien chieu quay bang IN1/IN2 va duty PWM.
- `Core/Src/encoder.c`: doc count encoder va doi sang goc do.
- `Core/Src/protection.c`: phat hien speed error, overspeed va stall.
- `Core/Src/fault_led.c`: bao loi bang LED.
- `Core/Src/lcd1602.c`: driver LCD1602 qua I2C PCF8574.

## Ket noi phan cung

| Chuc nang | Chan STM32 | Ghi chu |
| --- | --- | --- |
| PWM motor | PA8 / TIM1_CH1 | Dua vao chan PWM/EN cua driver motor |
| Driver IN1 | PB0 | Dieu khien chieu quay |
| Driver IN2 | PB1 | Dieu khien chieu quay |
| Encoder A | PA0 / TIM2_CH1 | Nen cap encoder bang 3.3V |
| Encoder B | PA1 / TIM2_CH2 | Nen cap encoder bang 3.3V |
| UART TX | PA9 / USART1_TX | 115200 baud |
| UART RX | PA10 / USART1_RX | 115200 baud |
| LCD SCL | PB6 / I2C1_SCL | LCD1602 qua PCF8574 |
| LCD SDA | PB7 / I2C1_SDA | Dia chi mac dinh 0x27 |
| LED loi | PB12 | Bao trang thai fault |

Luu y: motor 12V phai di qua driver cau H/L298/TB6612/BTS7960 hoac mach driver phu hop. Khong noi motor truc tiep vao STM32. GND cua nguon motor, driver va STM32 phai noi chung.

## Lenh UART

Thiet lap terminal 115200 baud, 8N1. Co the gui lenh co hoac khong co ky tu xuong dong; firmware se tu xu ly sau khi UART im lang khoang 300 ms.

| Lenh | Chuc nang | Vi du |
| --- | --- | --- |
| `P <percent>` | Test PWM truc tiep, bo qua PID | `P 30`, `P -30`, `P 0` |
| `S <rpm>` | Chay PID toc do | `S 80` |
| `A <degree>` | Chay dieu khien vi tri theo goc truc ra | `A 360` |
| `K <kp> <ki> <kd>` | Doi tham so PID toc do | `K 6 4 0.1` |
| `STATUS` | In trang thai hien tai qua UART | `STATUS` |
| `RST` | Reset encoder va xoa loi | `RST` |
| `STOP` | Dung motor | `STOP` |

Dong `STATUS` in ra cac gia tri nhu mode, setpoint, RPM do duoc, position count, PWM, fault flags, uptime, rise time, settling time, overshoot va reset flags.

## Thong so hien tai

- Clock he thong: 84 MHz.
- PWM motor: 20 kHz.
- Chu ky dieu khien PID: 10 ms.
- Chu ky do toc do encoder: 50 ms.
- Encoder counts per revolution: 880 count/vong truc ra.
- Toc do gioi han motor: 250 rpm.
- Ramp toc do: 100 rpm/s.
- LCD update: 100 ms.
- UART telemetry tu dong dang tat, chi in khi gui `STATUS`.

## Bao ve va ma loi

| Fault flag | Gia tri | Y nghia |
| --- | --- | --- |
| `PROTECT_FAULT_SPEED_ERROR` | `0x00000001` | Sai so toc do lon lien tuc |
| `PROTECT_FAULT_OVERSPEED` | `0x00000002` | Toc do vuot nguong |
| `PROTECT_FAULT_STALL` | `0x00000004` | PWM lon nhung motor gan nhu khong quay |

Khi co fault, firmware chuyen ve STOP va tat PWM. Gui `RST` de xoa fault sau khi da kiem tra nguyen nhan.

## Build va nap chuong trinh

Project duoc tao theo kieu STM32CubeIDE. Co the build bang CubeIDE hoac makefile trong `Debug` neu may da co toolchain `arm-none-eabi`.

```sh
cd Debug
make all
```

## Quy trinh test de xuat

1. Gui `P 20` hoac `P 30` de kiem tra driver va chieu quay motor.
2. Neu motor quay nguoc voi mong muon, dao IN1/IN2 hoac doi chieu encoder/logic.
3. Gui `RST`, quay truc ra dung 1 vong bang tay, gui `STATUS` de kiem tra `pos`. Gia tri nay can gan voi `ENCODER_COUNTS_PER_REV`.
4. Gui `S 50`, `S 80`, `S 100` de test PID toc do.
5. Dung `K <kp> <ki> <kd>` de tune PID neu RPM dao dong hoac len cham.
6. Gui `A 360` de test dieu khien vi tri 1 vong truc ra.

## Luu y con can theo doi

- Can tune lai Kp/Ki/Kd tren motor that tuy tai, nguon va driver.
- Neu LCD khong hien, kiem tra dia chi PCF8574 `0x27`/`0x3F` va dien tro keo len I2C.
- Neu RPM nhay manh, can kiem tra nhieu encoder, GND chung va gia tri counts/vong.
- Neu bao stall khi test PWM thap, can tang duty test hoac dieu chinh nguong stall.
