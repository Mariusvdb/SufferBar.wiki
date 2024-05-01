### From Mobile to Controller 
* Server/Service
  * SERVICE_UUID: "d7204ebc-4bc5-4a6a-a7e5-7a86f998b7a9"

* Notify & Read
  * CHARACTERISTIC_UUID: "59da6d93-99c4-48c0-8a6e-d02dfe235787"
  * Transmits HRM Data (notify)
  * Read response of Settings data

* Write
  * WRITE_CHARACTERISTIC_UUID "9be42785-94ae-4c1b-aa02-cd87c1c647c8"
  * updates settings

### From Controller to HRM (get BLE HRM)
* HRM is BLE Server (Standard 
  * The remote service we wish to connect to.
    * BLEUUID serviceUUID("0000180d-0000-1000-8000-00805f9b34fb");

  * The characteristic of the remote service we are interested in.
    * BLEUUID charUUID(BLEUUID((uint16_t)0x2A37));
      0x2A37


