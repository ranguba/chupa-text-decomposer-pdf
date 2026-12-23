# News

## 1.1.4: 2026-12-23

### Fixes

  * Fixed a memory leak. Memory used by PDF wasn't freed until GC.

    * Memory usage kept increasing in a long-running process such as
      ChupaText HTTP server.

    * Reported by Kuniharu AKAHANE

      * GH-6

  * Fixed a bug that file descriptors and a temporary file were
    leaked until GC.

    * They kept increasing in a long-running process such as
      ChupaText HTTP server.

    * Reported by Kuniharu AKAHANE

      * GH-6

### Thanks

  * Kuniharu AKAHANE

## 1.1.3: 2026-12-11

### Improvements

  * Changed to raise `ChupaText::InvalidDataError` on invalid
    PDF. It was just logged. So callers couldn't distinguish it from
    empty text.

## 1.1.2: 2026-11-20

### Improvements

  * Suppressed a frozen string literal warning with Ruby 3.4 or
    later.

## 1.1.1: 2019-03-04

### Improvements

  * Improved log handling from Poppler.

## 1.1.0: 2019-03-03

### Improvements

  * Changed to use log instead of exception for invalid PDF.

  * Reduced memory usage.

## 1.0.8: 2019-03-03

### Improvements

  * Reduced memory usage.

## 1.0.7: 2019-02-27

### Improvements

  * Added support for `String` path.

## 1.0.6: 2019-02-27

### Improvements

  * Added support for the latest poppler gem.

## 1.0.5: 2017-07-12

### Improvements

  * Supported screenshot.

## 1.0.4: 2017-07-05

### Improvements

  * Supported content based detection for no extension input.

## 1.0.3: 2017-05-02

### Improvements

  * Improved PDF data detection.

  * Supported source data attributes.

## 1.0.2: 2014-02-18

### Improvements

  * Supported encrypted PDF. Use `:password` option.

## 1.0.1: 2014-02-16

### Improvements

  * Added a new line between pages.

## 1.0.0: 2014-01-05

The first release!!!
