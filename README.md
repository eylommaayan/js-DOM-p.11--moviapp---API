



# Movie Search App — מדריך JS 

אפליקציית חיפוש סרטים בצד-לקוח שמביאה נתונים מ-TMDB (The Movie Database) ומציגה כרטיסי סרטים עם פוסטר, שם, ציון ותקציר נגלל. המדריך מת聚ד ב-JavaScript ובשימוש ב-API.

## מה ה-API עושה?

* **TMDB REST API** מחזיר נתוני סרטים כ-JSON.
* משתמשים בשני קצוות (endpoints):

  * **Discover (פופולריים):** `GET /discover/movie?sort_by=popularity.desc&api_key=...&page=1` — מחזיר רשימת סרטים ממוינת לפי פופולריות.
  * **Search:** `GET /search/movie?api_key=...&query=<term>` — מחפש סרטים לפי מחרוזת.
* **תמונות:** מקבלים רק *נתיב* לפוסטר ומחברים אותו ל-`IMG_PATH` (`https://image.tmdb.org/t/p/w1280`).
* צריך **API Key אישי** מ-TMDB (הדמו שבדוגמה עלול להיות מוגבל). החלף את `YOUR_API_KEY` בשלך.

## זרימת העבודה (ב-JS)

1. מגדירים **כתובות API** + נתיב לתמונות.
2. תופסים **אלמנטים מה-DOM**: `main`, `form`, `search`.
3. קריאת פתיחה: `getMovies(API_URL)` → `fetch` → `res.json()`.
4. **רינדור**: `showMovies(results)` יוצרת כרטיסים ומוסיפה ל-DOM.
5. **צביעת ציון**: `getClassByRate` מחזירה `green/orange/red` לפי הציון.
6. **חיפוש**: מאזינים ל-`submit` על הטופס, מריצים `getMovies` עם קישור החיפוש.

## קוד JS מלא (עם הערות ובטיחות קטנה)

```js
// === כתובות API ===
const API_KEY = 'YOUR_API_KEY'; // קבל מ-TMDB והחלף כאן
const API_URL   = `https://api.themoviedb.org/3/discover/movie?sort_by=popularity.desc&api_key=${API_KEY}&page=1`;
const IMG_PATH  = 'https://image.tmdb.org/t/p/w1280';
const SEARCH_API = (q) =>
  `https://api.themoviedb.org/3/search/movie?api_key=${API_KEY}&query=${encodeURIComponent(q)}`;

// === אלמנטים מה-DOM ===
const main   = document.getElementById('main');
const form   = document.getElementById('form');
const search = document.getElementById('search');

// === טעינה ראשונית ===
getMovies(API_URL);

async function getMovies(url) {
  try {
    const res = await fetch(url);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const data = await res.json();
    showMovies(data.results || []);
  } catch (err) {
    console.error(err);
    main.innerHTML = '<p style="color:#fff">שגיאה בטעינת נתונים</p>';
  }
}

// === רינדור כרטיסים ===
function showMovies(movies) {
  main.innerHTML = ''; // לנקות תוצאות קודמות

  movies.forEach((movie) => {
    const { title, poster_path, vote_average, overview } = movie;

    const card = document.createElement('div');
    card.className = 'movie';

    // תמונה
    const img = document.createElement('img');
    img.src = poster_path ? IMG_PATH + poster_path : '';
    img.alt = title || 'No title';

    // כותרת + ציון
    const info = document.createElement('div');
    info.className = 'movie-info';

    const h3 = document.createElement('h3');
    h3.textContent = title || 'Untitled';

    const badge = document.createElement('span');
    badge.className = getClassByRate(vote_average);
    badge.textContent = vote_average?.toFixed ? vote_average.toFixed(1) : vote_average || '–';

    info.appendChild(h3);
    info.appendChild(badge);

    // תקציר
    const ov = document.createElement('div');
    ov.className = 'overview';
    const ovTitle = document.createElement('h3');
    ovTitle.textContent = 'Overview';
    const ovText = document.createElement('p');
    ovText.textContent = overview || 'No overview available.';
    ov.appendChild(ovTitle);
    ov.appendChild(ovText);

    // הרכבה
    card.appendChild(img);
    card.appendChild(info);
    card.appendChild(ov);
    main.appendChild(card);
  });
}

// === צביעת ציון ===
function getClassByRate(vote) {
  if (vote >= 8) return 'green';
  if (vote >= 5) return 'orange';
  return 'red';
}

// === חיפוש ===
form.addEventListener('submit', (e) => {
  e.preventDefault();
  const term = search.value.trim();
  if (term) {
    getMovies(SEARCH_API(term));
    search.value = '';
  } else {
    // חזרה לרשימת ברירת מחדל
    getMovies(API_URL);
  }
});
```

## שדרוגים מומלצים (אופציונלי)

* **מצב טעינה/שגיאה** ו-skeletons.
* **Debounce** לחיפוש (oninput) במקום submit.
* טיפול ב-`poster_path` חסר (תמונת ברירת מחדל).
* **Pagination / infinite scroll** בעזרת פרמטר `page`.

זהו — תעתיק ל-`script.js`, שים ב-HTML אלמנטים עם `#form`, `#search`, `#main`, והאפליקציה רצה. 🚀



<img width="1800" height="877" alt="image" src="https://github.com/user-attachments/assets/820c61e8-80b1-4e09-b525-d999cb8c5c4c" />
