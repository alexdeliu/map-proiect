[![CI](https://github.com/alexdeliu/map-proiect/actions/workflows/ci.yml/badge.svg)](https://github.com/alexdeliu/map-proiect/actions/workflows/ci.yml)
# Gestiune de inventar

Proiect individual la disciplina Metode avansate de programare, anul universitar 2026-2027.

## Autor

- **Nume:** Deliu Alexandru-Darius
- **Grupa:** 1.1
- **Marca:** 715679
- **Tema:** 4 - Gestiune de inventar

## Descriere

O aplicatie web care gestioneaza un depozit de produse. Tine evidenta stocului curent exclusiv pe baza miscarilor de intrare si de iesire si semnaleaza automat produsele a caror cantitate a scazut sub pragul minim setat.

## Tehnologii

- **Limbaj:** Python 3.13
- **Framework web:** Flask 3.1.0, servit de Gunicorn 23.0.0
- **Persistenta (extensie):** Boto3 1.35.90, client S3 pentru Cloudflare R2
- **Testare:** pytest si pytest-cov

## Rulare

```
docker build -t map-proiect .
docker run -d -p 8080:8080 map-proiect

```

Aplicatia asculta pe portul 8080. Verificati:

```
curl http://localhost:8080/health
curl http://localhost:8080/version
```

## Testare

```
pip install -r requirements.txt pytest pytest-cov
python -m pytest --cov=src
```

## Rutele implementate

| Ruta | Metoda | Descriere |
|---|---|---|
| `/health` | GET | Starea serviciului |
| `/version` | GET | Versiunea si commit-ul din care a fost construita imaginea |
| `/` | GET | Pagina de prezentare |
| `/reset` | POST | Goleste datele din memorie |
| `/products` | POST | Adauga un produs nou in inventar |
| `/products` | GET | Listeaza produsele |
| `/products/{id}` | GET | Intoarce produsul si stocul curent |
| `/movements` | POST | Inregistreaza o miscare de stoc in sau out |
| `/stats` | GET | Ofera statistici despre stocul total si produsele sub prag |
| `/admin/stats` | GET | Statistici globale protejate prin autentificare HTTP Basic |

## Extensii implementate

Ambele extensii optionale sunt implementate si se activeaza prin variabile de mediu. Credentialele nu se scriu niciodata in cod sau in repository.

**Persistenta in Cloudflare R2** (orice serviciu compatibil S3). Starea completa se salveaza ca obiect JSON `inventory_state.json` dupa fiecare modificare si se reciteste la pornirea containerului.

| Variabila | Continut |
|---|---|
| `S3_ENDPOINT` | adresa serviciului, de exemplu `https://<cont>.r2.cloudflarestorage.com` |
| `S3_BUCKET` | numele bucket-ului |
| `S3_ACCESS_KEY` | cheia de acces |
| `S3_SECRET_KEY` | cheia secreta |

**Ruta administrativa `/admin/stats`**, protejata prin HTTP Basic. Fara credentiale sau cu credentiale gresite raspunde `401` cu `{"error": "unauthorized", ...}`.

| Variabila | Continut |
|---|---|
| `ADMIN_USER` | numele de utilizator |
| `ADMIN_PASSWORD` | parola |

Exemplu de rulare cu ambele extensii active:

```
docker run -d -p 8080:8080 --env-file .env map-proiect
curl -u admin:parola http://localhost:8080/admin/stats
```

Fisierul `.env` este exclus prin `.gitignore`.

## Decizii de implementare

- Datele sunt tinute in memorie in clasa `Store`: produsele intr-un dictionar indexat dupa `id`, miscarile intr-o lista in ordinea inregistrarii.
- Stocul curent nu este o valoare salvata, ci este calculat la fiecare interogare (`calculate_current_stock`) din stocul initial si istoricul miscarilor.
- Un produs este sub prag doar daca `current_stock < min_threshold` (strict mai mic); pragul implicit este P = 15.
- Gunicorn ruleaza cu un singur worker, pentru ca starea traieste in memoria unui singur proces.

## Lucrarea scrisa

Lucrarea se afla in [`docs/lucrare.docx`](docs/lucrare.docx).