# DJI Battery SMBus Commands

## Sealing Commands

```bash
# Unseal (enable write access)
python3 comm_sbs_bqctrl.py -a 0x0b sealing Unseal --i32key 0xCCDF7EE0

# Full Access (unlimited writes - requires correct key)
python3 comm_sbs_bqctrl.py -a 0x0b sealing FullAccess --i32key <KEY>

# Seal (return to locked state)
python3 comm_sbs_bqctrl.py -a 0x0b sealing Seal
```

## Reset Commands

```bash
# Permanent Failure flag toggle
python3 comm_sbs_bqctrl.py -a 0x0b trigger ManufacturerAccess.PermanentFailure

# Clear permanent failure data
python3 comm_sbs_bqctrl.py -a 0x0b trigger ManufacturerAccess.PermanentFailDataReset

# Device reset (clears all temporary flags)
python3 comm_sbs_bqctrl.py -a 0x0b trigger ManufacturerAccess.DeviceReset

# Lifetime data reset
python3 comm_sbs_bqctrl.py -a 0x0b trigger ManufacturerAccess.LifetimeDataReset
```

## Calibration Commands

```bash
# Fuel gauge recalibration (Impedance Track)
python3 comm_sbs_bqctrl.py -a 0x0b trigger ManufacturerAccess.Gauging

# Calibration mode
python3 comm_sbs_bqctrl.py -a 0x0b trigger ManufacturerAccess.CalibrationMode

# ADC/CC calibration output
python3 comm_sbs_bqctrl.py -a 0x0b trigger ManufacturerAccess.OutputCCnADC
```

## Read Commands

```bash
# Cell voltages
python3 comm_sbs_bqctrl.py -a 0x0b read Cell0Voltage
python3 comm_sbs_bqctrl.py -a 0x0b read Cell1Voltage
python3 comm_sbs_bqctrl.py -a 0x0b read Cell2Voltage
python3 comm_sbs_bqctrl.py -a 0x0b read Cell3Voltage

# Capacity information
python3 comm_sbs_bqctrl.py -a 0x0b read RemainingCapacity
python3 comm_sbs_bqctrl.py -a 0x0b read FullChargeCapacity
python3 comm_sbs_bqctrl.py -a 0x0b read DesignCapacity

# State of charge
python3 comm_sbs_bqctrl.py -a 0x0b read RelativeStateOfCharge
python3 comm_sbs_bqctrl.py -a 0x0b read AbsoluteStateOfCharge

# Monitor commands (group reads)
python3 comm_sbs_bqctrl.py -a 0x0b monitor DeviceInfo
python3 comm_sbs_bqctrl.py -a 0x0b monitor UsageInfo
python3 comm_sbs_bqctrl.py -a 0x0b monitor ComputedInfo
python3 comm_sbs_bqctrl.py -a 0x0b monitor StatusBits
python3 comm_sbs_bqctrl.py -a 0x0b monitor BQStatusBits
```

## Supported Models

From Killer.ini analysis:
- BQ9003_MM1 (Mavic 2)
- BQ9003_MM2 (Mavic 2)
- BQ9003_MA1 (Mavic Air)
- BQ9003_MP2 (Mavic Pro)
- MA1_live
- MAir1_max
- Mini2_3500_max

