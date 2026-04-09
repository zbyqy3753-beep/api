# My API — Tasks & Tools

REST API מלא עם FastAPI + PostgreSQL + Docker

## מבנה הפרויקט

```
my-api/
├── app/
│   ├── main.py          ← נקודת הכניסה
│   ├── database.py      ← חיבור PostgreSQL
│   ├── models.py        ← טבלאות SQLAlchemy
│   ├── schemas.py       ← Pydantic validation
│   ├── crud.py          ← לוגיקת DB
│   └── routers/
│       ├── tasks.py     ← /tasks endpoints
│       └── tools.py     ← /tools endpoints
├── docker-compose.yml
├── Dockerfile
├── nginx.conf
├── .env                 ← ⚠️ שנה את הסיסמאות!
└── requirements.txt
```

## הפעלה על VPS

### דרישות מוקדמות
- Docker + Docker Compose מותקנים על ה-VPS

### שלבים

1. העלה את התיקייה ל-VPS:
   ```bash
   scp -r my-api/ user@YOUR_VPS_IP:/home/user/
   ```

2. התחבר ל-VPS:
   ```bash
   ssh user@YOUR_VPS_IP
   ```

3. ערוך את קובץ `.env` עם הסיסמאות שלך:
   ```bash
   cd my-api
   nano .env
   ```

4. ערוך את `nginx.conf` והחלף `your-domain.com` בדומיין שלך.

5. הפעל:
   ```bash
   docker compose up -d --build
   ```

6. בדוק:
   ```bash
   curl http://localhost/
   # {"status":"ok","docs":"/docs"}
   ```

## Endpoints

| Method | URL | תיאור |
|--------|-----|-------|
| GET | /tasks/ | כל המשימות |
| POST | /tasks/ | צור משימה |
| GET | /tasks/{id} | משימה לפי ID |
| PUT | /tasks/{id} | עדכן משימה |
| DELETE | /tasks/{id} | מחק משימה |
| GET | /tools/ | כל הכלים |
| POST | /tools/ | הוסף כלי |
| GET | /tools/{id} | כלי לפי ID |
| PUT | /tools/{id} | עדכן כלי |
| DELETE | /tools/{id} | מחק כלי |
| GET | /docs | Swagger UI |

## דוגמאות שימוש

### הוסף משימה
```bash
curl -X POST http://localhost/tasks/ \
  -H "Content-Type: application/json" \
  -d '{"title":"משימה ראשונה","priority":"גבוהה","assigned_to":"דנה"}'
```

### הוסף כלי
```bash
curl -X POST http://localhost/tools/ \
  -H "Content-Type: application/json" \
  -d '{"name":"Claude","url":"https://claude.ai","category":"AI","tags":["AI","צ'אט"],"is_free":false}'
```
