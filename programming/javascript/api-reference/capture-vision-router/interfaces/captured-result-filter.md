---
layout: default-layout
title: Interface CapturedResultFilter - Dynamsoft CaptureVisionRouter Module JS Edition API Reference
description: This page introduces the CapturedResultFilter interface in Dynamsoft CaptureVisionRouter Module JS Edition.
keywords: captured result receiver, JS
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
breadcrumbText: JS CapturedResultFilter Interface
---

<!--No need for public access, hidden in doc-->

# CapturedResultFilter

The `CapturedResultFilter` interface defines the standard way to get processing results. It contains several callback functions for different types of results, including original image, decoded barcodes, recognized text lines, processed documents, and parsed results.

```typescript
interface CapturedResultFilter {
    onOriginalImageResultReceived?: (result: OriginalImageResultItem) => void;
    onDecodedBarcodesReceived?: (result: DecodedBarcodesResult) => void;
    onRecognizedTextLinesReceived?: (result: RecognizedTextLinesResult) => void;
    onProcessedDocumentResultReceived?: (result: ProcessedDocumentResult) => void;
    onParsedResultsReceived?: (result: ParsedResult) => void;
    getFilteredResultItemTypes(): number;
}
```


## onOriginalImageResultReceived

Callback function for original image results. It will be called once for each original image result.

```typescript
onOriginalImageResultReceived(result: Core.OriginalImageResultItem): void;
```

**Parameters**

`result`: The original image result.

## onDecodedBarcodesReceived

Callback function for decoded barcodes results. It will be called once for each decoded barcodes result.

```typescript
onDecodedBarcodesReceived(result: DBR.DecodedBarcodesResult): void;
```

**Parameters**

`result`: The decoded barcodes result.

## onRecognizedTextLinesReceived

Callback function for recognized text lines results. It will be called once for each recognized text lines result.

```typescript
onRecognizedTextLinesReceived(result: DLR.RecognizedTextLinesResult): void;
```

**Parameters**

`result`: The recognized text lines result.

## onProcessedDocumentResultReceived

Callback function for processed document results. It will be called once for each processed document result.

```typescript
onProcessedDocumentResultReceived(result: DDN.ProcessedDocumentResult): void;
```

**Parameters**

`result`: The processed document result.

## onParsedResultsReceived

Callback function for parsed results. It will be called once for each parsed result.

```typescript
onParsedResultsReceived(result: DCP.ParsedResult): void;
```

**Parameters**

`result`: The parsed result.
