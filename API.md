# RICOH THETA SDK for Java

!!! work in progress !!!

## Connect

```java
Theta theta = new Theta();
```

## Disconnect

```java
theta.close();
```

## Operation

### GetDeviceInfo

```java
DeviceInfo deviceInfo = theta.getDeviceInfo();
```

### Initiate Capture

First, add the event listener to the instance of Theta.

```java
theta.addListener(new ThetaEventListener() {
    @Override
    onObjectAdded(UINT32 objectHandle) {
        // Complete Capturing Image
    }
    ...
});
```

```java
theta.initiateCapture();
```

## DeviceProp

### BatteryLevel (Get)

```java
BatteryLevel batteryLevel = theta.getBatteryLevel();
```

### WhiteBalance (Get/Set)

```java
WhiteBalance whiteBalance = theta.getWhiteBalance();
```

```java
theta.setWhiteBalance(WhiteBalance.AUTO);
```

### ExposureIndex (Get/Set)

### ExposureBiasCompensation

## Event
