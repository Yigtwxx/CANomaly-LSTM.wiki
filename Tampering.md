Manipulation or alteration of data within CAN frames.

Examples:

Modifying payload bytes (b0–b7)

Changing DLC values

Altering sensor readings (speed, RPM, temperature)

Impact:

Incorrect sensor data leads to unsafe decisions

Blind spots in ADAS or BMS logic

Detection relevance:
Payload-level tampering introduces abnormal byte distributions which increase LSTM reconstruction error.