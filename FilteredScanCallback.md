[FilteredScanCallback](https://github.com/im97mori-github/AndroidBLEUtil/blob/master/advertising/src/main/java/org/im97mori/ble/advertising/filter/FilteredScanCallback.java)(for API Level 21. [FilteredLeScanCallback](https://github.com/im97mori-github/AndroidBLEUtil/blob/master/advertising/src/main/java/org/im97mori/ble/advertising/filter/FilteredLeScanCallback.java) for API Level 18) is a [ScanCallback](https://developer.android.com/reference/android/bluetooth/le/ScanCallback) implementation with a software filter.
The [ScanCallback.onScanResult()](https://developer.android.com/reference/android/bluetooth/le/ScanCallback#onScanResult(int,%20android.bluetooth.le.ScanResult)) callback will be called only if the specified data exists in the Advertising data retrieved by the [ScanRecord.getBytes()](https://developer.android.com/reference/android/bluetooth/le/ScanRecord#getBytes()) method.

Let's actually set up the filter.

    FilteredScanCallbackInterface filteredScanCallbackInterface = new FilteredScanCallbackInterface(){
        @Override
        public void onFilteredScanResult(int callbackType, @NonNull ScanResult result, @NonNull AdvertisingDataParser.AdvertisingDataParseResult parseResult) {
            
        }

        @Override
        public void onFilteredBatchScanResults(@NonNull List<ScanResult> results, @NonNull List<AdvertisingDataParser.AdvertisingDataParseResult> parseResults) {

        }

        @Override
        public void onScanFailed(int errorCode) {

        }
    };
    ScanCallback scanCallback = new ScanCallback() {
        @Override
        public void onScanResult(int callbackType, ScanResult result) {
            super.onScanResult(callbackType, result);
        }

        @Override
        public void onBatchScanResults(List<ScanResult> results) {
            super.onBatchScanResults(results);
        }

        @Override
        public void onScanFailed(int errorCode) {
            super.onScanFailed(errorCode);
        }
    };
    BluetoothAdapter.getDefaultAdapter().getBluetoothLeScanner().startScan(new FilteredScanCallback.Builder(filteredScanCallbackInterface, scanCallback)
            .addShortenedLocalNameFilter(new byte[]{
                    11 // length of data
                    , 8 // Shortened Local Name Data Type
                    , 68 // D
                    , 101 // e
                    , 118 // v
                    , 105 // i
                    , 99 // c
                    , 101 // e
                    , 78 // N
                    , 97 // a
                    , 109 // m
                    , 101 // e
            }
    ).build());

This filter setting will cause [ScanCallback.onScanResult()](https://developer.android.com/reference/android/bluetooth/le/ScanCallback#onScanResult(int,%20android.bluetooth.le.ScanResult)) to be called if a Shortened Local Name (Data Type Value: 0x08) exists in the target Advertising data and its content is "DeviceName". ScanCallback.
Other data in the advertising data is not taken into account.

Try to combine multiple filters.

    BluetoothAdapter.getDefaultAdapter().getBluetoothLeScanner().startScan(new FilteredScanCallback.Builder(filteredScanCallbackInterface, scanCallback)
            .addShortenedLocalNameFilter(new byte[]{
                    11 // length of data
                    , 8 // Shortened Local Name Data Type
                    , 68 // D
                    , 101 // e
                    , 118 // v
                    , 105 // i
                    , 99 // c
                    , 101 // e
                    , 78 // N
                    , 97 // a
                    , 109 // m
                    , 101 // e
            }
    ).addTxPowerLevelFilter(new byte[]{
                    2 // length of data
                    , 10 // Tx Power Level Data Type
                    , 127
            })
    .build());

This sets the Tx Power Level filter in addition to the Shortened Local Name filter. This will cause [ScanCallback.onScanResult()](https://developer.android.com/reference/android/bluetooth/le/ScanCallback#onScanResult(int,%20android.bluetooth.le.ScanResult)) to be called back only if data matching the two filters is present in the target Advertising data.

The above configuration fires a callback when the two filters are satisfied. Now, what about the configuration when one of the two filters is satisfied?

For example, you may want to trigger a callback when either the Shortened Local Name or the Complete Local Name matches.

In this case, you can use [OrFilter](https://github.com/im97mori-github/AndroidBLEUtil/blob/master/advertising/src/main/java/org/im97mori/ble/advertising/filter/OrFilter.java).

    BluetoothAdapter.getDefaultAdapter().getBluetoothLeScanner().startScan(new FilteredScanCallback.Builder(filteredScanCallbackInterface, scanCallback)
            .addFilters(new OrFilter<>(
                    new ShortenedLocalNameFilter(new ShortenedLocalName(new byte[]{
                            11 // length of data
                            , 8 // Shortened Local Name Data Type
                            , 68 // D
                            , 101 // e
                            , 118 // v
                            , 105 // i
                            , 99 // c
                            , 101 // e
                            , 78 // N
                            , 97 // a
                            , 109 // m
                            , 101 // e
                    }, 0, 11)),
                    new CompleteLocalNameFilter(new CompleteLocalName(new byte[]{
                            11 // length of data
                            , 9 // Complete Local Name Data Type
                            , 68 // D
                            , 101 // e
                            , 118 // v
                            , 105 // i
                            , 99 // c
                            , 101 // e
                            , 78 // N
                            , 97 // a
                            , 109 // m
                            , 101 // e
                    }, 0, 11))
            ))
            .build());

The filter provided here will determine if the data is an exact match or not. However, there are times when you want to determine if the data is a specific pattern, not an exact match. For example, you may want to determine only the Company Identifier Code of Manufacturer Specific Data.

In such a case, you can create your own filter class to satisfy your requirement. To create an original filter, create a class that implements the [AdvertisingDataFilter](https://github.com/im97mori-github/AndroidBLEUtil/blob/master/advertising/src/main/java/org/im97mori/ble/advertising/filter/AdvertisingDataFilter.java) interface.

Let's create a filter class that judges only the Company Identifier Code of Manufacturer Specific Data.

    public class OriginalFilter implements AdvertisingDataFilter<AdvertisingDataParser.AdvertisingDataParseResult> {
    
        private final int mCompanyIdentifierCode;
    
        public OriginalFilter(int companyIdentifierCode) {
            mCompanyIdentifierCode = companyIdentifierCode;
        }
    
        /**
         * {@inheritDoc}
         */
        @Override
        public boolean isMatched(@NonNull AdvertisingDataParser.AdvertisingDataParseResult advertisingDataParseResult) {
            boolean result = false;
            List<? extends ManufacturerSpecificData> actual = advertisingDataParseResult.getManufacturerSpecificDataList();
            if (!actual.isEmpty()) {
                for (ManufacturerSpecificData manufacturerSpecificData : actual) {
                    if (mCompanyIdentifierCode == manufacturerSpecificData.getCompanyIdentifier()) {
                        result = true;
                        break;
                    }
                }
            }
            return result;
        }
    }

Let's try to use the filter class we created.

    int companyIdentifierCode = 6; // microsoft
    BluetoothAdapter.getDefaultAdapter().getBluetoothLeScanner().startScan(new FilteredScanCallback.Builder(filteredScanCallbackInterface, scanCallback)
            .addFilters(new OriginalFilter(companyIdentifierCode))
            .build());

Now only Advertising data, which includes Microsoft's Manufacturer Specific Data, will call the [ScanCallback.onScanResult()](https://developer.android.com/reference/android/bluetooth/le/ScanCallback#onScanResult(int,%20android.bluetooth.le.ScanResult)) callback.