[AdvertisingDataParser](https://github.com/im97mori-github/AndroidBLEUtil/blob/master/advertising/src/main/java/org/im97mori/ble/advertising/AdvertisingDataParser.java) has the ability to parse a byte array containing multiple AD Structures and generate a data class instance according to the data type.

Let's parse the actual Advertising data.
There are two AD Structures in this Advertising data.
The first is Complete Local Name and the second is Manufacturer Specific Data.

To get Advertising data in Android, use the [ScanRecord.getBytes(https://developer.android.com/reference/android/bluetooth/le/ScanRecord#getBytes())] method.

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

Create an [AdvertisingDataParser](https://github.com/im97mori-github/AndroidBLEUtil/blob/master/advertising/src/main/java/org/im97mori/ble/advertising/AdvertisingDataParser.java) instance to parse the retrieved byte array.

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

If Complete Local Name and Manufacturer Specific Data are present in the result of [ScanRecord.getBytes()](https://developer.android.com/reference/android/bluetooth/le/ScanRecord#getBytes()), you can retrieve a non-null data class instance from AdvertisingDataParseResult. If the Complete Local Name and Manufacturer Specific Data are present in the ScanRecord.getBytes() result, a non-null data class instance can be retrieved from the AdvertisingDataParseResult.

The Complete Local Name appears only once in the Advertising data, but the Manufacturer Specific Data may appear multiple times. For data types that may appear multiple times, such as Manufacturer Specific Data, a method is provided to retrieve the list of all parsed results.

    List<ManufacturerSpecificDataAndroid> manufacturerSpecificDataAndroidList = parseResult.getManufacturerSpecificDataList();

If the same data type exists multiple times in the Advertising data, the data that can be retrieved by the normal get method will be the most backward one in the Advertising data.

[AdvertisingDataParser](https://github.com/im97mori-github/AndroidBLEUtil/blob/master/advertising/src/main/java/org/im97mori/ble/advertising/AdvertisingDataParser.java) can also parse only certain data types in Advertising data.
Let's create an [AdvertisingDataParser](https://github.com/im97mori-github/AndroidBLEUtil/blob/master/advertising/src/main/java/org/im97mori/ble/advertising/AdvertisingDataParser.java) that only parses the Complete Local Name.

    AdvertisingDataParser parser = new AdvertisingDataParser.Builder(false)
            .include(DataType.COMPLETE_LOCAL_NAME_DATA_TYPE)
            .build();

If false is specified in the Builder constructor, all data types will be excluded from parsing (if true, all data types will be included).
By specifying the Complete Local Name data type in the include() method to the Builder instance created above, an AdvertisingDataParser instance will be created in which only the Complete Local Name will be parsed.

If you want to exclude individual data types that have already been parsed, use the exclude() method.