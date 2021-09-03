# Eat, Sleep, Nintendo, Repeat API

# Table of Contents
* The Basics
	* [basis URL](#basicurl)
* Authentication
	* [API Schlüssel](#apikeys)
	* [Verwendung von API Schlüsseln](#useapikeys)
	* [CORS](#CORS)
* Fehler
	* [Fehlercodes](#errorcodes)
* Formate
	* [Unterstützte Formate](#formats)
* Methoden
	* [Auth](#auth)
	* [Users](#users)
	* [Coins](#coins)
	* [Warns](#warns)

## The Basics
### <a name="basicurl"></a> basis URL
Dies ist die Basis URL unter der du die API erreichen kannst:
#### `https://eat-sleep-nintendo-repeat.eu/api/v1`

## Authentication
### <a name="apikeys"></a> API Schlüssel
Die Eat, Sleep, Nintendo, Repeat API benutzt API Schlüssel und Access Tokens um Anfragen zu authentifizieren. Du kannst deine API Schlüssel im [Usersettings Menü unseres UIs](https://eat-sleep-nintendo-repeat.eu/usersettings) verwalten.
![UI Tokens Panel Screenshot](https://i.ibb.co/Hn8DFs5/Screenshot-2021-08-29-231206.png)

 **Dein API Schlüssel sollte immer geheim gehalten werden! Er verfügt über jegliche Rechte über deinen Account und es kann erhebliche Folgen für dich haben, wenn du deinen API Schlüssel teilst oder auf Plattformen wie GitHub veröffentlichst**. Alle API Anfragen ohne API Schlüssel oder Access Token **werden fehlschlagen!**

### <a name="useapikeys"></a> Verwendung von API Schlüsseln
Um Anfragen an unsere API zu verifizieren, füge deinen API Schlüssel als "Authorization" Header der Anfrage hinzu. Im Beispiel von CURL würde das z.B so aussehen:
```
curl https://eat-sleep-nintendo-repeat.eu/api/v1/exapleroute \
     -H "Authorization: Token <dein API Schlüssel>"
```

### <a name="CORS"></a> CORS - Cross-Origin Resource Sharing
Im allgemeinen gibt die Eat, Sleep, Nintendo, Repeat API keine CORS Header zurück. CORS Header müssen erst von uns für jeden API Key manuell aktiviert werden. Ein "CORS aktivierter API Key" ist dann nur noch für GET Anfragen benutzbar. Dies ist eine Maßnahme gegen Missbrauch des Keys, da CORS Header nur für Browser wichtig sind und dort verwendete API Keys öffentlich wären. Wenn du einen API Key zu einem "CORS aktivierten API Key" umwandeln möchtest dann [musst du uns kontaktieren](mailto:public@dustin-dm.de?subject=cross-origin%20resource%20sharing%20api%20key), da dies nur per manuellen Database eingriff geändert werden kann.

Du kannst einen CORS aktivierten API Key an seinem "CORS Berechtigung" Status im API Panel der Usersettings im offiziellen UI erkennen. Dort kannst du dann auch unter "Key bearbeiten" die Origin des CORS Headers festlegen. Hierbei ist zu beachten das jegliche Wilcards wie z.B "*" nicht zu verwenden sind, und das nur eine Origin festgelegt werden kann und darf!

![UI Tokens Panel Screenshot](https://i.ibb.co/2v6pFM5/Unbenannt.png)

## Fehler
### <a name="errorcodes"></a> Fehlercodes
| Status Code                        | Beschreibung                                                                                                                                                    |
|------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 200 - OK                           | Alles läuft wie geplant                                                                                                                                         |
| 400 - Bad Request                  | Die Request konnte nicht verarbeitet werden. Das liegt oftmals an einer fehlenden Angabe                                                                        |
| 401 - Unauthorized                 | Es wurde kein valider API Schlüssel übergeben                                                                                                                   |
| 402 - Request Failed               | Schau in die Fehler Angabe der API Response um den Fehler ermitteln zu können                                                                                    |
| 403 - Forbidden                    | Der API Schlüssel hat für diese Aktion nicht die nötigen Rechte                                                                                                 |
| 404 - Not Found                    | Die Route oder eine bestimmte Ressource wurde nicht gefunden                                                                                                                                      |
| 409 - Conflict                     | Die Anfrage ist mit einer anderen Anfrage kollidiert und wurde deshalb zurück gehalten. In solchen Fällen hilft es, die API Schlüssel nicht doppelt zu benutzen |
| 429 - Too Many Requests            | Du hast zu viele Anfragen in zu kurzer Zeit gemacht. Bitte sieh dir unsere Ratelimit Richtlinien an und baue dieses in deine Applikation ein                    |
| 500, 502, 503, 504 - Server Errors | Etwas ist bei Eat, Sleep, Nintendo, Repeat schiefgelaufen (Die sind selten) - (Schau dir falls vorhanden die Fehlermeldung an und gib sie falls nötig an uns weiter)                 |

## Formate
### <a name="formats"></a> Unterstützte Formate
Im allgemeinen Unterstützt die Eat, Sleep, Nintendo, Repeat API nur JSON als Anfragen Body und gibt Antworten auch nur im JSON Format zurück.
Eine Angabe des Formats ist daher auch nicht nötig

## Methoden
# <a name="auth"></a> GET /auth/discord (Browser)
Leitet zu einer Discord Oauth Webseite weiter

### Authorization Hinweise
Für diese Route wird keine Authorization benötigt

# GET /auth/discord/callback (Browser)
callback Route für Discord Oauth Prozesse

### Authorization Hinweise
Für diese Route wird keine Authorization benötigt

### Zu übergebene Daten
| Query                | Details                                                                   |
|----------------------|---------------------------------------------------------------------------|
| code (!)             | Der von Discord generierte Auth Code |


### Response
Speichert einen von uns generierten refresh_token in den Cookie Storage des Browsers und leitet die Request zu https://eat-sleep-nintendo-repeat.eu um

# ANY /auth/token-exchange
Generiert einen kurzlebigen access_token im austausch für einen refresh_token

### Authorization Hinweise
Für diese Route wird keine Authorization benötigt

### Zu übergebene Daten
| Cookies              | Details                                                                   |
|----------------------|---------------------------------------------------------------------------|
| refresh_token(!)     | Ein von uns generierter 64 bit token                                      |

### CURL Beispiel
```
curl -X POST https://eat-sleep-nintendo-repeat.eu/api/v1/auth/token-exchange
```

### Response
```json
{
"token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjMzMDM4MDcwMjUwNTc2MjgxNyIsInVzZXJuYW1lIjoiRHVzdGluX0RNIiwiZGlzY3JpbWluYXRvciI6IjAyNTQiLCJhdmF0YXIiOiI3ZWZmNzU1MTYwYjc1ZjRiZmI4M2M0ZmVkODkwMjUzMCIsInR5cGUiOjk5LCJzZXJ2ZXJib29zdGVyIjp0cnVlLCJpYXQiOjE2MzAyNzAyNDcsImV4cCI6MTYzMDI3MTE0N30.65nkv2y4sjQzyJiGoYmE-zXgjoL-6Z16cYIetVZDJLg"
}
```

# GET /auth/keys
Listet alle erstellten API Keys auf

### Authorization Hinweise
Diese Route ist nur mit Access Token benutzbar

### CURL Beispiel
```
curl https://eat-sleep-nintendo-repeat.eu/api/v1/auth/keys \
     -H "Authorization: Access <dein Access Token>"
```

### Response
```json
[{
    "id": "LYSs2ccZDTVsSKho0TJa",
    "name": "Development",
    "creation_date": "2021-08-30T18:06:16.687Z",
    "cors_allowed": false,
    "cors": null
}]
```

# POST /auth/keys
Generiert einen neuen API Key

### Authorization Hinweise
Diese Route ist nur mit Access Token benutzbar

### Zu übergebende Daten
| Body             | Details                                                         |
|------------------|-----------------------------------------------------------------|
| name (String)(!) | Der Name des API Keys welcher maximal 20 Zeichen lang sein kann |

### CURL Beispiel
```
curl -X POST https://eat-sleep-nintendo-repeat.eu/api/v1/auth/keys \
     -H "Authorization: Access <dein Access Token>" \
     -d "{\"name\": \"Name for API Key\"}"
```

### Response
```json
{
    "id": "8VFPv0fO5rbJHN2uv60Z",
    "name": "test key",
    "creation_date": "2021-08-30T18:33:54.888Z",
    "cors_allowed": false,
    "cors": null,
    "api_key": "U7DGRy9gWm_XpbSjKtVcqHSY3cnzYKQQwKvO9Y-_CFNImCllRzb9rtFYXIL7nEuMHhAjCamBEX1GVkJJ6dyrhNme7CkpZyNoW13zppdsZyOLFGFruo7P_UAW"
}
```
# PUT /auth/keys/:keyid
Bearbeitet einen vorhandenen Key

### Authorization Hinweise
Diese Route ist nur mit Access Token benutzbar

### Zu übergebende Daten
| Body             | Details                                                                        |
|------------------|--------------------------------------------------------------------------------|
| name (String)    | Der Name des API Keys welcher maximal 20 Zeichen lang sein kann                |
| cors (String)    | Eine URL die als CORS Header bei Anfragen des Keys zurück gesendet werden soll |

### CURL Beispiel
```
curl -X POST https://eat-sleep-nintendo-repeat.eu/api/v1/auth/keys \
     -H "Authorization: Access <dein Access Token>" \
     -d "{\"name\": \"edited test key\", \"cors\": \"https://mydomain.com\"}"
```

### Response
```json
{
    "id": "8VFPv0fO5rbJHN2uv60Z",
    "name": "edited test key",
    "creation_date": "2021-08-30T18:33:54.888Z",
    "cors_allowed": true,
    "cors": "https://mydomain.com"
}
```

# DELETE /auth/keys/:keyid
Löscht einen API Key

### Authorization Hinweise
Diese Route ist nur mit Access Token benutzbar

### CURL Beispiel
```
curl -X DELETE https://eat-sleep-nintendo-repeat.eu/api/v1/auth/keys/hBLZpYqyjjPpV0MYrHAc \
     -H "Authorization: Access <dein Access Token>"
```

### Response
```json
```

# <a name="users"></a>GET /users/@me
Basic Infos über den User der den benutzen Token erstellt hat

### CURL Beispiel
```
curl https://eat-sleep-nintendo-repeat.eu/api/v1/users/@me \
     -H "Authorization: Token <dein API Schlüssel>" \

```

### Response
```json
{
    "id": "000000000000000000",
    "username": "Max",
    "discriminator": "0000",
    "avatar": "7eff755160b85f4bfb83c4fed8902530",
    "type": 1,
    "serverbooster": false,
    "isuser": false
}
```

# GET /users/:DiscordUserId
Infos über einen bestimmten User

### CURL Beispiel
```
curl https://eat-sleep-nintendo-repeat.eu/api/v1/users/330380702505762817 \
     -H "Authorization: Token <dein API Schlüssel>"

```

### Response
```json
{
    "id": "330380702505762817",
    "username": "Dustin_DM",
    "discriminator": "0254",
    "avatar": "7eff755160b75f4bfb83c4fed8902530",
    "type": 99,
    "typeword": "Admin",
    "serverbooster": true,
    "currencys": {
        "ranks": {
            "rank": 135,
            "xp": 230
        },
        "coins": {
            "amount": 64881,
            "log": [{
                "description": "Disboard Bump",
                "value": 300,
                "date": "2021-08-27T20:13:02.376Z"
            }, {
                "description": "daily coins",
                "value": 150,
                "date": "2021-08-27T20:12:58.105Z"
            }, {
                "description": "Kauf von Farbe - Grün",
                "value": -650,
                "date": "2021-08-26T18:29:27.072Z"
            }]
        }
    },
    "delete_in": null,
    "joined": "2021-08-29T20:02:53.826Z"
}
```

# GET /users
Basic Infos über mehrere User

### Zu übergebene Daten
| Query | Details                                     |
|-------|---------------------------------------------|
| id (!)| Mehrere Discord User IDs mit Komma zerteilt |

### CURL Beispiel
```
curl https://eat-sleep-nintendo-repeat.eu/api/v1/users?id=330380702505762817,874605952865820733,500658624109084682 \
     -H "Authorization: Token <dein API Schlüssel>"

```

### Response
```json
[{
    "id": "330380702505762817",
    "username": "Dustin_DM",
    "discriminator": "0254",
    "avatar": "7eff755160b75f4bfb83c4fed8902530",
    "type": 99,
    "typeword": "Admin",
    "serverbooster": true
}, {
    "id": "500658624109084682",
    "username": "Emoji.gg",
    "discriminator": "7083",
    "avatar": "ba681df494b10a6fee894562aac5199b",
    "type": 50,
    "typeword": "Bot",
    "serverbooster": false
}, {
    "id": "874605952865820733",
    "username": "Eat, Sleep, Bot v3",
    "discriminator": "9328",
    "avatar": "52b450647dc7eef0a99d70a631078fd9",
    "type": 50,
    "typeword": "Bot",
    "serverbooster": false
}]
```

# GET /users/toplist
Listet User in eine Topliste basierend auf ihren Rank auf

### Zu übergebene Daten
| Query | Details                                     |
|-------|---------------------------------------------|
| max   | Anzahl an Usern die gelistet werden sollen (Standart is 10) |

### CURL Beispiel
```
curl https://eat-sleep-nintendo-repeat.eu/api/v1/users/toplist?max=3 \
     -H "Authorization: Token <dein API Schlüssel>"

```

### Response
```json
[{
    "id": "330380702505762817",
    "username": "Dustin_DM",
    "discriminator": "0254",
    "avatar": "7eff755160b75f4bfb83c4fed8902530",
    "type": 99,
    "typeword": "Admin",
    "serverbooster": true,
    "rank": 136
}, {
    "id": "419227063652974592",
    "username": "Vlasdor",
    "discriminator": "3248",
    "avatar": "0422c0836ecc046a98a3a167bf106496",
    "type": 99,
    "typeword": "Admin",
    "serverbooster": true,
    "rank": 122
}, {
    "id": "647816221164699658",
    "username": "lol_lul_",
    "discriminator": "2076",
    "avatar": "43b3f548e7af16baa7b6e40829124787",
    "type": 1,
    "typeword": "Member",
    "serverbooster": true,
    "rank": 111
}]
```

# <a name="coins"></a> GET /coins/:DiscordUserId
Alle Informationen zum Coin Status eines Users

### Berechtigungs Hinweise
Für das Abfragen der eigenen Coins werden keine Berechtigungen benötigt. Für das Abfragen der Coins anderer User wird ein Berechtigungs Wert von 50 oder höher benötigt

### CURL Beispiel
```
curl https://eat-sleep-nintendo-repeat.eu/api/v1/coins/330380702505762817 \
     -H "Authorization: Token <dein API Schlüssel>"

```

### Response
```json
{
    "user": {
        "id": "330380702505762817",
        "discriminator": "0254",
        "username": "Dustin_DM",
        "avatar": "7eff755160b75f4bfb83c4fed8902530",
        "type": 99,
        "typeword": "Admin",
        "booster": true
    },
    "coindata": {
        "amount": 65630,
        "log": [{
            "description": "daily coins",
            "value": 150,
            "date": "2021-03-11T21:17:41.551Z"
        }],
        "last_daily": "2021-09-02T19:43:52.586Z",
        "purchases": [{
            "date": "2021-06-07T16:39:34.020Z",
            "active": true,
            "_id": "60be4bc6aa9493293441a466",
            "id": 5
        }
    ]}
}
```

# PUT /coins/:DiscordUserId
Übergibt Coins an einen anderen User

### Berechtigungs Hinweise
Für das Übertragen der eigenen Coins werden keine Berechtigungen benötigt. Für das Übertragen der Coins anderer User wird ein Berechtigungs Wert von 50 oder höher benötigt

### Zu übergebene Daten
| Body                 | Details                                               |
|----------------------|-------------------------------------------------------|
| receiver (String)(!) | Die ID eines Discord User der die Coins erhalten soll |
| amount (Intiger)(!)  | Die Anzahl der Coins die übertragen werden sollen     |

### CURL Beispiel
```
curl -X PUT https://eat-sleep-nintendo-repeat.eu/api/v1/coins/330380702505762817 \
     -H "Authorization: Token <dein API Schlüssel>" \
     -d "{\"receiver\": \"874605952865820733\", \"amount\": 1}"

```

### Response
```json
```

# POST /coins/:DiscordUserId/daily
Löst die tägliche Belohnung ein

### Berechtigungs Hinweise
Für das Einlösen der eigenen Belohnung werden keine Berechtigungen benötigt. Für das Einlösen der Belohnung anderer User wird ein Berechtigungs Wert von 50 oder höher benötigt

### CURL Beispiel
```
curl -X PUT https://eat-sleep-nintendo-repeat.eu/api/v1/coins/330380702505762817/daily \
     -H "Authorization: Token <dein API Schlüssel>"

```

### Response
```json
```

# <a name="warns"></a> GET /warns
Zeigt alle Verwarnungen an oder filtert bei angegebenen id Query nach bestimmten Discord Usern

### Zu übergebene Daten
| Qury                 | Details                                                                   |
|----------------------|---------------------------------------------------------------------------|
| id                   | Die ID eines Discord Users nach dessen Verwarnungen gefiltert werden soll |

### CURL Beispiel
```
curl https://eat-sleep-nintendo-repeat.eu/api/v1/warns?id=363351055599140864 \
     -H "Authorization: Token <dein API Schlüssel>"

```

### Response
```json
[{
    "victim": ["363351055599140864"],
    "date": "2021-05-08T15:15:28.257Z",
    "_id": "6097f26c63dc04cf7c2b728b",
    "executor": "330380702505762817",
    "type": 2,
    "deleted_in": "2021-08-09T14:32:12.351Z",
    "reason": "Werbung für Troll Server im state",
    "proof": {
        "type": "img",
        "source": "https://media.discordapp.net/attachments/585860176024698890/840959334786531358/unknown.png"
    },
    "__v": 0
}]
```