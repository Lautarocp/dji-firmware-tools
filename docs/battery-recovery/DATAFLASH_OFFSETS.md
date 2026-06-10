# DJI Battery DataFlash Offsets

Source: DJI Battery Killer v0.5b2 configuration analysis

## Capacity Parameters (Qmax)

```
0x4306: Qmax Cell 1 (U2) - mAh
0x4308: Qmax Cell 2 (U2) - mAh
0x430A: Qmax Cell 3 (U2) - mAh
0x430C: Qmax Cell 4 (U2) - mAh
0x430E: Qmax Pack Total (U2) - mAh

Default: 2375 mAh per cell
```

## Design Parameters

```
0x4726: Design Capacity mAh (I2)
0x4728: Design Capacity cWh (I2)
0x472A: Design Voltage (I2) - mV

For DJI Spark:
  - Capacity: 5920 mAh (1480*4)
  - Voltage: 11400 mV
```

## Cell Voltage at End-of-Charge

```
0x4313: Cell 1 EOC Voltage (I2) - mV
0x4315: Cell 2 EOC Voltage (I2) - mV
0x4317: Cell 3 EOC Voltage (I2) - mV
0x4319: Cell 4 EOC Voltage (I2) - mV

Typical: 4200 mV (4.2V per cell)
```

## Lifetime Data

```
0x4380: Cell 1 Max Voltage (I2)
0x4382: Cell 2 Max Voltage (I2)
0x4384: Cell 3 Max Voltage (I2)
0x4386: Cell 4 Max Voltage (I2)

0x4388: Cell 1 Min Voltage (I2)
0x438A: Cell 2 Min Voltage (I2)
0x438C: Cell 3 Min Voltage (I2)
0x438E: Cell 4 Min Voltage (I2)

0x4390: Max Delta Cell Voltage (I2)
```

## Cycle Count

```
0x4340: Cycle Count (U2)
0x4310: Qmax Cycle Count (U2)
0x432C: Cycle Count Percentage (U1) - %
```

## Protections

```
CUV (Cell Under Voltage):
  0x4764: Threshold (I2) - mV
  0x4766: Delay (U1) - seconds
  0x4767: Recovery (I2) - mV

COV (Cell Over Voltage):
  0x4769: Threshold Low Temp (I2) - mV
  0x476B: Threshold Std Temp (I2) - mV
  0x476D: Threshold High Temp (I2) - mV
```

## Notes

- **Data Type:** U1=uint8, U2=uint16, I2=int16, I4=int32
- **Endianness:** Little-endian (standard Intel format)
- **Access:** Requires CP2112 adapter or DataFlash unlock sequence
- **Protection:** DataFlash writes protected even in Unsealed mode without CP2112

