# TestPrinter - Android ESC/POS Printing Project

## Overview
TestPrinter is a lightweight Android POS application designed to demonstrate integration with ESC/POS thermal printers. The project specifically integrates with the **Senraise Printer SDK** to print transaction receipts and merchant copies.

## Key Features
- **Thermal Printing**: Generates and prints high-quality receipts using ESC/POS commands.
- **Rich Content Support**: Supports printing text (various alignments and styles), Barcodes (CODE128), and QR Codes.
- **Asynchronous Execution**: All printing operations are handled on a background thread to prevent UI blocking and ensure a smooth user experience.
- **Multi-Receipt Workflow**: Simultaneously generates and prints both a Standard Sale Receipt and a Card Payment Merchant Copy.

## Technical Stack
- **Languages**: Java 11
- **Platform**: Android (Min SDK 31)
- **Library**: `SrPrinter` (Senraise Printer SDK wrapped in a local `.aar` library).
- **Architecture**: Material Design 3 with Edge-to-Edge support.

## Core Components
### `MainActivity.java`
The primary activity that handles user interaction and coordinates the printing workflow:
- **`ExecutorService`**: Manages a single-thread executor for background processing.
- **`sampleReceipt()`**: Encapsulates the logic for creating a standard customer receipt including store header, itemized list, barcode, and QR code.
- **`cardPaymentReceipt()`**: Encapsulates the logic for creating a detailed card payment receipt with EMV data and signature lines.
- **`SrPrinter`**: The interface used to send raw ESC/POS byte arrays to the thermal printer hardware.

## Printing Workflow
1. User clicks the "Print" button.
2. The application initiates a background task via the `ExecutorService`.
3. Receipt byte arrays are generated using `ByteArrayOutputStream`.
4. The `SrPrinter` instance sends the data to the printer.
5. If an error occurs, the user is notified via a `Toast` message on the UI thread.

## Configuration & Setup

### 1. Add Device SDK
Copy the `printer-release.aar` library into your project's `app/libs` directory.

### 2. Configure Gradle
Ensure your `app/build.gradle` file is configured to include local `.aar` files:

```gradle
dependencies {
    // ... other dependencies
    implementation fileTree(dir: 'libs', include: ['*.aar'])
}
```

### 3. Usage in Code
The SDK is accessed via the `SrPrinter` singleton:

```java
SrPrinter.getInstance(context).printEpson(byteArray);
```

## Setup & Build
The project uses Gradle for dependency management and build automation.
- **Build Command**: `./gradlew assembleDebug`
