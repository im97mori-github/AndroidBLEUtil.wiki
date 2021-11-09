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

