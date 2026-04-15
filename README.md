# LAB 4 - PhotoPipe Function App

Event-driven image processing application built with Azure Functions, Event Grid, and Azure Storage.

## Demo link
[PhotoPipe Demo](https://youtu.be/sMUzxcRRTlo)

## Overview

This project contains multiple Azure Functions that handle image uploads and event processing:
- **process-image**: Event Grid trigger that processes uploaded images and writes metadata
- **audit-log**: Event Grid trigger that logs all upload events to Table Storage
- **get-results**: HTTP trigger that returns all processed image metadata
- **get-audit-log**: HTTP trigger that returns all audit log entries
- **health**: HTTP trigger for deployment verification

## Prerequisites

- Python 3.12+
- Azure Functions Core Tools
- Git

## Setup Instructions

### 1. Clone and Navigate to Project
```bash
git clone <repository-url>
cd CST8917-lab4
```

### 2. Create and Activate Virtual Environment
```bash
python -m venv .venv
.venv\Scripts\Activate.ps1  # Windows PowerShell
# or
source .venv/bin/activate  # macOS/Linux
```

### 3. Install Dependencies
```bash
python -m pip install -r requirements.txt
```

### 4. Configure Local Settings
The `local.settings.json` file contains the connection string.
No additional configuration needed for local development.

### 5. Start Local Storage Emulator
```bash
azurite  # Starts local Azure Storage emulator
```

### 6. Start the Functions Host
```bash
func host start
```

The functions will be available at `http://localhost:7071`

## Testing

### HTTP Endpoints

- **Health Check**: `GET http://localhost:7071/api/health`
- **Get Results**: `GET http://localhost:7071/api/get-results`
- **Get Audit Log**: `GET http://localhost:7071/api/get-audit-log`

### Test Files
Use `test-function.http` for making HTTP requests to the local functions.

## Project Structure

```
├── function_app.py        # Main Azure Functions definitions
├── client.html            # Web client interface
├── requirements.txt       # Python dependencies
├── host.json              # Functions host configuration
├── local.settings.json    # Local development settings
├── test-function.http     # HTTP test requests
└── README.md              # This file
```

## Dependencies

- `azure-functions`: Azure Functions Python SDK
- `azure-storage-blob`: Azure Blob Storage client
- `azure-data-tables`: Azure Table Storage client

## Storage

Local development uses **Azurite** for storage emulation:
- Blobs are stored in `__blobstorage__/`
- Tables metadata in `__azurite_db_*.json` files

## Next Steps

1. Upload images through the web client (`client.html`)
2. Trigger Event Grid events to process images
3. Retrieve results via the HTTP endpoints
4. Review audit logs in Table Storage

## References

- [Azure Functions Documentation](https://docs.microsoft.com/azure/azure-functions/)
- [Azure Storage Emulator (Azurite)](https://github.com/Azure/Azurite)
- [Event Grid Documentation](https://docs.microsoft.com/azure/event-grid/)
