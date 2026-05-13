# IMG→PROMPT - TODO List

## Fonctionnalités Principales

- [x] Zone de dépôt d'image (drag & drop + clic) avec support PNG, JPG, WEBP
- [x] Sélection du style de prompt (6 options : Photorealistic, Cinematic, Midjourney, DALL·E, Stable Diffusion, Artistic)
- [x] Analyse d'image via Claude et génération de prompt (150-250 mots)
- [x] Affichage structuré du résultat (prompt principal, version courte, prompt négatif, détails techniques, tags)
- [x] Bouton de copie du prompt principal
- [x] Interface dark mode avec Syne + JetBrains Mono
- [x] Palette de couleurs noir / jaune-vert (#e8ff5a)

## Tâches Techniques

- [x] Adapter le composant JSX fourni pour le projet web-db-user
- [x] Créer une procédure tRPC pour l'analyse d'image via Claude
- [x] Configurer les secrets API (Anthropic Claude)
- [x] Implémenter le composant d'upload d'image
- [x] Implémenter le sélecteur de style
- [x] Implémenter l'affichage des résultats
- [x] Tester la génération de prompts
- [x] Valider l'interface et l'UX

## Bugs & Améliorations

(À compléter lors du développement)


## Page Features (Présentation des Fonctionnalités)

- [x] Créer le composant Features.tsx avec les cartes de fonctionnalités
- [x] Implémenter le design cohérent avec le thème dark mode
- [x] Ajouter les descriptions et icônes pour chaque fonctionnalité
- [x] Intégrer la page Features à la navigation
- [x] Ajouter les routes pour accéder à la page Features
- [x] Tester la page Features et valider le design


## Page de Landing

- [x] Créer le composant Landing.tsx avec présentation de l'application
- [x] Ajouter les sections : Hero, Bénéfices, Cas d'usage, CTA
- [x] Implémenter le design cohérent avec le thème dark mode
- [x] Ajouter les animations et transitions
- [x] Intégrer la navigation vers l'application

## Historique des Prompts (V2 - Futur)

- [ ] Créer le composant History.tsx pour afficher l'historique
- [ ] Implémenter la suppression et la modification des prompts
- [ ] Ajouter la recherche et le filtrage par style
- [ ] Ajouter la pagination ou le scroll infini

## Tutoriels Interactifs (V2 - Futur)

- [ ] Intégrer les tutoriels dans ImageToPrompt
- [ ] Créer une page d'aide/FAQ
- [ ] Ajouter les raccourcis clavier et astuces


## Système de Paiement (SUPPRIMÉ - Site 100% Gratuit)

- [x] Système de paiement PayPal supprimé
- [x] Site rendu 100% gratuit et accessible à tous
- [x] Accès illimité sans aucune restriction
- [x] Tous les tests passent (5/5 ✅)

## Chargement d'Image via URL (Nouvelle Fonctionnalité)

- [x] Ajouter un champ d'entrée pour l'URL de l'image
- [x] Implémenter la validation de l'URL
- [x] Télécharger l'image depuis le lien et l'afficher
- [x] Gérer les erreurs (URL invalide, image non trouvée, etc.)
- [x] Tester le chargement d'images via URL

## Boutons de Copie pour Chaque Section (Nouvelle Fonctionnalité)

- [x] Ajouter un bouton de copie pour le prompt principal
- [x] Ajouter un bouton de copie pour la version courte
- [x] Ajouter un bouton de copie pour le prompt négatif
- [x] Implémenter le feedback visuel (changement de couleur/texte)
- [x] Tester tous les boutons de copie

## Amélioration de la Lisibilité - Couleurs (Nouvelle Fonctionnalité)

- [x] Remplacer les lettres grises par des lettres fluo (#e8ff5a)
- [x] Améliorer le contraste et la lisibilité globale
- [x] Tester la nouvelle palette de couleurs
