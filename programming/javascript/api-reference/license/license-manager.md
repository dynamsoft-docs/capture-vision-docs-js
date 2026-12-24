---
layout: default-layout
title: class LicenseManager - Dynamsoft License Module JS Edition API Reference
description: This page shows the JS edition of the class LicenseManager in Dynamsoft License Module.
keywords: license manager, JS
needAutoGenerateSidebar: true
noTitleIndex: true
---
<!--v3.0.20--Updated on 11/23/2023-->

# LicenseManager

The LicenseManager class provides a set of APIs to manage the licensing for the Dynamsoft Capture Vision architecture.

| API                                                      | Description                                                             |
| -------------------------------------------------------- | ----------------------------------------------------------------------- |
| `static` [getDeviceUUID](#getdeviceuuid)                 | Returns the unique identifier of the device.                            |
| `static` [getDeviceFriendlyName](#getdevicefriendlyname) | Returns the friendly name of the device.                               |
| `static` [initLicense](#initlicense)                     | Initializes the license for the application using a license key.        |
| `static` [licenseServer](#licenseserver)                 | Gets or sets the license server URLs.                                   |
| `static` [setDeviceFriendlyName](#setdevicefriendlyname) | Assigns a distinctive name to the device, correlating it with its UUID. |

## getDeviceUUID

Returns the unique identifier of the device.

```typescript
static getDeviceUUID(): Promise<string>;
```

**Return Value**

A promise which, upon resolution, yields a string corresponding to the device's UUID.

## initLicense

Initializes the license for the application using a license key. This function is overloaded, providing two different usages based on the provided parameters.

```typescript
static initLicense(license: string, options?: {executeNow: boolean} | boolean): Promise<void>;
```

**Parameters**

`license`: The license key to be used for initialization.

`options`: It can be one of two types, a boolean or an object with a single property, executeNow, which is a boolean. If options is `true` or `{ executeNow: true }`, the license initialization action will be executed immediately.

**Return Value**

A promise.

* When `options` is undefined or false, this signature of `initLicense` passes the license key to the application for initialization at a later stage. It doesn't provide immediate feedback and is suitable for scenarios where immediate confirmation of license initialization is not required.

* When `options` is set to `{executeNow: true}`, the promise resolves when the operation finishes. It does not provide any value upon resolution. Please note that it may raise license-related exceptions.

**Code snippet**

```javascript
Dynamsoft.License.LicenseManager.initLicense("your-license-key", {executeNow: true})
  .then(() => {
    console.log("License initialized successfully");
  })
  .catch(error => {
    console.error("License initialization failed:", error);
  });
```

## setDeviceFriendlyName

Assigns a distinctive name to the device, correlating it with its UUID.

> Please be aware that this method must be called before `Dynamsoft.CVR.CaptureVisionRouter.createInstance()` or `Dynamsoft.Core.CoreModule.loadWasm()` or `Dynamsoft.DCP.CodeParser.createInstance()` to take effect.

```typescript
static setDeviceFriendlyName(name: string): void;
```

**Parameters**

`name`: A string representing the device which is easier to recognize than its UUID.

> [!NOTE]
> Starting with Dynamsoft Capture Vision Bundle v3.6.2000 and Dynamsoft Barcode Reader Bundle v11.6.2000, the maximum length of the name string is 64 characters; allowed characters are letters (a–z, A–Z), digits (0–9), hyphen (-), underscore (_), and period (.), and the string must start and end with a letter or digit.

**Return Value**

`void`

## getDeviceFriendlyName

Returns the friendly name that was set for the device. The default is an empty string.

```typescript
static getDeviceFriendlyName(): string;
```

**Return Value**

The friendly name of the device.

## licenseServer

Gets or sets the license server URLs.

> Set this property before you call `createInstance()`, `loadWasm()`, or `initLicense()` with `executeNow`. After the license starts to load, a change throws an error.

```typescript
static licenseServer: string | string[];
```

**Code snippet**

```javascript
Dynamsoft.License.LicenseManager.licenseServer = "https://your-license-server/";
```
