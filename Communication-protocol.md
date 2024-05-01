### From Mobile to Controller 
* Server/Service
  * SERVICE_UUID        "d96c6f55-a979-4f3c-9e29-af1d0def2750"

* Notify & Read
  * CHARACTERISTIC_UUID "7ecc1900-6664-488f-bab1-5abc78e5ff09"
  * Transmits HRM Data (notify)
  * Read response of Settings data

* Write
  * WRITE_CHARACTERISTIC_UUID "45c00f8e-e43e-4e6d-aba1-a5fe2e4e6822"
  * updates settings

### From Controller to HRM (get BLE HRM)
* HRM is BLE Server (Standard 
  * The remote service we wish to connect to.
    * BLEUUID serviceUUID("0000180d-0000-1000-8000-00805f9b34fb");

  * The characteristic of the remote service we are interested in.
    * BLEUUID charUUID(BLEUUID((uint16_t)0x2A37));
      0x2A37


