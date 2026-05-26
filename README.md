# 토론 의견 수집 앱

고등학교 2학년 대상 | 2022 개정 교육과정 「교육의 이해」 수업 활동

---

## 시작 전 설정

### 1. Supabase 테이블 생성

Supabase → SQL Editor에 아래 SQL 전체를 붙여넣고 실행합니다.

```sql
-- debate_records 테이블 생성
CREATE TABLE IF NOT EXISTS debate_records (
  id           uuid        PRIMARY KEY DEFAULT gen_random_uuid(),
  created_at   timestamptz NOT NULL DEFAULT now(),
  topic        text        NOT NULL,
  school_level text        NOT NULL,
  student_name text        NOT NULL,
  stance       text        NOT NULL,
  reason       text,
  evidence     text,
  counter      text,
  learned      text
);

-- RLS 활성화
ALTER TABLE debate_records ENABLE ROW LEVEL SECURITY;

-- anon 사용자 INSERT 허용
CREATE POLICY "anon_insert" ON debate_records
  FOR INSERT TO anon WITH CHECK (true);

-- anon 사용자 SELECT 허용
CREATE POLICY "anon_select" ON debate_records
  FOR SELECT TO anon USING (true);
```

### 2. config.js 설정

`config.js`의 플레이스홀더를 실제 값으로 교체합니다.

```js
const SUPABASE_URL      = 'https://xxxxxx.supabase.co';   // Project URL
const SUPABASE_ANON_KEY = 'eyJhbGciOiJIUzI1NiIs...';     // anon key
```

> **주의**: `config.js`는 `.gitignore`에 포함되어 있으므로 GitHub에 올라가지 않습니다.

---

## GitHub Pages 배포

```bash
git init
git add index.html README.md .gitignore
git commit -m "init"
git remote add origin https://github.com/<계정>/aiedu-dev01.git
git push -u origin main
```

GitHub 레포 → Settings → Pages → Source: `main` 브랜치 `/root`

---

## 파일 구조

```
aiedu-dev01/
├── index.html   ← 단일 파일 앱 (설정 / 학생 입력 / 전체 조회)
├── config.js    ← Supabase 연결 정보 (gitignore)
├── .gitignore
└── README.md
```
