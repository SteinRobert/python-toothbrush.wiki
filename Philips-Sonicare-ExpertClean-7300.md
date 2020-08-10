## General Insights

First toothbrush to be reverse engineered for this project.

## Bluetooth Handles / UUIDs

### General

| Name              | Handle   | UUID                                   | Type | Values |
|-------------------|----------|----------------------------------------|------|--------|
| System Battery    | `0x003D` | `00002a19-0000-1000-8000-00805f9b34fb`
| Manufacturer Name | `0x0042` | `00002a29-0000-1000-8000-00805f9b34fb`
| Model Number      | `0x0044` | `00002a24-0000-1000-8000-00805f9b34fb`
| Serial Number     | `0x0046` | `00002a25-0000-1000-8000-00805f9b34fb`
| Hardware Revision | `0x0048` | `00002a27-0000-1000-8000-00805f9b34fb`
| Firmware Revision | `0x004A` | `00002a26-0000-1000-8000-00805f9b34fb`
| Software Revision | `0x004C` | `00002a28-0000-1000-8000-00805f9b34fb`
| System ID         | `0x004E` | `00002a23-0000-1000-8000-00805f9b34fb`


### Device specific

String FIRMWARE_REVISION_CHARACTERISTIC_UUID = (10790);        // Handle: 4A
String HARDWARE_REVISION_CHARACTERISTIC_UUID = (10791);		   // Handle: 48
String MANUFACTURER_NAME_CHARACTERISTIC_UUID = (10793);        // Handle: 42
String MODEL_NUMBER_CHARACTERISTIC_UUID = (10788);			   // Handle: 44
String SERIAL_NUMBER_CHARACTERISTIC_UUID = (10789);			   // Handle: 46
String SOFTWARE_REVISION_CHARACTERISTIC_UUID = (10792); 	   // Handle: 4C
String SYSTEM_ID_CHARACTERISTIC_UUID = (10787);				   // Handle: 4E
UUID SYSTEM_BATTERY_LEVEL_CHARACTERISTIC_UUID = (10777));	   // Handle: 3D


## Special Remarks