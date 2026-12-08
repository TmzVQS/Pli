# Pli

Envoyer un document médical à un soignant sans qu'il soit lisible en chemin, et sans serveur.

<img src="docs/ordinateur.png" width="72%" alt="La page Pli sur ordinateur"> <img src="docs/telephone.png" width="24%" alt="La page Pli sur téléphone">

1. L'appli du patient (Nutrifood, Médifiche ou Moni-vie) chiffre le document sur le téléphone : AES-256-GCM, clé de 32 octets tirée au hasard.
2. Le fichier `.pli` part par mail ou messagerie. La clé part à part, dans un lien ou un QR code : `https://tmzvqs.github.io/Pli/#<clé>`.
3. Le soignant ouvre le lien et dépose le fichier : **https://tmzvqs.github.io/Pli/** le déchiffre dans son navigateur (WebCrypto).

La partie du lien après `#` n'est jamais envoyée au serveur. La page n'a ni ressource externe ni traqueur, et sa règle de sécurité (`Content-Security-Policy: default-src 'none'`) lui interdit toute connexion : elle ne peut rien envoyer, même par erreur.


> Pour un soignant ou une famille qui reçoit souvent des relevés, [Carnet](https://github.com/TmzVQS/Carnet) (appli pour ordinateur) est plus simple : le téléphone est relié une fois, puis les relevés et leurs courbes arrivent rangés par personne.

## Format

```
"PLI1" (4 octets) | IV (12 octets) | AES-256-GCM( longueur du nom (2 octets, gros-boutiste) | nom UTF-8 | contenu )
```

Le tag GCM (16 octets) suit le texte chiffré, comme le produisent `javax.crypto` et WebCrypto.

## Limites

Le soignant garde le document une fois ouvert : le chiffrement protège le trajet, pas ce qui se passe après. Ne pas envoyer le lien et le fichier par le même canal.

## Licence

MIT
