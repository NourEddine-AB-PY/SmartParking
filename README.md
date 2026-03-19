SmartParking
Système de gestion automatique de stationnement basé sur un modèle IA de détection et lecture de plaques d'immatriculation. Le système calcule le tarif en temps réel selon la durée de stationnement.

 Contexte et problème
La gestion manuelle des parkings est lente, coûteuse et source d'erreurs. Les systèmes actuels nécessitent une intervention humaine constante pour identifier les véhicules et calculer les tarifs. Ce projet automatise entièrement ce processus grâce à un modèle IA capable de détecter et lire les plaques en temps réel.

Objectifs

Automatiser l'entrée et la sortie des véhicules sans intervention humaine
Calculer le tarif de stationnement automatiquement selon la durée réelle
Réduire les incidents grâce à une gestion centralisée des erreurs de lecture
Offrir aux opérateurs et administrateurs un tableau de bord clair et complet


Périmètre
Le projet couvre la création d'un système embarqué et d'une interface web pour la gestion d'un parking. Il s'adresse aux exploitants de parkings publics ou privés de taille moyenne. Le système est accessible via navigateur moderne et interfacé avec des caméras IP standards.

Parties prenantes
ActeurRôleConducteurUtilise le parking, entre et sort via les barrières automatiquesOpérateur ParkingGère les incidents de lecture et configure les tarifsAdministrateurSupervise le système, gère les utilisateurs et consulte les rapportsModèle IAActeur système — détecte et lit automatiquement les matricules

Besoins fonctionnels
1. Enregistrement de l'entrée
Le système détecte le véhicule, lit le matricule et crée une session horodatée. La barrière s'ouvre automatiquement.
2. Lecture du matricule (Modèle IA)
Le modèle détecte la plaque, extrait les caractères et retourne le matricule si le score de confiance est suffisant.
3. Enregistrement de la sortie
Le système retrouve la session ouverte, enregistre l'heure de sortie et déclenche le calcul du tarif.
4. Calcul du tarif
Le tarif est calculé automatiquement : ceil(durée / 60) × tarifHoraire. Les créneaux différenciés (nuit, week-end) sont supportés.
5. Paiement
Le conducteur paie via borne (carte, mobile, espèces). Le paiement est enregistré et la session clôturée.
6. Gestion des incidents
En cas d'échec de lecture, l'opérateur est alerté et peut saisir manuellement le matricule. Chaque incident est archivé.
7. Configuration de la tarification
L'opérateur ou l'administrateur peut modifier les tarifs en temps réel depuis le panneau d'administration.
8. Rapports et statistiques
L'administrateur consulte les sessions, revenus, incidents et taux d'occupation par période.

Besoins non fonctionnels

Performance : Lecture du matricule en moins de 2 secondes. Affichage du tarif en moins de 1 seconde.
Disponibilité : Système opérationnel 24h/24, 7j/7.
Sécurité : Authentification requise pour l'accès à l'interface. Données chiffrées en base.
Fiabilité : Taux de réussite de lecture cible ≥ 95% en conditions normales.
Traçabilité : Toute action (entrée, sortie, incident, modification) est journali
