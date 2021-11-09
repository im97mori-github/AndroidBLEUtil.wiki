FilteredScanCallback is a ScanCallback implementation with a software filter.
The ScanCallback.onScanResult() callback will be called only if the specified data exists in the Advertising data retrieved by the ScanRecord.getBytes() method.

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

This filter setting will cause ScanCallback.onScanResult() to be called if a Shortened Local Name (Data Type Value: 0x08) exists in the target Advertising data and its content is "DeviceName". ScanCallback.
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

This sets the Tx Power Level filter in addition to the Shortened Local Name filter. This will cause ScanCallback.onScanResult() to be called back only if data matching the two filters is present in the target Advertising data.

The above configuration fires a callback when the two filters are satisfied. Now, what about the configuration when one of the two filters is satisfied?

For example, you may want to trigger a callback when either the Shortened Local Name or the Complete Local Name matches.


In this case, you can use OrFilter.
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