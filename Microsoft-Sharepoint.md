
# Documentation

#### 📥 Installation

```bash
npm install kas-on-cloud
```

### 🛠️ Usage
#### 🔐 Prerequisites

- A valid OAuth 2.0 Access Token
- Your tenant name (e.g., mytenant)
- The site name (e.g., mySite)
- Files to upload as Buffer

#### 📄 Upload a Single File
```
import { uploadToSharePoint } from "kas-on-cloud";

const sharepointUrl = await uploadToSharePoint(
  accessToken,
  "mytenant",
  "mySite",
  "myFile.txt",
  Buffer.from("Hello, SharePoint!"),
  true,
  "MyFolder"
);
```
#### 📁 Upload Multiple Files
```
import { multiUploadToSharepoint } from "kas-on-cloud";

const files = [
  { fileName: "file1.txt", fileContent: Buffer.from("File 1") },
  { fileName: "file2.txt", fileContent: Buffer.from("File 2") },
];

const result = await multiUploadToSharepoint(
  accessToken,
  "mytenant",
  "mySite",
  files,
  true,
  "MyFolder/SubFolder"
);
```
#### 🧹 Clear Cache
```
import { clearCache } from "kas-on-cloud";

clearCache(); // Clears cached site and library IDs
```
### 📌 Notes