---
layout: default-layout
title: Interface IntermediateResultManager - Dynamsoft Core Module JS Edition API Reference
description: This page shows the JS edition of the interface IntermediateResultManager in Dynamsoft Core Module.
keywords: intermediate result manager, JS
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
---

# IntermediateResultManager

The `IntermediateResultManager` class manages intermediate results generated during data capturing. It provides methods to add and remove intermediate result receivers, as well as to get original image data.

| Name                                     | Description                                          |
| --------------------------------------------- | ---------------------------------------------------- |
| [addResultReceiver](#addresultreceiver)       | Adds an intermediate result receiver.                |
| [removeResultReceiver](#removeresultreceiver) | Removes an intermediate result receiver.             |
| [removeAllResultReceivers](#removeallresultreceivers) | Removes all intermediate result receivers.   |
| [getOriginalImage](#getoriginalimage)         | Gets the original image data.                        |

### addResultReceiver

Adds an intermediate result receiver to the manager.

```typescript
addResultReceiver(receiver: IntermediateResultReceiver): Promise<void>;
```

**Parameters**

`receiver`: The intermediate result receiver to add.

### removeResultReceiver

Removes an intermediate result receiver from the manager.

```typescript
removeResultReceiver(receiver: IntermediateResultReceiver): Promise<void>;
```

**Parameters**

`receiver`: The intermediate result receiver to remove.

### removeAllResultReceivers

Removes all intermediate result receivers from the manager.

```typescript
removeAllResultReceivers(): Promise<void>;
```

**Parameters**

None.

### getOriginalImage

Gets the original image data.

```typescript
getOriginalImage(): Core.DSImageData;
```

**Parameters**

None.

**Return value**

The DSImageData object containing the original image data.