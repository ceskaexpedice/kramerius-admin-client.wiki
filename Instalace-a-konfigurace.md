# Instalace a konfigurace

## Instalace
1. Stáhněte zip archiv
[zde](https://github.com/ceskaexpedice/kramerius-admin-client/releases/download/v1.1.0/kramerius-admin-client.zip)
2. Obsah archivu nahrajte do složky, na kterou máte nasměrovaný web server s doménou pro administrátorské rozhraní.

## Konfigurace
Ve složce `/assets/` vytvořte složku `shared`, kde budete mít všechny vlastní lokální soubory, zejména:
*  `/assets/shared/globals.js` - konfigurační soubor

### globals.js

    userClientBaseUrl: 'https://k7.inovatika.dev',
    coreBaseUrl: 'https://k7.inovatika.dev/search/'

V souboru u `/assets/shared/globals.js` nastavte proměnné
1. **APP_GLOBAL.userClientBaseUrl** url uživatelského rozhraní Krameria, např. https://k7.inovatika.dev
2. **APP_GLOBAL.coreBaseUrl** url jádra Krameria, např. 'https://k7.inovatika.dev/search/

### Příklad konfigurace

```
var APP_GLOBAL = {
    userClientBaseUrl: 'https://k7.inovatika.dev',
    coreBaseUrl: 'https://k7.inovatika.dev/search/'
}
```

## Konfigurace web serveru
Je potřeba přesměrovat všechny requesty na neexistující stránky na stránku /index.html (aplikace se ve skutečnosti skládá pouze z této jediné stránky).

### Apache
V adresáři s aplikací vytvořit soubor .htaccess s následujícím obsahem

```
RewriteEngine On

# If the request is a file, folder or symlink that exists, serve it up
RewriteCond %{REQUEST_FILENAME} -s [OR]
RewriteCond %{REQUEST_FILENAME} -l [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^(.+)$ - [S=1]

# otherwise, serve your index.html app
RewriteRule ^(.+)$ /index.html
```

### Nginx
V /etc/nginx/sites-enabled/default
Přidat do definice serveru:

```
location / {
  try_files $uri $uri/ /index.html;
}
```

Např.
```
server {
  listen 80 default_server;
  listen [::]:80 default_server;
  root /home/kramerius/client;
  index index.html;
  server_name kramerius.example.com;
  location / {
    try_files $uri $uri/ /index.html;
  }
}
```
## Build
### Produkční build
`npm run build`

Vytvoří instalační soubory v adresáři _dist_.

### Lokální build
`npm run start`

Spustí _ng serve_ na portu 4321.







