---
layout: default-layout
title: Class BufferedItemsManager - Dynamsoft CaptureVisionRouter Module JS Edition API Reference
description: This page introduces the BufferedItemsManager Class in Dynamsoft CaptureVisionRouter Module JS Edition.
keywords: BufferedItemsManager, JS
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
---

# BufferedItemsManager

The `BufferedItemsManager` class is used to manage the buffered items. It provides methods to get and set the maximum number of buffer items and to get buffer items.

| Name                                                           | Description                                                                         |
| -------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| [getMaxBufferedItems()](#getmaxbuffereditems)                  | Gets the maximum number of buffered items.                                          |
| [setMaxBufferedItems()](#setmaxbuffereditems)                  | Sets the maximum number of buffered items.                                          |
| [getBufferedCharacterItemSet()](#getbufferedcharacteritemset)  | Gets the buffered recognized character items.                                       |

## getMaxBufferedItems

Gets the maximum number of buffered items.

**Syntax**

```typescript
getMaxBufferedItems(): Promise<number>;
```

**Parameters**

None.

**Return Value**

A promise that resolves with the maximum number of buffered items.

**Code snippet**

```javascript
let router = await Dynamsoft.CVR.CaptureVisionRouter.createInstance();
const BufferedItemsManager = router.getBufferedItemsManager();
const MaxBufferedItemsCount = await BufferedItemsManager.getMaxBufferedItems();
console.log(MaxBufferedItemsCount);
```

## setMaxBufferedItems

Sets the maximum number of buffered items.

**Syntax**

```typescript
setMaxBufferedItems(count: number): Promise<void>;
```

**Parameters**

`count`: the max number of `BufferedItems`.

**Return Value**

A promise that resolves when the operation has successfully completed. It does not provide any value upon resolution.

**Code snippet**

```javascript
let router = await Dynamsoft.CVR.CaptureVisionRouter.createInstance();
const BufferedItemsManager = router.getBufferedItemsManager();
//set MaxBufferedItems count to 5
await BufferedItemsManager.setMaxBufferedItems(5);
```

### getBufferedCharacterItemSet

Gets the buffered character items.

```typescript
getBufferedCharacterItemSet(): Promise<DLR.BufferedCharacterItemSet>;
```

**Parameters**

None.

**Return value**

A promise that resolves with the `BufferedCharacterItemSet`.

**See Also**

[BufferedCharacterItemSet](https://www.dynamsoft.com/label-recognition/docs/web/programming/javascript/api-reference/interfaces/buffered-character-item-set.html)