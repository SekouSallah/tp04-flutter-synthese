# TP04 — Application de synthèse Flutter

---

Ce TP est un peu plus conséquent. Il combine des concepts de POO en Dart avec une application Flutter qui exploite navigation, state management et API REST.

## Structure

Le projet suit une organisation modulaire :

```
app_synthese/lib/
├── main.dart                        → MaterialApp, routes nommées
├── global/
│   └── global_parameters.dart       → Table de routage, menu du drawer
├── models/
│   ├── personne.dart                → Héritage Personne → Salarié
│   ├── point.dart                   → Constructeurs, surcharge d'opérateur
│   ├── rectangle.dart               → Deux implémentations (simple + géométrique)
│   ├── shape.dart                   → Classe abstraite Shape
│   ├── circle.dart                  → Cercle avec calculs géométriques
│   ├── geometric_design.dart        → Agrégation de formes, sérialisation JSON
│   ├── contact.dart                 → Modèle Contact pour la CRUD
│   └── tic_tac_toe.dart             → Logique du morpion
├── pages/
│   ├── home_page.dart, counter_page.dart, contacts_page.dart
│   ├── meteo_page.dart, gallery_page.dart
│   ├── login_page.dart, tic_tac_toe_page.dart
├── services/
│   └── weather_service.dart         → API Open-Meteo
└── widgets/
    ├── my_drawer.dart, drawer_header_widget.dart, drawer_item_widget.dart
```

## Pages de l'application

| Page | Route | Description |
|---|---|---|
| Home | `/` | Page d'accueil avec Drawer personnalisé |
| Counter | `/counter` | Compteur avec boutons + et -, StatefulWidget |
| Contacts | `/contacts` | Liste de contacts avec formulaire d'ajout en mémoire |
| Météo | `/meteo` | Prévisions horaires Open-Meteo (géocodage + température) |
| Gallery | `/gallery` | Grille d'icônes Material Design |
| Login → Morpion | `/login` | Navigation avec passage de données (nom du joueur vers le jeu) |

## Modèle POO

Le modèle orienté objet reprend les exercices du support de cours et du PDF :

- **Personne / Salarié** : Héritage simple avec méthode `sePresenter()` et gestion de salaire
- **Point** : Surcharge de l'opérateur `+`, constructeurs nommés (`Point.origin()`), factory (`Point.from()`), sérialisation JSON
- **Shape → Rectangle / Circle** : Classe abstraite avec périmètre, aire et polymorphisme
- **GeometricDesign** : Agrégat de formes pouvant être sérialisé en JSON

J'ai fusionné les versions du PDF et du fichier info.md pour avoir un modèle complet sans dupliquer le code.

## Tests

18 tests automatisés couvrent l'ensemble des fonctionnalités :

- `test/oop_test.dart` — 10 tests (Personne, Point, Circle, Rectangle, GeometricDesign)
- `test/tic_tac_toe_test.dart` — 3 tests (victoire, case occupée, grille pleine)
- `test/weather_service_test.dart` — 2 tests API (géocodage, prévisions)
- `test/widget_test.dart` — 3 tests widget (Counter, Contacts, navigation Login→Morpion)

## Captures

![app-synthese-1](./screenshots/app-synthese-1.png)

![app-synthese-2](./screenshots/app-synthese-2.png)

![app-synthese-3](./screenshots/app-synthese-3.png)

![app-synthese-4](./screenshots/app-synthese-4.png)

![app-synthese-5](./screenshots/app-synthese-5.png)

![app-synthese-6](./screenshots/app-synthese-6.png)

![app-synthese-7](./screenshots/app-synthese-7.png)

![app-synthese-8](./screenshots/app-synthese-8.png)

## Build

```bash
cd app_synthese
flutter pub get
flutter test
flutter run
```

## Remarques

- Pour la météo, j'ai adapté l'API de démonstration du PDF vers Open-Meteo qui fonctionne sans clé
- Le logo du Drawer utilise une icône Material (`Icons.school`) faute d'avoir le fichier image du support
- Quelques adaptations ont été nécessaires pour les API Flutter dépréciées (ex: `bodyText2` supprimé dans Flutter 3)
