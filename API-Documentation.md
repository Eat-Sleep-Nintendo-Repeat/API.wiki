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
	* [/user/info](#formats)

## The Basics
### <a name="basicurl"></a> basis URL
Dies ist die Basis URL unter der du die API erreichen kannst:
#### `https://eat-sleep-nintendo-repeat.eu/api/v1`

## Authentication
### <a name="apikeys"></a> API Schlüssel
Die Eat, Sleep, Nintendo, Repeat API benutzt API Schlüssel und Access Tokens um Anfragen zu authentifizieren. Du kannst deine API Schlüssen aktuell im [Usersettings Menü unseres UIs](https://eat-sleep-nintendo-repeat.eu/usersettings) verwalten. **Dein API Schlüssel sollte immer geheim gehalten werden! Er verfügt über jegliche Rechte über deinen Account und es kann erhebliche Folgen für dich haben, wenn du deinen API Schlüssel Teilst oder auf Plattformen wie GitHub veröffentlichst**. Alle API Anfragen ohne API Schlüssel **werden fehlschlagen!**

### <a name="useapikeys"></a> Verwendung von API Schlüsseln
Um Anfragen an unsere API zu verifizieren, füge deinen API Schlüssel als "Authorization" Header der Anfrage hinzu. Im Beispiel von CURL würde das z.B so aussehen:
```
curl https://wetwest.dustin-dm.de/api/v1/exapleroute \
     -H "Authorization: Token <dein API Schlüssel>"
```

### <a name="CORS"></a> CORS - Cross-Origin Resource Sharing
Im allgemeinen gibt die Eat, Sleep, Nintendo, Repeat API keine CORS Header zurück. CORS Header müssen erst von uns für jeden API Key manuell aktiviert werden, und ist nach manueller Aktivierung auch nur für ɢᴇᴛ Anfragen verfügbar. Wenn du unsere API mit einen mit einem CORS Header benutzen möchtest, musst du uns Kontaktieren und optimaler Weise auch begründen für was du CORS brauchst.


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

##Formate
### <a name="formats"></a> Unterstützte Formate
Im allgemeinen Unterstützt die Wetwest API nur JSON als Anfragen Body und gibt Antworten auch nur im JSON Format zurück.
Eine Angabe des Formats ist daher auch nicht nötig

## Methoden
# <a name="/user/info"></a> ɢᴇᴛ ᴘᴏsᴛ ᴅᴇʟᴇᴛᴇ ᴘᴀᴛᴄʜ ᴘᴜᴛ /user/info/:userid
Account Details
### Parameter
| Parameter         | Beschreibung         |
|-------------------|----------------------|
| userid (als url)  | (!) Die ID des Users |

Die URL für diese Methode wäre:
https://wetwest.dustin-dm.de/api/v1/user/info/:userid

### CURL Beispiel
```
curl https://wetwest.dustin-dm.de/api/v1/user/info/4785403574309 \
     -H "Authorization: Bearer <dein API Schlüssel>" \

```

### Antwort
```json
{
  "stat": "ok",
  "account": {
      "email": "test@domain.com",
      "monitor_limit": 50,
      "monitor_interval": 1,
      "up_monitors": 1,
      "down_monitors": 0,
      "paused_monitors": 2
  }
}
```