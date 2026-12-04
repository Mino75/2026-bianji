# 📝 Bianji (编辑器)

🌐 Bianji, from 编辑器 (*biānjíqì*, “editor”), is a Node.js / Express console for managing content and media across remote publishers.

## 🚀 Usage

```bash
npm install express multer
APP_NAME=Bianji HOST=127.0.0.1 node server.js
```

1. 🌍 Open [http://localhost:3000](http://localhost:3000).
2. 🔑 Configure a publisher: label, base URL, content type and API key.
3. 💾 Save the configuration in your browser and open the publisher.
4. 📝 Switch between **Items** and **Media**.

## ⚙️ Workflow

- 💾 **Persistence:** Stores publisher configurations and API keys in browser `localStorage`; no database.
- 🔀 **Proxy:** Converts browser requests into remote `GET`, `POST`, `PUT` and `DELETE` API calls.
- 🔐 **Authentication:** Forwards API keys via the `x-admin-password` header.
- 🧹 **Normalization:** Validates URLs, normalizes slugs and content types, trims metadata and converts tags into arrays.
- 📝 **Items:** Lists, reads, creates, updates and deletes HTML content and metadata.
- 📥 **JSON import:** Loads item files into the editor; Save or Create publishes them.
- 👁️ **HTML preview:** Renders HTML in an iframe with a 250 ms debounce after edits.
- 🖼️ **Media:** Lists, uploads, renames, deletes, previews and copies media URLs.
- 📦 **Uploads:** Buffers files in memory with Multer and forwards multipart requests.
- 🛡️ **Validation:** Rejects invalid media filenames and file extension changes.
- 📊 **Errors:** Forwards remote HTTP status codes and displays operation results.

## 🔌 API

| Resource | Remote endpoint | Methods |
|---|---|---|
| 📝 Items | `/api/{type}/items` | `GET`, `POST`, `PUT`, `DELETE` |
| 🖼️ Media | `/api/assets/media` | `GET`, `POST`, `PUT`, `DELETE` |

💓 Health check: `GET /health`

## 🔧 Configuration

| Variable | Default |
|---|---|
| `HOST` | `0.0.0.0` |
| `PORT` | `3000` |
| `APP_NAME` | `LocalPublisherConsole` |
| `STYLE_FILE` | `styles.css` (server directory) |
| `REQUEST_TIMEOUT_MS` | `30000` (30 s) |
| `MAX_BODY_SIZE` | `25mb` |
| `MAX_UPLOAD_SIZE_BYTES` | `52428800` (50 MiB) |

## ⚠️ Limitations

- 🖥️ Requires Node.js 18+ with native `fetch`, `FormData` and `Blob`.
- 🔓 No console authentication; restrict access and use HTTPS for remote publishers.
- 🔑 API keys are stored unencrypted in browser storage.
- ⚠️ HTML previews execute scripts; only open trusted content.
- 📡 Requires publishers implementing the API endpoints above.

## 📜 License

[MIT](LICENSE)
