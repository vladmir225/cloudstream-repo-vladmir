# Dépôt CloudStream de Vladmir

Un seul dépôt pour les extensions françaises vérifiées, MovieBox et les torrents.

## Lien du dépôt

https://raw.githubusercontent.com/vladmir225/cloudstream-repo-vladmir/main/repo.json

## Ajout dans CloudStream

1. Ouvrir CloudStream 3, Reikai ou CS3D (CloudStream for Windows).
2. Aller dans **Paramètres > Extensions**.
3. Choisir **Add repository** (Ajouter un dépôt).
4. Coller le lien ci-dessus et valider.
5. Installer les extensions souhaitées depuis le dépôt ajouté.

## Contenu

- Sources françaises : zzikozz, yorik100, GramFlix, AMSC, Nikola17 et Replay TV française (aslafy-z).
- Global TMDB : TMDBStream.
- MovieBox : MovieBoxProvider (Phisher).
- Torrents : C411 (c411.org), TorraStream, StreamPlay (avec support torrents via Stremio), StremioBridge / TotalTorrent et StreamioLink.

## Extension C411 (c411.org)

C411 passe par l'API Torznab officielle de c411.org et utilise le moteur torrent intégré à CloudStream (liens `TORRENT` ou `MAGNET`, jamais `VIDEO`).

1. Créer une clé API avec le droit `torznab:read` sur https://c411.org/user/integrations (un compte c411 est nécessaire).
2. Dans CloudStream, ouvrir les réglages de l'extension **C411Provider** (icône engrenage) et coller la clé.
3. Rechercher un film ou une série, par exemple `Dune 2021`, `Dark S01E02` ou `Dark saison 2 episode 3`.

Aucune clé API n'est incluse dans le dépôt ni dans l'extension : elle est stockée uniquement dans les réglages locaux de CloudStream. Les résultats sont triés par seeders décroissants (15 liens maximum) et affichent le nom, la qualité, la taille et le nombre de seeders.

Les liens `.cs3` qui ne répondent pas sont retirés.
