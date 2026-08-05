# ??? Projet Web Avancé — Billetterie & Réservation d'Événements

**Nom & Prénom :** TAFITA Nazrah Doryssia  
**Sujet Choisi :** Sujet A — Billetterie & Réservation d'événements  
**Stack Technique :** PHP Natif / POO / PSR-4 Composer  

---

## ??? Architecture & Design Patterns Implémentés

1. **State Pattern (Machine à états) :**
   - Emplacement : `src/Services/ReservationState/`
   - Description : Gère de façon stricte le cycle de vie des réservations (`PendingState`, `ConfirmedState`, `PaidState`).
   - Sécurité : Toute transition invalide déclenche l'exception métier `InvalidStateTransitionException`.

2. **Strategy Pattern (Tarification modulable) :**
   - Emplacement : `src/Services/PricingStrategy/`
   - Description : Permet d'interchanger l'algorithme de calcul des prix. La classe `GroupPricingStrategy` applique automatiquement une réduction de 15% dès 5 billets achetés.

3. **Validation & PSR-4 :**
   - Autoloading géré via Composer dans le namespace `App\`.

---

## ?? Comptes de Test (Rôles)

- **Admin :** admin@billetterie.local
- **Organisateur :** orga@billetterie.local
- **Participant :** client@billetterie.local

---

## ?? Lancement Rapide

```bash
composer dump-autoload
php -S localhost:8000
```
