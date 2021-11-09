BLESyncConnection uses BLEConnection to perform synchronization. Let's try to synchronize the actual connection, reading of Characteristic, and disconnection.

First, let's connect.

    BluetoothDevice target = BluetoothAdapter.getDefaultAdapter().getRemoteDevice("your device");
    BLESyncConnection bleSyncConnection = new BLESyncConnection(this, target);

    BLESyncConnection.BLEResult bleResult = bleSyncConnection.connect(ConnectTask.TIMEOUT_MILLIS
            , ConnectTask.TIMEOUT_MILLIS
            , null
            , false);

The first argument of BLESyncConnection.connect() is the time until the task times out, similar to the timeout argument of BLEConnection.connect(). The second argument is the maximum time that BLESyncConnection.connect() will continue to block. If the first argument is greater than the second argument, the result of BLESyncConnection.connect() will always be a timeout.
The third and fourth arguments are always null and false, except in special cases.

Now let's check the processing result, BLEResult.

    if (bleResult != null) {
        if (BLESyncConnection.BLEResult.RESULT_SUCCESS == bleResult.getResultCode()) {

        } else if (BLESyncConnection.BLEResult.RESULT_FAILED == bleResult.getResultCode()) {

        } else if (BLESyncConnection.BLEResult.RESULT_TIMEOUT == bleResult.getResultCode()) {

        }
    }

If the connection has already been made, BLEResult is null; if BLEResult is not null, use the BLEResult.getResultCode() method to check the processing result. If the result is BLESyncConnection.BLEResult.RESULT_SUCCESS, the connection is complete.

Let's continue with loading the Characteristic.

    bleResult = bleSyncConnection.createReadCharacteristicTask(ServiceUUID.DEVICE_INFORMATION_SERVICE
            , null
            , CharacteristicUUID.MANUFACTURER_NAME_STRING_CHARACTERISTIC
            , null
            , ReadCharacteristicTask.TIMEOUT_MILLIS
            , ReadCharacteristicTask.TIMEOUT_MILLIS
            , null
            , false);

The second and fourth arguments should be null unless there are multiple Service or Characterisitc with the same UUID in the target device.

    if (bleResult != null) {
        if (BLESyncConnection.BLEResult.RESULT_SUCCESS == bleResult.getResultCode()) {
            ManufacturerNameStringAndroid manufacturerNameStringAndroid = ManufacturerNameStringAndroid.CREATOR.createFromByteArray(bleResult.getValues());
            System.out.println(manufacturerNameStringAndroid.getManufacturerName());
        } else if (BLESyncConnection.BLEResult.RESULT_FAILED == bleResult.getResultCode()) {

        } else if (BLESyncConnection.BLEResult.RESULT_TIMEOUT == bleResult.getResultCode()) {

        }
    }

As with the connection process, if the value of BLEResult.getResultCode() is BLESyncConnection.BLEResult.RESULT_SUCCESS, the read is successful.

The last step is the cutting process.

    bleSyncConnection.quit();

If no disconnection is performed, BLESyncConnection.connect() for the same device will reuse the BLEConnection instance in the BLEConnectionHolder. It is not necessary to call BLESyncConnection.quit() when other processes in the application communicate with the target device.