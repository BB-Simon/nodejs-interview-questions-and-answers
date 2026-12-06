# Question 31: How do you handle file uploads in a Node.js API safely and efficiently?

**Difficulty:** Intermediate

---

## Answer

File uploads are usually sent as **`multipart/form-data`**, where the request body contains several **parts** (form fields and files) separated by a boundary string. `express.json()` can't parse this; you need a multipart parser:

- **Multer** — Express middleware built on `busboy`; stores files in memory or on disk.
- **Busboy** — low-level streaming parser (most control, lowest memory).
- **Formidable** — another popular parser.
- Fastify: `@fastify/multipart`.

### Storage strategies

| Strategy | Description | Use when |
| --- | --- | --- |
| **Memory storage** | Whole file in a Buffer | Small files only (avatars < 2 MB), with strict limits |
| **Disk storage** | Temp file on local disk | Simple setups; but local disk is lost on container restarts and not shared between instances |
| **Stream to object storage** | Pipe the upload directly to S3/GCS/Azure Blob | Production default for app-handled uploads |
| **Pre-signed URLs (direct upload)** | API issues a signed URL; client uploads **directly** to S3 | Large files, high volume — Node never touches the bytes |

### Security checklist

1. **Limit file size, number of files, and field sizes** — prevents memory/disk exhaustion.
2. **Validate file type by content (magic bytes)**, not just extension or the client-provided `Content-Type` (both can be faked).
3. **Generate your own file names** (UUIDs). Never use the client's file name as a path — **path traversal** (`../../etc/passwd`).
4. **Store outside the web root** / in object storage; don't serve uploads from your app's static folder.
5. **Serve user files with safe headers:** `Content-Disposition: attachment`, correct `Content-Type`, `X-Content-Type-Options: nosniff` — or from a separate domain — to prevent stored XSS (e.g., uploaded HTML/SVG).
6. **Scan for malware** (ClamAV or a cloud service) for user-shared files.
7. **Authorize** both upload and download.
8. **Strip metadata** from images (EXIF GPS data) when privacy matters; re-encode images with `sharp`.

---

## How it works

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Node.js API
    participant S3 as Object storage (S3)
    participant DB as Database

    Note over C,S3: Option A: stream through the API
    C->>API: POST /avatars (multipart/form-data)
    API->>API: busboy parses stream, checks size + magic bytes
    API->>S3: stream upload (multipart upload)
    API->>DB: save metadata (key, size, mime, owner)
    API-->>C: 201 { fileId }

    Note over C,S3: Option B: pre-signed URL (large files)
    C->>API: POST /uploads/intent { fileName, size, type }
    API->>API: authorize + validate
    API-->>C: { uploadUrl (expires 5 min), fileId }
    C->>S3: PUT file directly to uploadUrl
    S3-->>API: event notification (object created)
    API->>API: verify type/size, scan, mark file as ready
```

---

## Code Example

### Option A: Multer with memory storage + validation (small images)

```javascript
import express from 'express';
import multer from 'multer';
import sharp from 'sharp';
import { randomUUID } from 'node:crypto';
import { PutObjectCommand, S3Client } from '@aws-sdk/client-s3';

const s3 = new S3Client({ region: process.env.AWS_REGION });
const app = express();

const upload = multer({
  storage: multer.memoryStorage(),
  limits: { fileSize: 2 * 1024 * 1024, files: 1, fields: 5 }, // 2 MB, one file
});

const MAGIC = {
  'image/png': [0x89, 0x50, 0x4e, 0x47],
  'image/jpeg': [0xff, 0xd8, 0xff],
  'image/webp': [0x52, 0x49, 0x46, 0x46], // "RIFF" (plus "WEBP" at bytes 8-11)
};

function detectImageType(buffer) {
  return Object.entries(MAGIC).find(([, bytes]) => bytes.every((b, i) => buffer[i] === b))?.[0] ?? null;
}

app.post('/api/users/me/avatar', authenticate, upload.single('avatar'), async (req, res) => {
  if (!req.file) return res.status(400).json({ error: 'avatar file is required' });

  const detected = detectImageType(req.file.buffer);
  if (!detected) return res.status(415).json({ error: 'Only PNG, JPEG, or WebP images are allowed' });

  // Re-encode: normalizes format, strips EXIF metadata, neutralizes polyglot files
  const normalized = await sharp(req.file.buffer)
    .rotate()
    .resize(512, 512, { fit: 'cover' })
    .webp({ quality: 85 })
    .toBuffer();

  const key = `avatars/${req.user.id}/${randomUUID()}.webp`; // our own file name
  await s3.send(new PutObjectCommand({
    Bucket: process.env.UPLOAD_BUCKET,
    Key: key,
    Body: normalized,
    ContentType: 'image/webp',
  }));

  await userRepository.updateAvatar(req.user.id, key);
  res.status(201).json({ avatarKey: key });
});

// Multer errors (e.g. LIMIT_FILE_SIZE) -> friendly responses
app.use((err, req, res, next) => {
  if (err instanceof multer.MulterError) {
    const status = err.code === 'LIMIT_FILE_SIZE' ? 413 : 400;
    return res.status(status).json({ error: err.message, code: err.code });
  }
  next(err);
});
```

### Option B: Pre-signed URL for large files

```javascript
import { getSignedUrl } from '@aws-sdk/s3-request-presigner';
import { PutObjectCommand } from '@aws-sdk/client-s3';
import { z } from 'zod';

const intentSchema = z.object({
  fileName: z.string().max(255),
  contentType: z.enum(['application/pdf', 'video/mp4']),
  sizeBytes: z.number().int().positive().max(2 * 1024 ** 3), // 2 GB
});

app.post('/api/uploads/intent', authenticate, async (req, res) => {
  const { fileName, contentType, sizeBytes } = intentSchema.parse(req.body);
  const fileId = randomUUID();
  const key = `uploads/${req.user.id}/${fileId}`;

  const uploadUrl = await getSignedUrl(
    s3,
    new PutObjectCommand({ Bucket: process.env.UPLOAD_BUCKET, Key: key, ContentType: contentType, ContentLength: sizeBytes }),
    { expiresIn: 300 }, // 5 minutes
  );

  await fileRepository.create({ id: fileId, ownerId: req.user.id, key, originalName: fileName, status: 'pending' });
  res.status(201).json({ fileId, uploadUrl });
});
```

## Code Explanation

- **`multer.memoryStorage()` + `limits`** — the file is kept in memory, so strict limits are essential. Multer aborts with `LIMIT_FILE_SIZE` when exceeded.
- **Magic bytes check** inspects the first bytes of the actual content instead of trusting `req.file.mimetype` (which comes from the client).
- **`sharp` re-encoding** produces a clean WebP, auto-rotates based on EXIF, and drops metadata (like GPS coordinates). It also defeats "polyglot" files (valid image + hidden HTML/JS payload). `sharp` runs on native threads, not blocking the event loop.
- **Our own key** (`randomUUID`) prevents path traversal and file name collisions.
- **Error handler** translates `MulterError` codes into proper HTTP statuses (`413 Payload Too Large`).
- **Pre-signed URL:** the API validates the request and authorizes the user, then returns a short-lived URL that allows exactly one `PUT` with a specific content type and length. The client uploads directly to S3, so the Node.js server's bandwidth, memory, and event loop are unaffected. A storage event (or a confirm endpoint) later verifies the object and marks it `ready`.

---

## Real-World Example

A document-management SaaS initially accepted 500 MB uploads through Express with disk storage. Pods ran out of disk, uploads failed on deploys (ephemeral storage), and the API slowed down during big uploads. Moving to **pre-signed S3 uploads** with an S3 event → SQS → worker pipeline (virus scan, thumbnail generation, metadata extraction) solved all three problems.

---

## Interview Tip

- Mention **multipart/form-data**, a parser (**Multer/Busboy**), and **storage options**.
- List **security controls**: size limits, magic-byte validation, generated file names, safe serving headers, malware scanning, authorization.
- Recommend **pre-signed URLs** for large files — it shows you think about scalability.
