# CS_403_AA Project

Full-stack application với React (Frontend) và Express (Backend).

## Cấu trúc Project

```
CS_403_AA/
├── FE/          # Frontend - React + Vite
└── BE/          # Backend - Express.js
```

## Setup

### Backend (BE)

1. Di chuyển vào thư mục BE:
```bash
cd BE
```

2. Cài đặt dependencies:
```bash
npm install
```

3. Tạo file `.env` từ `.env.example`:
```bash
# Windows PowerShell
Copy-Item .env.example .env

# Hoặc tạo thủ công file .env với nội dung:
# PORT=5000
# NODE_ENV=development
```

4. Chạy server development:
```bash
npm run dev
```

Server sẽ chạy tại: `http://localhost:5000`

### Frontend (FE)

1. Di chuyển vào thư mục FE:
```bash
cd FE
```

2. Cài đặt dependencies:
```bash
npm install
```

3. Chạy development server:
```bash
npm run dev
```

Frontend sẽ chạy tại: `http://localhost:3000`

## Technologies

### Frontend
- React 19
- Vite
- Axios
- React Router DOM

### Backend
- Express.js
- CORS
- dotenv
- Nodemon (dev)

## Scripts

### Backend
- `npm start` - Chạy production server
- `npm run dev` - Chạy development server với nodemon

### Frontend
- `npm run dev` - Chạy development server
- `npm run build` - Build cho production
- `npm run preview` - Preview production build

## API Endpoints

- `GET /` - Welcome message
- `GET /api/health` - Health check

