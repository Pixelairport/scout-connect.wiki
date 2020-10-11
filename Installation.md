Die Installation ist relativ einfach. Du solltest composer bereits installiert haben. Die meisten Frameworks nutzen ebenfalls composer. Solltest du noch nicht composer nutzen, installiere bitte zuerst [Composer](https://getcomposer.org/).

Anschließend gibst du in deinem Commandozeilentool (z.B. Terminal) folgenden befehl im Root Verzeichnis deines Projektes ein:
```https://getcomposer.org/```
.

Jetzt kannst du das Paket laden und nutzen. Solltest du kein Framework nutzen, vergiss nicht die ``autoload.php`` in deinem Script zu laden:

```
require_once '../vendor/autoload.php';
`
``

Jetzt kannst du deine Objekte von IS24 laden:
```
use Pixelairport\ScoutConnect\ImmoScout\User;

/**
 * Die Keys erhälst du bei IS24
 */
$key = 'MEIN_IS_KEY';
$secret = 'MEIN_IS_SECRET';
$access_token = 'abc123-ab12-ab12-ab12-123456abcdef';
$token_secret = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ123456789123456789123456789123456789123456789=';

// Mit IS24 verbinden
$is24 = new User($key, $secret, $access_token, $token_secret);

// Alle eigenen Objekte abrufen
$offers = $is24->findOffers();

// Objekte anzeigen
print_r($offers['data']);
```

# WICHTIG
Eines der größten Probleme ist, dass die Nutzer die falschen Zugangsdaten nutzen. Bitte geht zuerst zu https://rest.immobilienscout24.de/restapi/security/registration und legt euch einen Key und Secret an. 