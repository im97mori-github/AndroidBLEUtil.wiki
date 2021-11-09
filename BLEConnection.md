1. [How to use BLEConnection](#How-to-use-BLEConnection)
1. [Cancel the process](#Cancel-the-process)

# How to use BLEConnection
Let's take a look at the general flow of BLE communication using BLEConnection.

First, we create a BLEConnection instance.

    BluetoothDevice target = BluetoothAdapter.getDefaultAdapter().getRemoteDevice("your device");
    BLEConnection bleConnection = new BLEConnection(this, target, null);

The Context instance to be passed to the constructor can be any object. The Context instance passed to the constructor can be any one, since the result of Context.getApplicationContext() is always used internally.
As you can see from the use of Context.getApplicationContext(), the BLEConnection is used application wide. As you can see from the use of Context.getApplicationContext(), the BLEConnection is used application wide, which means that only one BLEConnection instance should be created for each BLE device connection.

If you want to treat a BLEConnection as a singleton, the BLEConnectionHolder is useful.

    BLEConnectionHolder.addInstance(bleConnection, false); // keep instance
    BLEConnectionHolder.getInstance(target); // retrieve instance

Next, let's actually make the connection.

    bleConnection.connect(ConnectTask.TIMEOUT_MILLIS);

The connection process has started, but in this state, we don't know if the process has completed, failed, or timed out.
Let's add a setting to receive callbacks for the results of these processes.

    BLECallback bleCallback = new BLECallback() {
        @Override
        public void onBLEConnected(@NonNull Integer taskId, @NonNull BluetoothDevice bluetoothDevice, @Nullable Bundle argument) {

        }

        @Override
        public void onBLEConnectFailed(@NonNull Integer taskId, @NonNull BluetoothDevice bluetoothDevice, int status, @Nullable Bundle argument) {

        }

        @Override
        public void onBLEConnectTimeout(@NonNull Integer taskId, @NonNull BluetoothDevice bluetoothDevice, @Nullable Bundle argument) {

        }

        ...
        
    };
    bleConnection.attach(bleCallback);
    bleConnection.connect(ConnectTask.TIMEOUT_MILLIS);

The BLECallback interface defines callback methods that receive the results of BLEConnection processing. The callbacks for the connection process are onBLEConnected, onBLEConnectFailed, and onBLEConnectTimeout. when onBLEConnected is called back, the connection is successful.

If it is a BLEConnection instance retrieved from the BLEConnectionHolder, it may already be connected. To check the connection status, use BLEConnection.isConnected().

    if (!bleConnection.isConnected()) {
        bleConnection.connect(ConnectTask.TIMEOUT_MILLIS);
    }

After the connection is complete, let's actually communicate (At the time BLECallback.onBLEConnected() is called back, BluetoothGatt.discoverServices() has already completed as well). To read the characteristic, use the BLEConnection.createReadCharacteristicTask() method.

    bleConnection.createReadCharacteristicTask(UUID.fromString("Service UUID")
            , UUID.fromString("Characteristic UUID")
            , ReadCharacteristicTask.TIMEOUT_MILLIS);

If the Characteristic is read successfully, BLECallback.onCharacteristicReadSuccess() will be called back.

    BLECallback bleCallback = new BLECallback() {

        @Override
        public void onCharacteristicReadSuccess(@NonNull Integer taskId, @NonNull BluetoothDevice bluetoothDevice, @NonNull UUID serviceUUID, @NonNull Integer serviceInstanceId, @NonNull UUID characteristicUUID, @NonNull Integer characteristicInstanceId, @NonNull byte[] values, @Nullable Bundle argument) {

        }

        ...

    };

Let's create a process to get the Manufacturer Name String from Device Information Service.

    BluetoothDevice target = BluetoothAdapter.getDefaultAdapter().getRemoteDevice("your device");
    final BLEConnection bleConnection = BLEConnectionHolder.getInstance(target); // retrieve instance

    BLECallback bleCallback = new BLECallback() {

        @Override
        public void onBLEConnected(@NonNull Integer taskId, @NonNull BluetoothDevice bluetoothDevice, @Nullable Bundle argument) {
            bleConnection.createReadCharacteristicTask(ServiceUUID.DEVICE_INFORMATION_SERVICE
                    , CharacteristicUUID.MANUFACTURER_NAME_STRING_CHARACTERISTIC
                    , ReadCharacteristicTask.TIMEOUT_MILLIS);            
        }

        @Override
        public void onCharacteristicReadSuccess(@NonNull Integer taskId, @NonNull BluetoothDevice bluetoothDevice, @NonNull UUID serviceUUID, @NonNull Integer serviceInstanceId, @NonNull UUID characteristicUUID, @NonNull Integer characteristicInstanceId, @NonNull byte[] values, @Nullable Bundle argument) {
            if (ServiceUUID.DEVICE_INFORMATION_SERVICE.equals(serviceUUID)
                && CharacteristicUUID.MANUFACTURER_NAME_STRING_CHARACTERISTIC.equals(characteristicUUID)) {
                ManufacturerNameStringAndroid manufacturerNameStringAndroid = ManufacturerNameStringAndroid.CREATOR.createFromByteArray(values);
                System.out.println(manufacturerNameStringAndroid.getManufacturerName());
            }
        }

        ...

    };
    bleConnection.attach(bleCallback);
    if (!bleConnection.isConnected()) {
        bleConnection.connect(ConnectTask.TIMEOUT_MILLIS);
    }

Now you can read the Manufacturer Name String. Finally, let's perform the process to terminate the BLE communication.

There are two patterns for terminating the process. One is to disconnect the communication so that the result of BLEConnection.isConnected() becomes false, and the other is to call back the BLECallback instance that is being used for its own processing while maintaining the communication status for other processing in the application. The other is to remove the BLECallback instance from the callback list.

Let's take a look at the pattern for disconnecting communication.

    bleConnection.quit();

This will initiate the disconnect process.
If you want to terminate receiving callbacks while maintaining the communication state for other processing, use BLEConnection.detach().

    bleConnection.detach(bleCallback);

By detaching, you can keep the state of the BLEConnection and remove it from the callback.

# Cancel the process
The BLEConnection process is queued in the form of a Task. To cancel an unprocessed task, use the bleConnection.cancelTask() method.

    Integer taskId = bleConnection.createReadCharacteristicTask(ServiceUUID.DEVICE_INFORMATION_SERVICE
            , CharacteristicUUID.MANUFACTURER_NAME_STRING_CHARACTERISTIC
            , ReadCharacteristicTask.TIMEOUT_MILLIS);
    bleConnection.cancelTask(taskId);

The argument of the cancelTask method is the task ID of the target task. These are the return values of each method that is processed by BLEConnection.

The return value of each process may be null. The return value of each process may be null if it is requested to do something that cannot be done. For example, if you request to read a Characteristic from an unconnected BLEConnection, it will return Null and no processing will be queued.