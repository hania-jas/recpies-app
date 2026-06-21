# Recipes App — Konfiguracja i opis projektu

## Ogólny opis

Aplikacja webowa do przeglądania przepisów kulinarnych. Składa się z dwóch warstw:

- **Frontend** — React + TypeScript (Vite), SPA z chronionym dostępem
- **Backend** — Strapi v4 (headless CMS) z SQLite

---

## Architektura

```
recpies-app/
├── src/                   # Frontend (React + TypeScript)
│   ├── api/               # Axios instance + requesty HTTP
│   ├── app/               # Root komponent App.tsx, routing, AuthContext
│   ├── components/        # Komponenty wielokrotnego użytku
│   ├── contexts/          # AuthContext (useReducer)
│   ├── enums/             # Stałe: kolory, ścieżki, klucze LS itp.
│   ├── hooks/             # useAuth, useFormik, useLocalStorage
│   ├── models/            # Typy/interfejsy API i wewnętrzne
│   ├── reducers/          # authReducer (SignIn / SignOut)
│   ├── theme/             # styled-components: global style, fonty
│   ├── translations/      # i18n: en.json, pl.json
│   ├── types/             # Aliasy typów
│   └── views/             # Widoki: Home, SignIn, NotFound
└── backend/               # Backend Strapi v4
    ├── config/            # server, database, admin, middlewares, api
    └── src/api/recipie/   # Kolekcja "Recipie" (schema, controller, route, service)
```

---

## Frontend

### Stack technologiczny

| Biblioteka              | Wersja   | Rola                                  |
|-------------------------|----------|---------------------------------------|
| React                   | 19.x     | UI                                    |
| TypeScript              | 5.x      | Typowanie                             |
| Vite                    | 6.x      | Bundler / dev server                  |
| React Router DOM        | 7.x      | Routing SPA                           |
| styled-components       | 6.x      | Stylowanie CSS-in-JS                  |
| Axios                   | 1.x      | Klient HTTP                           |
| TanStack React Query    | 5.x      | Mutacje / cache zapytań               |
| Formik + Yup            | 2.x / 1.x | Formularze + walidacja               |
| i18next + react-i18next | 24.x     | Internacjonalizacja (EN / PL)         |
| react-icons             | 5.x      | Ikony                                 |

### Zmienne środowiskowe

| Zmienna            | Domyślna | Opis                          |
|--------------------|----------|-------------------------------|
| `VITE_APP_API_URL` | `/api`   | Bazowy URL backendu Strapi    |

Plik: [src/appConfig.ts](src/appConfig.ts)

### Routing

| Ścieżka  | Widok        | Ochrona                                              |
|----------|--------------|------------------------------------------------------|
| `/`      | `HomeView`   | Wymaga zalogowania → redirect do `/login`            |
| `/login` | `SignInView` | Niedostępna po zalogowaniu → redirect do `/`         |
| `*`      | `NotFoundView` | Publiczna                                          |

Logika ochrony: [src/components/protectedRoute/protectedRoute.component.tsx](src/components/protectedRoute/protectedRoute.component.tsx)

### Autentykacja

Przepływ:

1. Użytkownik wypełnia formularz logowania (`identifier` + `password`)
2. `useMutation` wywołuje `POST /auth/local` (Strapi endpoint)
3. Po sukcesie: `useAuth().signIn(user, jwt)` → dispatches `AuthReducerAction.SignIn`
4. `authReducer` aktualizuje stan `{ userData, token }`
5. Stan jest persystowany w `localStorage` pod kluczem `authData`
6. Token JWT trafia do nagłówka `Authorization: Bearer <token>` w instancji Axios

Wylogowanie: `useAuth().signOut()` → `AuthReducerAction.SignOut` → czyści stan i localStorage.

Pliki:
- [src/hooks/useAuth.hook.ts](src/hooks/useAuth.hook.ts)
- [src/reducers/auth.reducer.ts](src/reducers/auth.reducer.ts)
- [src/contexts/authContext.context.ts](src/contexts/authContext.context.ts)

### API

Instancja Axios: [src/api/api.ts](src/api/api.ts) — inicjalizuje token z localStorage przy starcie.

Dostępne requesty:

| Funkcja           | Metoda | Endpoint       | Opis                    |
|-------------------|--------|----------------|-------------------------|
| `loginRequest`    | POST   | `/auth/local`  | Logowanie użytkownika   |
| `getRecipiesList` | GET    | `/recipies`    | Lista przepisów         |

### Internacjonalizacja

Domyślny język: `en`. Obsługiwane języki: `en`, `pl`.  
Przełącznik języka dostępny na widoku Home.

Pliki tłumaczeń:
- [src/translations/en.json](src/translations/en.json)
- [src/translations/pl.json](src/translations/pl.json)

### Motywy i style

Paleta kolorów (`Color` enum):

| Nazwa         | Hex        |
|---------------|------------|
| Coral         | `#FD6050`  |
| Green         | `#65CC5E`  |
| White         | `#FFFFFF`  |
| AlmostBlack   | `#3E2B2F`  |
| Gray          | `#CBC7BE`  |
| Cream         | `#F8F5F5`  |

Fonty własne: `monopola_script.ttf`, `worldwide_bold.ttf`

---

## Backend (Strapi v4)

### Stack

| Element     | Wersja / Wartość                    |
|-------------|-------------------------------------|
| Strapi      | 4.3.8                               |
| Node.js     | 14.19.1 – 16.x                      |
| Baza danych | SQLite (`better-sqlite3 7.4.6`)     |
| Plik DB     | `backend/.tmp/data.db` (domyślny)   |

### Pluginy Strapi

- `@strapi/plugin-users-permissions` — zarządzanie użytkownikami i JWT
- `@strapi/plugin-i18n` — internacjonalizacja treści

### Model danych — Recipie

Kolekcja: `recipies`

| Pole       | Typ          | Szczegóły                                        |
|------------|--------------|--------------------------------------------------|
| `title`    | string       | Tytuł przepisu                                   |
| `image`    | media        | Pojedyncze zdjęcie / plik                        |
| `content`  | richtext     | Treść przepisu (Markdown/HTML)                   |
| `category` | enumeration  | `breakfast`, `lunch`, `dessert`, `dinner`        |

Opcja draft/publish aktywna.

Schema: [backend/src/api/recipie/content-types/recipie/schema.json](backend/src/api/recipie/content-types/recipie/schema.json)

### Endpointy REST (Strapi domyślne)

| Metoda | Ścieżka             | Opis                     |
|--------|---------------------|--------------------------|
| POST   | `/api/auth/local`   | Logowanie, zwraca JWT    |
| GET    | `/api/recipies`     | Lista przepisów          |
| GET    | `/api/recipies/:id` | Pojedynczy przepis       |

---

## Uruchamianie lokalne

### Frontend

```bash
npm install
npm run dev        # dev server: http://localhost:5173
npm run build      # produkcyjny build do /dist
npm run lint       # ESLint
```

### Backend

```bash
cd backend
npm install
npm run develop    # Strapi dev server: http://localhost:1337
```

### Docker (frontend)

```bash
docker build -t recpies-app .
docker run -p 80:80 recpies-app
```

Dockerfile buduje frontend przez Vite i serwuje przez Nginx.

---

## Zmienne środowiskowe backendu

Przykładowy plik: [backend/.env.example](backend/.env.example)

Konfiguracja bazy danych w: [backend/config/database.js](backend/config/database.js)  
Zmienna środowiskowa `DATABASE_FILENAME` nadpisuje domyślną ścieżkę `.tmp/data.db`.

---

## Testy

Framework: `@testing-library/react` + `@types/jest`

Istniejące testy:
- [src/components/button/button.test.tsx](src/components/button/button.test.tsx)
- [src/components/input/input.test.tsx](src/components/input/input.test.tsx)

---

## Znane TODO / braki

- Brak obsługi błędów w mutacji logowania (`onError` w `signIn.view.tsx` jest puste)
- `getRecipiesList` jest zdefiniowane w API, ale nie używane w żadnym widoku (HomeView jeszcze nie pobiera przepisów)
- Dockerfile używa przestarzałego Node 12 — należy zaktualizować
- Brak testów dla widoków i hooków
