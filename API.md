# API de référence

Le package Laravel ShareLink fournit une API PHP complète pour gérer les liens de partage.

## Namespace principal

```php
Grazulex\ShareLink\*
```

## Facade principale

### `Grazulex\ShareLink\Facades\ShareLink`

Wrapper de convenance autour de `ShareLinkManager`.

```php
use Grazulex\ShareLink\Facades\ShareLink;

// Équivaut à app(ShareLinkManager::class)->create(...)
$link = ShareLink::create('/file.pdf')->generate();
```

## Service principal

### `Grazulex\ShareLink\Services\ShareLinkManager`

Service central pour créer et gérer les liens.

#### Méthodes publiques

```php
public function create(string $resource): PendingShareLink
```
Démarre la création d'un lien pour une ressource (fichier, route, modèle).

```php
public function resolveUrl(ShareLink $model): string
```
Génère l'URL publique d'un lien existant.

```php
public function signedUrl(ShareLink $model, ?int $minutes = null): string
```
Génère une URL signée temporaire (par défaut : 15 minutes).

```php
public function extend(ShareLink $model, int $hours): ShareLink
```
Étend l'expiration d'un lien existant.

#### Exemples d'utilisation

```php
use Grazulex\ShareLink\Services\ShareLinkManager;

// Injection de dépendance
class DocumentController
{
    public function share(ShareLinkManager $manager)
    {
        // Création d'un lien
        $link = $manager->create('/path/to/file.pdf')
            ->expiresIn(24)
            ->generate();

        // URL publique
        $url = $manager->resolveUrl($link);

        // URL signée
        $signedUrl = $manager->signedUrl($link, 30); // 30 minutes

        // Extension
        $extended = $manager->extend($link, 48); // +48h
    }
}
```

## Builder de liens

### `Grazulex\ShareLink\Services\PendingShareLink`

Builder pattern pour configurer un lien avant génération.

#### Méthodes de configuration

```php
public function expiresIn(int $hours): self
```
Définit l'expiration relative (en heures à partir de maintenant).

```php
public function expiresAt(\DateTimeInterface $dateTime): self
```
Définit l'expiration absolue.

```php
public function maxClicks(?int $max): self
```
Limite le nombre de clics (null = illimité).

```php
public function maxDownloads(?int $max = null): self
```
Limits the number of actual file downloads, counted separately from clicks (stored as `metadata.max_downloads`). `null` falls back to the global `sharelink.limits.max_downloads` option, `0` means unlimited. See [[Configuration]].

```php
public function withPassword(?string $password): self
```
Protège par mot de passe (hashé automatiquement avec bcrypt).

```php
public function metadata(array $meta): self
```
Attache des métadonnées personnalisées.

```php
public function burnAfterReading(bool $on = true): self
```
Configure en "burn after reading" (révocation après premier accès).

```php
public function generate(): ShareLink
```
Finalise et sauvegarde le lien en base de données.

#### Exemples d'utilisation

```php
use Grazulex\ShareLink\Services\ShareLinkManager;

$manager = app(ShareLinkManager::class);

// Configuration complète
$link = $manager->create('/secure/document.pdf')
    ->expiresIn(hours: 72)                    // 3 jours
    ->maxClicks(10)                           // Max 10 accès
    ->withPassword('secret123')               // Protection
    ->metadata([                              // Métadonnées
        'department' => 'Finance',
        'classification' => 'Confidential',
        'ip_allow' => ['192.168.1.0/24'],
    ])
    ->generate();

// Burn after reading
$sensitiveLink = $manager->create('/tmp/sensitive.txt')
    ->burnAfterReading()                      // Auto-révocation
    ->expiresIn(2)                           // + expiration de sécurité
    ->generate();

// Route avec paramètres
$routeLink = $manager->create([
    'type' => 'route',
    'name' => 'documents.preview',
    'params' => ['id' => 123, 'format' => 'pdf']
])
->expiresIn(12)
->generate();
```

## Service de révocation

### `Grazulex\ShareLink\Services\ShareLinkRevoker`

Service dédié à la révocation des liens.

```php
public function revoke(ShareLink $model): ShareLink
```
Révoque un lien (définit `revoked_at` et émet un événement).

#### Exemple

```php
use Grazulex\ShareLink\Services\ShareLinkRevoker;
use Grazulex\ShareLink\Models\ShareLink;

$revoker = app(ShareLinkRevoker::class);
$link = ShareLink::where('token', 'abc123')->first();

$revokedLink = $revoker->revoke($link);
// $revokedLink->revoked_at est maintenant défini
```

## Modèle Eloquent

### `Grazulex\ShareLink\Models\ShareLink`

Modèle principal avec UUID, casts et helpers.

#### Propriétés

```php
/** @property string $id */                      // UUID
/** @property array|string $resource */          // Ressource cible  
/** @property string $token */                   // Token unique
/** @property string|null $password */           // Hash bcrypt ou null
/** @property Carbon|null $expires_at */         // Expiration
/** @property int|null $max_clicks */            // Limite de clics
/** @property int $click_count */                // Compteur actuel
/** @property int $download_count */             // Actual file downloads
/** @property Carbon|null $first_access_at */    // Premier accès
/** @property Carbon|null $last_access_at */     // Dernier accès
/** @property string|null $last_ip */            // Dernière IP
/** @property Carbon|null $revoked_at */         // Date de révocation
/** @property array|null $metadata */            // Données personnalisées
/** @property int|null $created_by */            // ID utilisateur créateur
```

#### Méthodes utilitaires

```php
public function isExpired(): bool
```
Vérifie si le lien a expiré.

```php
public function isRevoked(): bool
```
Vérifie si le lien a été révoqué.

```php
public function incrementClicks(): void
```
Incrémente le compteur de clics.

```php
public function incrementDownloads(): void
public function downloadCount(): int
public function maxDownloads(): ?int
public function hasReachedDownloadLimit(): bool
public function hasDownloadCounter(): bool
```
Download counter helpers. `incrementDownloads()` is a no-op when the `download_count` column is missing (upgrade migration not run yet). `maxDownloads()` returns the effective limit (per-link metadata first, then config; `null` = unlimited).

```php
public function markAccessed(?string $ip): void
```
Met à jour les timestamps et IP d'accès.

```php
public function getUrlAttribute(): string
```
Accesseur pour obtenir l'URL publique.

#### Exemples

```php
use Grazulex\ShareLink\Models\ShareLink;

$link = ShareLink::where('token', 'abc123')->first();

// Vérifications
if ($link->isExpired()) {
    return response('Link expired', 410);
}

if ($link->isRevoked()) {
    return response('Link revoked', 410);
}

// Usage tracking
$link->incrementClicks();
$link->markAccessed(request()->ip());

// URL publique
$url = $link->url; // Utilise l'accesseur
```

## Resource API

### `Grazulex\ShareLink\Http\Resources\ShareLinkResource`

Resource Eloquent pour réponses JSON standardisées.

#### Structure de réponse

```json
{
    "token": "abc123xyz...",
    "resource": "/path/to/file.pdf",
    "metadata": {
        "department": "Finance",
        "custom_key": "value"
    },
    "clicks": 5,
    "downloads": 2
}
```

#### Utilisation

```php
use Grazulex\ShareLink\Http\Resources\ShareLinkResource;

// Dans un contrôleur
return new ShareLinkResource($link);

// Avec codes de statut personnalisés
return (new ShareLinkResource($link))->response()->setStatusCode(201);
```

## Événements

### Classes d'événements

```php
Grazulex\ShareLink\Events\ShareLinkCreated    // Lien créé
Grazulex\ShareLink\Events\ShareLinkAccessed   // Lien accédé
Grazulex\ShareLink\Events\ShareLinkRevoked    // Lien révoqué
Grazulex\ShareLink\Events\ShareLinkExpired    // Lien expiré
```

#### Écouter les événements

```php
// EventServiceProvider
use Grazulex\ShareLink\Events\ShareLinkAccessed;

protected $listen = [
    ShareLinkAccessed::class => [
        'App\Listeners\LogShareLinkAccess',
        'App\Listeners\UpdateUsageStats',
    ],
];
```

```php
// Listener exemple
use Grazulex\ShareLink\Events\ShareLinkAccessed;

class LogShareLinkAccess
{
    public function handle(ShareLinkAccessed $event): void
    {
        \Log::info('Share link accessed', [
            'token' => $event->shareLink->token,
            'resource' => $event->shareLink->resource,
            'click_count' => $event->shareLink->click_count,
        ]);
    }
}
```

## Exceptions et codes d'erreur

### Format JSON standardisé

```json
{
    "status": 410,
    "code": "sharelink.invalid",
    "title": "Share link is no longer valid",
    "detail": "The link is expired or revoked."
}
```

### Codes d'erreur courants

- `sharelink.invalid` - Lien inexistant/expiré/révoqué
- `sharelink.limit_reached` - Limite de clics atteinte
- `sharelink.download_limit_reached` - Download limit reached (file links only)
- `sharelink.rate_limited` - Rate limiting déclenché
- `sharelink.forbidden` - Gate/autorisation refusée
- `sharelink.signature_required` - Signature manquante
- `sharelink.signature_invalid` - Signature invalide
- `password.invalid` - Mot de passe incorrect
- `password.throttled` - Trop de tentatives de mot de passe

## Intégration testing

### Factory et helpers

```php
// Dans vos tests
use Grazulex\ShareLink\Models\ShareLink;

// Création directe en base
$link = ShareLink::create([
    'resource' => '/test/file.pdf',
    'token' => 'test-token-123',
    'expires_at' => now()->addHours(1),
]);

// Via le manager
$link = app(ShareLinkManager::class)
    ->create('/test/file.pdf')
    ->expiresIn(1)
    ->generate();

// Test d'accès
$response = $this->get("/share/{$link->token}");
$response->assertOk();
```

> **Prochaines étapes :** Consultez [[CLI]] pour les commandes Artisan ou [[Events]] pour l'extensibilité avancée.
