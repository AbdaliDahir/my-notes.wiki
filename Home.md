Oui, un JWT peut être reçu directement dans un header. Il faut surtout convenir du **nom du header, de son format et de la manière de vérifier le token**.

### 1. JWT et Bearer : deux choses différentes

- **JWT** : le format du token, contenant les claims.
- **Bearer** : la manière de présenter un token d’accès dans une requête HTTP.

Le format standard pour un token d’accès est :

```http
Authorization: Bearer eyJhbGciOi...
```

`Bearer` ne chiffre pas le JWT et ne vérifie pas sa signature. Celui qui possède ce token peut généralement l’utiliser : HTTPS et l’absence de tokens dans les logs sont donc essentiels. [[RFC 6750](https://www.rfc-editor.org/rfc/rfc6750.html#section-2.1)](https://www.rfc-editor.org/rfc/rfc6750.html#section-2.1)

Vous pourriez convenir d’un header personnalisé :

```http
X-Init-Token: eyJhbGciOi...
```

Mais il faudrait adapter Access et APIM. Envoyer seulement le JWT dans `Authorization`, sans `Bearer`, ne correspond pas au format attendu par notre code.

**Mon conseil : conserver `Authorization: Bearer …` si ce JWT est bien un token d’accès à notre API.** S’il contient uniquement des informations métier, il faut distinguer ce token de celui qui authentifie l’appelant.

### 2. Les questions à poser à l’équipe

Tu peux leur envoyer ceci :

> Pour intégrer le JWT dans notre endpoint `/init` v2, pouvez-vous confirmer :
>
> 1. Le nom exact du header et son format : `Authorization: Bearer <JWT>` ou autre ?
> 2. Est-ce un **access token destiné à notre API**, un ID token ou un JWT métier ?
> 3. Qui émet et signe le token ? Quelle valeur exacte devons-nous attendre dans `iss` ?
> 4. Quel algorithme est utilisé ? L’exemple montre `PS256` : est-ce celui prévu ?
> 5. Avez-vous une URL **JWKS** pour récupérer les clés publiques ? Sinon, pouvez-vous fournir le certificat ou la clé publique et expliquer leur renouvellement ?
> 6. Quelle est la signification exacte de `aud` ? Est-ce réellement le nom du cas ou l’identifiant de l’API destinataire ?
> 7. Quels claims identifient l’application appelante et ses permissions : `client_id`, `sub`, `scope`, autres ?
> 8. Quelle est la durée de validité ? `exp` est-il toujours présent ? Le token peut-il être réutilisé ?
> 9. APIM vérifie-t-il déjà le JWT ? Le transmet-il intact à Access, et peut-on accéder à Access sans passer par APIM ?
>
> Merci de fournir également un exemple anonymisé du header et du payload, ainsi que les paramètres propres à chaque environnement.

### 3. Comment vérifier la signature

Pour un token signé en **PS256**, le principe est :

1. L’émetteur signe avec **sa clé privée RSA**.
2. Access récupère **la clé publique de cet émetteur**, depuis une source de confiance configurée.
3. Le `kid` du JWT permet de sélectionner la bonne clé dans le JWKS.
4. Une bibliothèque vérifie la signature avec cette clé publique.
5. Access contrôle ensuite l’émetteur, l’audience, les dates de validité et les permissions.

**Nous n’avons pas besoin de leur clé privée.** Et les clés wallet `WALLET_READER_X5C` / `WALLET_EC_PRIVATE_KEY_B64` ne servent pas à cette vérification.

Il faut fixer les algorithmes autorisés côté serveur et ne pas faire confiance à une clé ou une URL simplement parce qu’elle apparaît dans le JWT. [[Bonnes pratiques JWT — RFC 8725](https://www.rfc-editor.org/rfc/rfc8725.html#section-3)](https://www.rfc-editor.org/rfc/rfc8725.html#section-3)

Dans Spring, l’objectif sera de confier ces contrôles au mécanisme de sécurité JWT, puis de transmettre les claims validés au traitement d’init, plutôt que de développer nous-mêmes la cryptographie.

### 4. Attention à notre utilisation de `aud`

Nous utilisons actuellement `aud` comme `caseName`, selon le contrat demandé. Mais, dans le standard JWT, **`aud` identifie le destinataire du token**, pas normalement un cas métier. [[RFC 7519](https://www.rfc-editor.org/rfc/rfc7519.html#section-4.1.3)](https://www.rfc-editor.org/rfc/rfc7519.html#section-4.1.3)

Un contrat plus clair pourrait être :

```json
{
  "iss": "https://issuer.example",
  "aud": "smart-edoc-access",
  "caseName": "report",
  "scope": "requests:init",
  "exp": 1799999999
}
```

Ce n’est pas une modification à faire sans accord : il faut d’abord confirmer avec eux ce que signifie `"aud": "report"`.

Enfin, **une signature valide ne suffit pas** : Access doit aussi vérifier que cet appelant est autorisé à initialiser ce cas et à utiliser le `purposeCode` fourni. Actuellement, notre décodeur ne vérifie pas encore la signature ; il reste un fonctionnement de test.
