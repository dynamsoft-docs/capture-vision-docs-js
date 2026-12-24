---
layout: default-layout
title: class ImageIO - Dynamsoft Utility Module JS Edition API Reference
description: This page shows the JS edition of the class ImageIO in Dynamsoft Utility Module.
keywords: image manager, JS
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
---

# ImageIO

The `ImageIO` class provides APIs for reading and saving images.

| Name                                | Description                                                    |
| ----------------------------------- | -------------------------------------------------------------- |
| [saveToFile()](#savetofile)         | Saves the specified image in either PNG or JPG format.         |
| [readFromFile()](#readfromfile)     | Reads an image from a `Blob` or URL.                           |
| [saveToMemory()](#savetomemory)     | Saves an image to memory.                                      |
| [readFromMemory()](#readfrommemory) | Reads image data from memory using the specified ID.           |
| [saveToBase64String()](#savetobase64string)         | Saves the specified image to a Base64-encoded string.         |
| [readFromBase64String()](#readfrombase64string)     | Reads an image from a Base64-encoded string                                     |

## saveToFile

This method saves an image in either PNG or JPG format. The desired file format is inferred from the file extension provided in the 'name' parameter.

> Should the specified file format be omitted or unsupported, the data will default to being exported in PNG format.

```typescript
static saveToFile(image: Core.DSImageData, name: string, download?: boolean): Promise<File>;
```

**Parameters**

`image`: The image to be saved, of type Core.DSImageData.

`name`: The name of the file, as a string, under which the image will be saved.

`download`: An optional boolean flag that, when set to true, triggers the download of the file.

**Return Value**

A Promise that resolves with the saved File object.

## readFromFile

Reads an image from a `Blob` or URL. The browser decodes the image without requiring a file extension.

```typescript
static readFromFile(file: Blob | string): Promise<DSImageData>;
```

**Parameters**

`file`: The image to read, as a `Blob` or a URL string.

**Return Value**

A promise that resolves with the loaded image of type `DSImageData`.

## saveToMemory

Saves an image to memory. If `fileFormat` is omitted or unsupported, PNG is used.

```typescript
static saveToMemory(image: Blob, fileFormat?: string): Promise<number>;
```

**Parameters**

`image`: A `Blob` representing the image to be saved.

`fileFormat`: The desired image format, as an optional string.

**Return Value**

A promise that resolves with a numeric ID. Pass this ID to [`readFromMemory()`](#readfrommemory) to retrieve the image.

## readFromMemory

Reads image data from memory using the specified ID.

```typescript
static readFromMemory(id: number) : Promise<Core.DSImageData>;
```

**Parameters**

`id`: The memory ID referencing a previously stored image.

**Return Value**

A Promise that resolves to the `DSImageData` object.

## saveToBase64String

This method saves an image to a Base64-encoded string. The desired file format is inferred from the 'format' parameter. Should the specified file format be omitted or unsupported, the data will default to being exported in PNG format.

```typescript
static saveToBase64String(image: Blob | DSImageData, fileFormat: string): Promise<string>;
```

**Parameters**

`image`: The image to be saved, of type `Blob`, `DSImageData`.

`fileFormat`: The desired image format. Formats supported by common browsers are image/jpeg, image/png, webp, and bmp.

**Return Value**

A promise that resolves with a Base64-encoded string representing the image.

## readFromBase64String

This method reads an image from a Base64-encoded string. The image format is automatically detected based on the content of the string.

```typescript
static readFromBase64String(base64String: string): Promise<Core.DSImageData>;
```

**Parameters**

`base64String`: The Base64-encoded string representing the image.

**Return Value**

A promise that resolves with the loaded image of type `DSImageData`.