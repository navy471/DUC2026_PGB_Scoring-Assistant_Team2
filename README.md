# DUC2026 PGB Scoring Assistant

ប្រព័ន្ធគ្រប់គ្រងសិស្ស ការប្រឡង និងពិន្ទុ ដែលជួយអានលេខសម្គាល់សិស្ស និងពិន្ទុពីសន្លឹកប្រឡងដោយ OCR ហើយអនុញ្ញាតឱ្យគ្រូពិនិត្យ និងបញ្ជាក់លទ្ធផលមុនបញ្ចូលទៅក្នុង Gradebook។

> **សំខាន់៖** លទ្ធផល OCR គ្រាន់តែជាការណែនាំប៉ុណ្ណោះ។ សូមផ្ទៀងផ្ទាត់លេខសម្គាល់ និងពិន្ទុដោយមនុស្សមុនចុចបញ្ជាក់ ឬ Sync។

## មុខងារសំខាន់ៗ

- ចុះឈ្មោះ និងចូលប្រើប្រព័ន្ធតាមគណនីគ្រូ និងអ្នកគ្រប់គ្រង។
- គ្រប់គ្រងសិស្ស និងនាំចូលបញ្ជីសិស្សពីឯកសារ ឬ Google Sheets។
- គ្រប់គ្រងមុខវិជ្ជា ថ្នាក់ និង Assessment។
- Upload សន្លឹកប្រឡងជាកញ្ចប់ និងតាមដានដំណើរការ OCR។
- ប្រើ Gemini Vision ជាជម្រើសសម្រាប់អានអក្សរដៃ; ប្រើ Tesseract ជា fallback នៅពេល Gemini មិនបានកំណត់ ឬមិនដំណើរការ។
- ផ្គូផ្គងលេខកូដ និងឈ្មោះដែលបានអានជាមួយបញ្ជីសិស្ស។
- ពិនិត្យ និងកែសម្រួលលទ្ធផលដែលមាន confidence ទាប ឬមិនស្គាល់សិស្ស។
- បញ្ជាក់ពិន្ទុ និង Sync ទៅ Gradebook; មើលរបាយការណ៍ និង export ពិន្ទុ។
- គ្រប់គ្រងអ្នកប្រើប្រាស់ ការកំណត់ និងសំណើចែករំលែកទិន្នន័យ។

## របៀបដំណើរការទិន្នន័យ

1. បង្កើត ឬនាំចូលបញ្ជីសិស្ស និងបង្កើតមុខវិជ្ជា/Assessment។
2. Upload សន្លឹកប្រឡង និងជ្រើស Assessment ត្រឹមត្រូវ។
3. OCR ព្យាយាមអានលេខសម្គាល់សិស្ស ឈ្មោះ និងពិន្ទុ។ ប្រព័ន្ធអាចបម្លែងពិន្ទុប្រភាគ ដូចជា `16.8/60` ទៅជាភាគរយ `28/100`។
4. ប្រព័ន្ធផ្គូផ្គងលេខសម្គាល់/ឈ្មោះទៅបញ្ជីសិស្ស និងបង្ហាញ confidence និងសញ្ញាព្រមាន។
5. គ្រូពិនិត្យ កែតម្រូវ និងចុច **Confirm & Sync** ដើម្បីរក្សាទុកពិន្ទុ។

Gemini confidence មិនមែនជាការធានាភាពត្រឹមត្រូវទេ។ រូបភាពព្រិល ការសរសេរដោយដៃ និងបញ្ជីសិស្សមិនពេញលេញអាចបណ្ដាលឱ្យ OCR ឬការផ្គូផ្គងខុស។

## បច្ចេកវិទ្យា

- **Frontend:** React, TypeScript, Vite, Tailwind CSS, Axios
- **Backend:** Node.js, NestJS, TypeScript
- **Database/ORM:** PostgreSQL, Prisma
- **OCR:** Google Gemini API (ជាជម្រើស), Tesseract.js, Sharp, Jimp
- **ដាក់ប្រើលើ Cloud:** មាន Vercel configuration សម្រាប់ Frontend; Backend អាចដាក់លើ Render ឬ Node.js host ផ្សេង។

## រចនាសម្ព័ន្ធ Repository

```text
.
├── backend/
│   ├── prisma/          # Prisma schema, migrations និង seed
│   ├── src/              # NestJS modules, API និង OCR
│   └── uploads/          # ឯកសារស្កេនដែលរក្សាទុកក្នុង disk
├── frontend/
│   └── src/              # React pages, components និង contexts
├── run-all.ps1           # បើក Backend និង Frontend ក្នុង PowerShell
└── vercel.json           # Vercel build configuration សម្រាប់ Frontend
```

## តម្រូវការមុនដំឡើង

- Node.js **22 LTS** និង npm។
- PostgreSQL ដែលអាចភ្ជាប់បាន (ឧទាហរណ៍ Supabase)។
- Gemini API key ប្រសិនបើចង់ប្រើ Gemini OCR; បើមិនមាន ប្រព័ន្ធប្រើ Tesseract fallback។

## ដំណើរការក្នុង Local Development

### 1. កំណត់ Backend

បើក PowerShell នៅ root របស់ repository៖

```powershell
Set-Location .\backend
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
npm ci
```

កែ `backend/.env` ដោយដាក់ connection string ផ្ទាល់ខ្លួន៖

```dotenv
DATABASE_URL="postgresql://<USER>:<PASSWORD>@<POOLER_HOST>:6543/<DATABASE>?pgbouncer=true"
DIRECT_URL="postgresql://<USER>:<PASSWORD>@<DIRECT_OR_SESSION_POOLER_HOST>:5432/<DATABASE>"
GEMINI_API_KEY=<YOUR_GEMINI_API_KEY>
PORT=3001
```

- `DATABASE_URL` ប្រើសម្រាប់ការភ្ជាប់របស់កម្មវិធី។
- `DIRECT_URL` ប្រើដោយ Prisma សម្រាប់ migration។ ប្រើ connection ដែលអាចឈានដល់ពីម៉ាស៊ីន/host ដែលដំណើរការ migration។
- `GEMINI_API_KEY` ជាជម្រើស។ កុំដាក់ key ពិតក្នុង Git ឬចែករំលែកវា។
- នៅលើ hosting ដូចជា Render សូមទុកឱ្យ platform កំណត់ `PORT` ដោយស្វ័យប្រវត្តិ។
- បើ password មានតួអក្សរពិសេសក្នុង URL ត្រូវ URL-encode វា។

បង្កើត Prisma Client និងអនុវត្ត migrations៖

```powershell
npx prisma generate
npx prisma migrate status
npx prisma migrate deploy
```

បើ `migrate status` បង្ហាញ `P1001`, ពិនិត្យ hostname, port, ការអនុញ្ញាត network និង `DIRECT_URL` នៅក្នុង Supabase។ កុំដាក់ database password ឬ API key ក្នុងសារ error ឬ Git។

ចាប់ផ្ដើម Backend៖

```powershell
npm run start:dev
```

Backend ប្រើ port `3001` ជា default ហើយបង្ហាញអាសយដ្ឋានក្នុង terminal។ អ្នកអាចបើក `http://localhost:3001` ដើម្បីពិនិត្យថា API ឆ្លើយតប។

### 2. កំណត់ និងចាប់ផ្ដើម Frontend

បើក PowerShell ថ្មីនៅ root របស់ repository៖

```powershell
Set-Location .\frontend
npm ci
```

Frontend ប្រើ `http://localhost:3001` ជា API URL លំនាំដើម។ បើចង់កំណត់ដោយខ្លួនឯង បង្កើត `frontend/.env.local`៖

```dotenv
VITE_API_URL=http://localhost:3001
```

ចាប់ផ្ដើម Vite៖

```powershell
npm run dev
```

បើកអាសយដ្ឋានដែល Vite បង្ហាញក្នុង terminal (ជាទូទៅ `http://localhost:5173`)។

### ចាប់ផ្ដើមសេវាទាំងពីរដោយ script

ពី PowerShell នៅ root របស់ repository៖

```powershell
.\run-all.ps1
```

Script នេះបើក Backend និង Frontend ក្នុង PowerShell windows ដាច់ដោយឡែក។ ត្រូវកំណត់ `backend/.env` មុនប្រើ។

## Commands សម្រាប់ Build, Test និង Lint

រត់ command ក្នុងថតសេវាដែលត្រូវការ។

### Backend

```powershell
npm run build
npm test
npm run test:e2e
npm run lint
```

### Frontend

```powershell
npm run build
npm run lint
```

## Environment Variables

| Variable | ត្រូវការ? | គោលបំណង |
| --- | --- | --- |
| `DATABASE_URL` | ត្រូវការ | PostgreSQL connection សម្រាប់កម្មវិធី |
| `DIRECT_URL` | ត្រូវការ | PostgreSQL connection សម្រាប់ Prisma migrations |
| `GEMINI_API_KEY` | ជាជម្រើស | បើក Gemini OCR; បើគ្មាន ប្រើ Tesseract fallback |
| `PORT` | ជាជម្រើស | Port របស់ Backend; local default គឺ `3001` ហើយ hosting អាចកំណត់ដោយខ្លួនឯង |
| `VITE_API_URL` | ជាជម្រើស | API base URL របស់ Frontend; local default គឺ `http://localhost:3001` |

`GEMINI_API_KEY` ត្រូវដាក់តែក្នុង Backend environment ប៉ុណ្ណោះ។ នៅពេល Gemini OCR ដំណើរការ រូបភាពសន្លឹកប្រឡងត្រូវបានផ្ញើទៅ Google API ដើម្បីវិភាគ។ សូមពិនិត្យគោលការណ៍ឯកជនភាព និងការអនុញ្ញាតប្រើទិន្នន័យសិស្សរបស់ស្ថាប័នមុនបើកមុខងារនេះ។

## Database និងការរក្សាទុកឯកសារ

Prisma schema មាន models សម្រាប់ User, Student, Subject, Assessment, ScanBatch, ScannedPaper, RecognizedResult, Grade, VerificationLog និង DataShareRequest។ Migration files ស្ថិតនៅ `backend/prisma/migrations`។

ឯកសារស្កេនបច្ចុប្បន្នត្រូវបានរក្សាទុកក្នុង `backend/uploads` លើ disk របស់ Backend។ Filesystem របស់ hosting ខ្លះអាចត្រូវបានលុបពេល deploy ឬ restart។ សម្រាប់ production សូមភ្ជាប់ persistent disk ទៅថតនេះ ឬប្ដូរទៅ object storage មុនរក្សាទុកឯកសារសំខាន់ៗ។

## Deployment

### Frontend — Vercel

Repository មាន [Vercel configuration](./vercel.json) រួចហើយ។

1. ភ្ជាប់ repository ទៅ Vercel និងកំណត់ project root ជា repository root។
2. កំណត់ environment variable `VITE_API_URL` ជា public base URL របស់ Backend (គ្មាន path ដូចជា `/auth`)។
3. Build/output settings ប្រើតាម `vercel.json`; បន្ទាប់ពីប្ដូរ `VITE_API_URL` ត្រូវ redeploy Frontend។

### Backend — Render ឬ Node.js host

ឧទាហរណ៍ settings សម្រាប់ Render៖

- **Root Directory:** `backend`
- **Build Command:** `npm ci && npx prisma generate && npm run build`
- **Start Command:** `npm run start:prod`
- **Environment:** កំណត់ `DATABASE_URL`, `DIRECT_URL` និង `GEMINI_API_KEY` (បើប្រើ Gemini) ក្នុង dashboard របស់ hosting។

មុន deploy migration ថ្មី សូមសាក `npx prisma migrate status` ហើយដំណើរការ `npx prisma migrate deploy` ពី environment ដែលអាចភ្ជាប់ `DIRECT_URL` បាន។ កុំដាក់ secrets ក្នុង Vercel frontend variables ឬ source code។

មុនបើកសម្រាប់សាធារណៈ សូមកំណត់ CORS ឱ្យអនុញ្ញាតតែ domain របស់ Frontend និងរៀបចំ persistent storage សម្រាប់ uploads។ កុំសន្មត់ថាឯកសារដែលដាក់លើ disk បណ្ដោះអាសន្ននឹងនៅសល់ក្រោយ redeploy។

## សុវត្ថិភាព និងការផ្ទៀងផ្ទាត់

- កុំ commit `backend/.env` ឬ `frontend/.env.local`។ ប្រើ environment variables របស់ hosting សម្រាប់ production។
- កុំប្រើ demo password ឬ credentials ពីឯកសារសាធារណៈ។ បង្កើតគណនីផ្ទាល់ខ្លួន និងប្រើ password ខ្លាំង។
- ពិនិត្យលេខសម្គាល់ និងពិន្ទុ OCR ដោយដៃមុនបញ្ជាក់។ Confidence score មិនធានាភាពត្រឹមត្រូវទេ។
- រក្សាសោ Gemini សម្ងាត់ និងពិនិត្យការអនុញ្ញាតផ្ញើរូបភាពសន្លឹកប្រឡងទៅសេវាខាងក្រៅ។

## License

Repository នេះមិនបានកំណត់ license សម្រាប់ការប្រើប្រាស់ ឬចែកចាយទេ។ សូមទាក់ទងម្ចាស់ repository មុនយកទៅប្រើ ឬចែកចាយបន្ត។
