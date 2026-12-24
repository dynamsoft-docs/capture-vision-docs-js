---
layout: default-layout
title: Interface CapturedResult - Dynamsoft Core Module JS Edition API Reference
description: This page shows the JS edition of the interface CapturedResult in Dynamsoft Core Module.
keywords: captured result, JS
needAutoGenerateSidebar: true
needGenerateH3Content: true
noTitleIndex: true
ignore: true
---

# CapturedResult

The `CapturedResult` interface describes the basic structure of a result object returned by Dynamsoft Capture Vision Router.

> NOTE: 
> 
> Depending on the functional module that generated the result item, the interface may vary:
> 
> * dynamsoft-barcode-reader: [DecodedBarcodesResult](https://www.dynamsoft.com/barcode-reader/docs/web/programming/javascript/api-reference/interfaces/decoded-barcodes-result.html)
> * dynamsoft-label-recognizer: [RecognizedTextLinesResult](https://www.dynamsoft.com/label-recognition/docs/web/programming/javascript/api-reference/interfaces/recognized-textlines-result.html)
> * dynamsoft-document-normalizer: [ProcessedDocumentResult](https://www.dynamsoft.com/document-normalizer/docs/web/programming/javascript/api-reference/interfaces/processed-document-result.html)
> * dynamsoft-code-parser: [ParsedResult](https://www.dynamsoft.com/code-parser/docs/web/programming/javascript/api-reference/interfaces/parsed-result.html)

```typescript
interface CapturedResult extends CapturedResultBase {
    items: Array<CapturedResultItem>;
    decodedBarcodesResult?: DecodedBarcodesResult;
    recognizedTextLinesResult?: RecognizedTextLinesResult;
    processedDocumentResult?: ProcessedDocumentResult;
    parsedResult?: ParsedResult;
}
```

## originalImageHashId

The hash ID of the original image.

## originalImageTag

The tag associated with the original image.

## items

An array of [CapturedResultItem](./captured-result-item.md) objects representing the captured result items.

## decodedBarcodesResult

The decoded barcode results within the original image.

## recognizedTextLinesResult

The recognized text line results within the original image.

## processedDocumentResult

The processed document results within the original image.

## parsedResult

The parsed results within the original image.

## errorCode

Error code associated with the capture result.

## errorString

Error string providing details about the error.
