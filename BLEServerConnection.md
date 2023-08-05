BLEServerConnection is a utility class for using an Android device as a Peripheral. Let's actually implement the Peripheral function.

First, create a BLEServerConnection instance.

    BLEServerConnection bleServerConnection = new BLEServerConnection(this);

Next, register the services that Peripheral supports.
In this example, we will register Device Information Service and Manufacturer Name String Characteristic.

    bleServerConnection.attach(new BLEServerCallback() {

        ...

    });

First, register a BLEServerCallback instance with BLEServerConnection.attach(); BLEServerCallback has various callback methods, among which the setup() callback is a Peripheral function service is registered.

    bleServerConnection.attach(new BLEServerCallback() {

        @Override
        public void setup(@NonNull BLEServerConnection bleServerConnection) {
            BluetoothGattService bluetoothGattService = new BluetoothGattService(ServiceUUID.DEVICE_INFORMATION_SERVICE, BluetoothGattService.SERVICE_TYPE_PRIMARY);
            BluetoothGattCharacteristic bluetoothGattCharacteristic = new BluetoothGattCharacteristic(CharacteristicUUID.MANUFACTURER_NAME_STRING_CHARACTERISTIC, BluetoothGattCharacteristic.PROPERTY_READ, BluetoothGattCharacteristic.PERMISSION_READ);
            bluetoothGattService.addCharacteristic(bluetoothGattCharacteristic);
            bleServerConnection.createAddServiceTask(bluetoothGattService, AddServiceTask.TIMEOUT_MILLIS, null, null);
        }

        ...

    });

Once the service registration process is implemented, let's actually start the Peripheral function.

    bleServerConnection.start();

The Peripheral function will be started and the setup() callback will be called. Once the service registration is completed, the onServiceAddSuccess() callback will be called, and the Device Information Service and its internal Manufacturer Name String Characteristic will be in a state of existence.

The Peripheral function has been started. However, there is still no way to find Peripheral from Central.
Let's start the Advertising feature so that it can find itself from Central.

    bleServerConnection.startAdvertising();

An Advertising with "00000000-a087-4fa3-add4-3b8a7d5d491f" as A will be started.
Central will look for the device emitting this Advertising and try to connect to it.
In most cases, the pairing process will be based on the Android device that is being used to connect.

Once the connection is established, the Manufacturer Name String Characteristic can be read from Central. when the Characteristic is read, the onCharacteristicReadRequest() callback will be called. When a characteristic read occurs, the onCharacteristicReadRequest() callback will be called.

    BLEServerConnection bleServerConnection = new BLEServerConnection(this);
    bleServerConnection.attach(new BLEServerCallback() {

        @Override
        public void setup(@NonNull BLEServerConnection bleServerConnection) {
            BluetoothGattService bluetoothGattService = new BluetoothGattService(ServiceUUID.DEVICE_INFORMATION_SERVICE, BluetoothGattService.SERVICE_TYPE_PRIMARY);
            BluetoothGattCharacteristic bluetoothGattCharacteristic = new BluetoothGattCharacteristic(CharacteristicUUID.MANUFACTURER_NAME_STRING_CHARACTERISTIC, BluetoothGattCharacteristic.PROPERTY_READ, BluetoothGattCharacteristic.PERMISSION_READ);
            bluetoothGattService.addCharacteristic(bluetoothGattCharacteristic);
            bleServerConnection.createAddServiceTask(bluetoothGattService, AddServiceTask.TIMEOUT_MILLIS, null, null);
        }

        @Override
        public boolean onCharacteristicReadRequest(@NonNull BLEServerConnection bleServerConnection, @NonNull BluetoothDevice device, int requestId, int offset, @NonNull BluetoothGattCharacteristic bluetoothGattCharacteristic, boolean force) {
            return bleServerConnection.getBluetoothGattServer().sendResponse(device,requestId, BluetoothGatt.GATT_SUCCESS, offset, new ManufacturerNameString("Manufacturer Name").getBytes());
        }

        ...

    });

Send the contents of the Manufacturer Name String Characteristic in the onCharacteristicReadRequest() callback.

Finally, it exits the Peripheral function.

    bleServerConnection.quit();

This will finish both the Peripheral and Advertising functions.

This time, I used BLEServerCallback to configure Peripheral functions, but there are other ways to configure Peripheral functions besides BLEServerCallback.

One is the BaseMockCallback class.
This class implements the basic operation of Peripheral functions, and automatically processes requests from Central based on the service structure set in the constructor.

The other is the AssetCallback class.
AssetCallback works almost the same way as BaseMockCallback, but
AssetCallback builds the service structure from the JSON format file in the application's assets.

It is recommended to use each class separately to build Peripheral functions as needed.


[Sample Application](https://github.com/im97mori-github/AndroidPeripheralUtils)