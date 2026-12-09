# Teranga Subs 🇸🇳

**Sous-titres rapides pour les créateurs de contenu au Sénégal.**

Teranga Subs est un outil web gratuit qui permet de transcrire des vidéos en français, avec des passages en wolof, de corriger les transcriptions et d'exporter des sous-titres au format SRT.

## Fonctionnalités

- Import de fichiers audio et vidéo.
- Transcription avec Whisper via l'API Groq.
- Correction manuelle des transcriptions.
- Glossaire personnalisé pour les noms et expressions en wolof.
- Synchronisation des segments avec la vidéo.
- Export au format SRT.
- Copie du texte et export des corrections en JSON.

## Technologies

- HTML
- CSS
- JavaScript
- API Groq (Whisper)
- GitHub Pages

Aucune installation de Node.js ou compilation n'est nécessaire.

## Installation et utilisation

1. Ouvrir le site Teranga Subs.
2. Créer un compte gratuit sur https://console.groq.com/, puis créer une clé dans la section API Keys et la copier.
3. Ouvrir les réglages de Teranga Subs.
4. Coller la clé dans le champ prévu.
5. Choisir une vidéo ou un fichier audio.
6. Cliquer sur Transcrire.
7. Corriger les passages mal reconnus.
8. Télécharger le fichier SRT.

## Confidentialité et sécurité

- Aucune clé API n'est intégrée au code source.
- Ne jamais publier sa clé API sur GitHub.
- La clé est conservée dans le stockage local du navigateur.
- La clé est transmise directement à l'API Groq lors des demandes de transcription.
- Les fichiers audio sont envoyés à Groq pour traitement.

Utilisez uniquement votre propre clé API et consultez les conditions de confidentialité de Groq.

## Limites actuelles

- Durée maximale : 13 minutes par fichier.
- Une connexion Internet est nécessaire pour la transcription.
- Whisper ne gère pas officiellement le wolof : les passages en wolof seront souvent mal transcrits et devront être corrigés à la main (le glossaire aide pour les mots récurrents).
- Les limites gratuites de Groq peuvent changer : voir console.groq.com.

## Hébergement

Le projet est conçu pour être hébergé gratuitement avec GitHub Pages.

Aucune compilation n'est nécessaire.

## Public cible

Monteurs vidéo, community managers, journalistes et créateurs de contenu au Sénégal.

## Licence

Licence MIT. Voir le fichier [LICENSE](LICENSE).
