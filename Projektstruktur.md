# Projektstruktur

## Neues Projekt

```typescript
ng new 'project-name'
```

| Option | Beschreibung | Default-Wert |
|----|----|----|
| routing | Routing-Konfiguration | false |
| prefix | Selektor-Präfix | app |
| dry-run | ohne Ausführung | false |
| --create-application | Anwendung hinzufügen | true |

```typescript
ng new 'project-name' --routing=true --prefix=ch
```

## Erweiterte Projektstruktur (Cordova und Tailwind CSS)

```bash
# angular
ng new <project_name> --create-application=false

# cordova
# Achtung Cordova kann nicht in den bestehenden neuen Ordner integriert werden
cordova create <project_name> de.block-code.app "CordovaTestApp"

# application
cd <project_name>
ng g application <app_name>

# tailwind
cd projects/<app_name>
npm install -D tailwindcss postcss@latest autoprefixer@latest
npx tailwindcss init

# material
ng add @angular/material --project=<app_name>
```

Angular Material kann alternativ auch per `npm` hinzugefügt werden. Dazu ist das Package in die Datei `package.json` hinzuzufügen:

```bash
"dependencies": {
    ..
    "@angular/material": "16.1.0"
},
```

Anschließend wird in der `angular.json` folgende Veränderung vorgenommen:

```json
{
    "projects": {
        "application": {
            "architecture": {
               "build": {
                   "options": {
                       "outputPath": "www",
                       ...
                   },
                   ...
               },
               ...
            },
            ...
        },
        ...
    },
    ...
}
```

Somit wird das Ergebnis des Build in den Ordner `./www` abgelegt.

In der `tailwind.config.js` muss dann noch der Pfad angepasst werden:

```javascript
module.exports = {
    content: [
        './src/**/*.{html,ts,css,scss,sass,less,styl}',
        './projects/**/*.{html,ts,css,scss,sass,less,styl}'
    ],
    ...
}
```

In der `style.sass` müssen die Bibliotheken von Tailwind integriert werden: 

```sass
@import 'tailwindcss/base'
@import 'tailwindcss/components'
@import 'tailwindcss/utilities'
```

## Projekt starten

```typescript
npm start
ng serve
```

| Option | Beschreibung | Default-Wert |
|----|----|----|
| port | Port der Anwendung | 4200 |
| host | Host der Anwendung | localhost |
| watch | Live-Reload | true |

```typescript
ng serve --port=8080 --watch=false
npm start -- --port=8080 --watch=false
```


## Backend einbinden

Sollen Requests an ein Backend erfolgen, kann eine Proxy-Konfigurationsdatei angelegt werden:

```json
// proxy.conf.json
{
  "api/": {
    "target": "http://localhost:3000",
    "secure": false
  }
}
```

So erfolgt eine Weiterleitung von `http://localhost:4200/api` durch:

```typescript
ng serve --proxy-config proxy-conf.json
```


## Environment konfigurieren

In Angular sind bereits die zwei Dateien `environment.ts` und `environment.prod.ts` enthalten. Diese können wie folgt genutzt werden:

```typescript
export const environment = {
    production: false,
    apiUrl: 'http://localhost/3001'
}
```

Nach der Konfiguration können die Environment-Variablen dann genutzt werden:

```typescript
import { environment } from '../../../environments/environment'
...
this.http.post<any>(`${environment.apiUrl}/auth/login`, { username, password })
```

Es handelt sich dabei um die Environment-Variablen von Angular. Der Compiler nutzt diese im Build-Process.

Mit dem Hochladen des Repository werden diese Variablen auch für andere sichtbar.
