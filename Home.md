1. [Usage overview](#Usage-overview)
1. [Data classes](#Data-classes)
1. [Advertising data processing](#Advertising-data-processing)
    1. [Parsing advertising data](#Parsing-advertising-data)
    1. [Filter features](#Filter-features-advertising)
1. [Central features](#Central-features)
1. [Peripheral features](#Peripheral-features)
1. [Service / Profile specific features](#Service-Profile-specific-features)

# Usage overview
This is a library of Data class for Android based on [JavaBLEUtil](https://github.com/im97mori-github/JavaBLEUtil) and various utility classes to simplify the use of Central and Peripheral functions on Android.

# Data classes
It implements a [Parcelable](https://developer.android.com/reference/android/os/Parcelable) interface to the data class for Advertising / Descriptor / Characteristic implemented in [JavaBLEUtil](https://github.com/im97mori-github/JavaBLEUtil), which is useful for storing data using [Bundle](https://developer.android.com/reference/android/os/Bundle).
These classes are suffixed with Android.

ex)
**DeviceName** class(JavaBLEUtil) with Parcelable interface is **DeviceNameAndroid** on AndroidBLEUtil

# Advertising data processing

## Parsing advertising data
[AdvertisingDataParser](https://github.com/im97mori-github/AndroidBLEUtil/blob/master/advertising/src/main/java/org/im97mori/ble/advertising/AdvertisingDataParser.java) parses Advertising data in the form of a byte array and converts it into a data class instance.

The AdvertisingDataParser instance is created by the Builder class, which is responsible for setting the type of data to be included in the parsing result (AdvertisingDataParseResult).

[How to use AdvertisingDataParser](https://github.com/im97mori-github/AndroidBLEUtil/wiki/AdvertisingDataParser)

## <a name="Filter-features-advertising"/>Filter features
[Software filters](https://github.com/im97mori-github/AndroidBLEUtil/tree/master/advertising/src/main/java/org/im97mori/ble/advertising/filter) available in the BluetoothAdapter.startLeScan() and BluetoothLeScanner.startScan() methods can be used.

It is possible to set them to be called back only when the contents of a specific data type in Advertising data or a combination of them match.

[How to use Filtering](https://github.com/im97mori-github/AndroidBLEUtil/wiki/FilteredScanCallback)

# Central features
The Central function ([BLEConnection](https://github.com/im97mori-github/AndroidBLEUtil/blob/master/library-central/src/main/java/org/im97mori/ble/BLEConnection.java)) of AndroidBLEUtil performs queuing processing using Handler for various method calls of the [BluetoothGatt](https://developer.android.com/reference/android/bluetooth/BluetoothGatt?hl=en) class and Notification/Indication notifications.

The queuing process prevents multiple processes from being issued to the same Peripheral at the same time.

[How to use BLEConnection](https://github.com/im97mori-github/AndroidBLEUtil/wiki/BLEConnection)

The result of [BLEConnection](https://github.com/im97mori-github/AndroidBLEUtil/blob/master/library-central/src/main/java/org/im97mori/ble/BLEConnection.java) processing is asynchronous processing that is called back from the Handler thread; synchronous processing can be performed by using [BLESyncConnection](https://github.com/im97mori-github/AndroidBLEUtil/blob/master/library-central/src/main/java/org/im97mori/ble/BLESyncConnection.java).

[How to use BLESyncConnection](https://github.com/im97mori-github/AndroidBLEUtil/wiki/BLESyncConnection)

# Peripheral features
Peripheral function ([BLEServerConnection](https://github.com/im97mori-github/AndroidBLEUtil/blob/master/library-peripheral/src/main/java/org/im97mori/ble/BLEServerConnection.java)) is a utility class that makes it easy to use [BluetoothGattServer](https://developer.android.com/reference/android/bluetooth/BluetoothGattServer?hl=en) and [BluetoothLeAdvertiser](https://developer.android.com/reference/android/bluetooth/le/BluetoothLeAdvertiser?hl=en).

[BLEServerConnection](https://github.com/im97mori-github/AndroidBLEUtil/blob/master/library-peripheral/src/main/java/org/im97mori/ble/BLEServerConnection.java) is intended to be used in testing to make sure that the Central function works correctly.

Most of the purpose of using BLE function in Android would be Central function. For example, you can connect to a scale to get the measurement results. However, it is often difficult to get the desired data at the desired timing from Peripheral.

By using BLEServerConnection, it is possible to return specific data or specific error at specific timing.

[How to use BLEServerConnection](https://github.com/im97mori-github/AndroidBLEUtil/wiki/BLEServerConnection)

# <a name="Service-Profile-specific-features" />Service / Profile specific features
AndroidBLEUtil comes with pre-defined classes for several Services and Profiles.

For example, in the case of Blood Pressure Profile, there is a [BloodPressureProfile](https://github.com/im97mori-github/AndroidBLEUtil/blob/master/profile/blp/central/src/main/java/org/im97mori/ble/profile/blp/central/BloodPressureProfile.java) class for Central and a [BroadPressureProfileMockCallback](https://github.com/im97mori-github/AndroidBLEUtil/blob/master/profile/blp/peripheral/src/main/java/org/im97mori/ble/profile/blp/peripheral/BloodPressureProfileMockCallback.java) for Peripheral.

These classes provide access and callbacks to the device search function, various characteristics, etc., based on the Blood Pressure Profile specification, allowing you to obtain the necessary information from the target device in a simple procedure.

If a peripheral device that supports the Blood Pressure Profile is not available, the Android device can be set as a simple Blood Pressure Profile compatible device by using the [BloodPressureProfileMockCallback](https://github.com/im97mori-github/AndroidBLEUtil/blob/master/profile/blp/peripheral/src/main/java/org/im97mori/ble/profile/blp/peripheral/BloodPressureProfileMockCallback.java).

Please refer to the sample programs such as [BlpCentralSampleActivity](https://github.com/im97mori-github/AndroidBLEUtil/blob/master/sample-lolipop/src/main/java/org/im97mori/ble/sample/lolipop/blp/BlpCentralSampleActivity.java) and [BlpPeripheralSampleActivity](https://github.com/im97mori-github/AndroidBLEUtil/blob/master/sample-lolipop/src/main/java/org/im97mori/ble/sample/lolipop/blp/BlpPeripheralSampleActivity.java) for the respective functions.