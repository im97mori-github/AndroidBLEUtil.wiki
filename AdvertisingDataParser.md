AdvertisingDataParser has the ability to parse a byte array containing multiple AD Structures and generate a data class instance according to the data type.

Let's parse the actual Advertising data.
There are two AD Structures in this Advertising data.
The first is Complete Local Name and the second is Manufacturer Specific Data.

To get Advertising data in Android, use the ScanRecord.getBytes() method.

    BluetoothAdapter adapter = ((BluetoothManager) getSystemService(Context.BLUETOOTH_SERVICE)).getAdapter();
    BluetoothLeScanner scanner = adapter.getBluetoothLeScanner();
    scanner.startScan(new ScanCallback() {
        @Override
        public void onScanResult(int callbackType, ScanResult result) {
            ScanRecord record = result.getScanRecord();
            if (record != null) {
                byte[] data = record.getBytes();
            }
        }

        @Override
        public void onBatchScanResults(List<ScanResult> results) {
            super.onBatchScanResults(results);
        }

        @Override
        public void onScanFailed(int errorCode) {
            super.onScanFailed(errorCode);
        }
    });

Create an AdvertisingDataParser instance to parse the retrieved byte array.

    AdvertisingDataParser parser = new AdvertisingDataParser.Builder(true).build();

Let's do some actual parsing.

    BluetoothAdapter adapter = ((BluetoothManager) getSystemService(Context.BLUETOOTH_SERVICE)).getAdapter();
    BluetoothLeScanner scanner = adapter.getBluetoothLeScanner();
    scanner.startScan(new ScanCallback() {
        @Override
        public void onScanResult(int callbackType, ScanResult result) {
            ScanRecord record = result.getScanRecord();
            if (record != null) {
                byte[] data = record.getBytes();
                AdvertisingDataParser parser = new AdvertisingDataParser.Builder(true).build();
                AdvertisingDataParser.AdvertisingDataParseResult parseResult = parser.parse(data);
            }
        }

        @Override
        public void onBatchScanResults(List<ScanResult> results) {
            super.onBatchScanResults(results);
        }

        @Override
        public void onScanFailed(int errorCode) {
            super.onScanFailed(errorCode);
        }
    });

This will create a data class instance corresponding to Complete Local Name and Manufacturer Specific Data in the AdvertisingDataParseResult instance. Let's actually retrieve the data.

    CompleteLocalNameAndroid completeLocalName = parseResult.getCompleteLocalName();
    ManufacturerSpecificDataAndroid manufacturerSpecificData = parseResult.getManufacturerSpecificData();

If Complete Local Name and Manufacturer Specific Data are present in the result of ScanRecord.getBytes(), you can retrieve a non-null data class instance from AdvertisingDataParseResult. If the Complete Local Name and Manufacturer Specific Data are present in the ScanRecord.getBytes() result, a non-null data class instance can be retrieved from the AdvertisingDataParseResult.

The Complete Local Name appears only once in the Advertising data, but the Manufacturer Specific Data may appear multiple times. For data types that may appear multiple times, such as Manufacturer Specific Data, a method is provided to retrieve the list of all parsed results.

    List<ManufacturerSpecificDataAndroid> manufacturerSpecificDataAndroidList = parseResult.getManufacturerSpecificDataList();

If the same data type exists multiple times in the Advertising data, the data that can be retrieved by the normal get method will be the most backward one in the Advertising data.