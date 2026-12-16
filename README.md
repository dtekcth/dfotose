# DFotos hemsida

## Kör i container

```bash
# använd config för server i container
cp src/config/config.yml.docker src/config/config.yml

# starta containers
docker compose up --build -d

# lägg till adminkonto
docker compose exec -it mongo mongo
use dfotose
db.usereligibleforroles.insert({ cid: '<ditt cid>', role: 'Admin' })
```

## Kör lokalt

Installera node och gulp.

OBS: Login fungerar endast i container pga Kerberosconfig.

```bash
# använd config för server lokalt
cp src/config/config.yml.local src/config/config.yml

# kör alla containers
docker compose up --build -d

# lägg till adminkonto
docker compose exec -it mongo mongo
use dfotose
db.usereligibleforroles.insert({ cid: '<ditt cid>', role: 'Admin' })
# exit:a ur databasen nu

# stoppa dfoto-containern så den kan köras lokalt
docker compose stop dfotose

# installera och kör lokalt
npm install
gulp server:build
gulp
```

Besök sidan på <http://localhost:4000/> . När du ändrar i koden laddar den om sig själv by default.

För att upprepa efterföljande gånger:

```bash
docker compose up --build -d # starta alla containrar
docker compose stop dfotose # stoppa dfoto-containern
gulp # kör dfoto lokalt
```

## REST api

DFoto har ett öppet rest-liknande api för att kunna hämta bilder och gallerier. All data returneras formaterad som json.

**notera**: alla paths prefixas med ett versionsnummer (nu v1)

> Exempel: /gallery => /v1/gallery

| Method | Path                           | Description                                      |
|--------|--------------------------------|--------------------------------------------------|
| GET    | /gallery                       | list of all galleries sorted in descending order |
| GET    | /gallery/limit/:limit          | list of all galleries with a maximum limit       |
| GET    | /gallery/count                 | the count of all galleries                       |
| GET    | /gallery/:id                   | get the data of a specific gallery               |
| GET    | /gallery/:id/thumbnail-preview | the actual thumbnail image of a gallery          |
| GET    | /image/:galleryId              | list of all images in a specific gallery         |
| GET    | /image/:id/fullSize            | the actual full-size image                       |
| GET    | /image/:id/thumbnail           | the actual thumbnail image                       |
| GET    | /image/:id/preview             | the preview image                                |
| GET    | /image/:id/tags                | all the tags associated with an image            |
| GET    | /image/tags/:name/search       | a list of images that contains a certain tag     |
| GET    | /stats/photos                  | get the amount of pictures on the site           |
