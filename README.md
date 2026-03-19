# 🅿️ Système de Parking IA

Système automatique de gestion de stationnement par détection et lecture de plaques via un modèle IA.
## Contexte et définition du problème

Les parkings traditionnels nécessitent une intervention humaine constante pour identifier les véhicules
et calculer les tarifs. Ce projet automatise entièrement ce processus grâce à un modèle IA qui détecte
et lit les plaques en temps réel, sans aucune action manuelle.
## Objectifs

  • Automatiser l'entrée et la sortie des véhicules sans intervention humaine.
  • Calculer le tarif automatiquement selon la durée réelle de stationnement.
  • Centraliser la gestion des incidents et des rapports d'activité.
## Périmètre

Application web interfacée avec des caméras IP, destinée aux exploitants de parkings.
Accessible via navigateur moderne, opérationnelle 24h/24.
## Parties prenantes

  • Conducteur       : Entre et sort via les barrières automatiques.
  • Opérateur        : Gère les incidents et configure les tarifs.
  • Administrateur   : Supervise, consulte les rapports, gère les accès.
  • Modèle IA        : Détecte et lit automatiquement les matricules (acteur système).
## Besoins fonctionnels

  1. Enregistrement entrée   : Lecture matricule → création session → ouverture barrière.
  2. Enregistrement sortie   : Relecture matricule → calcul tarif → affichage montant.
  3. Paiement                : Carte / mobile / espèces → session clôturée → barrière ouverte.
  4. Calcul du tarif         : ceil(durée / 60) × tarifHoraire. Créneaux nuit/week-end supportés.
  5. Gestion incidents       : Alerte opérateur si lecture échoue → saisie manuelle → archivage.
  6. Configuration tarifs    : Modification en temps réel par opérateur ou administrateur.
  7. Rapports                : Sessions, revenus, incidents, taux d'occupation par période.
## Besoins non fonctionnels

  • Performance    : Lecture matricule < 2s. Affichage tarif < 1s.
  • Disponibilité  : 24h/24, 7j/7.
  • Sécurité       : Authentification requise. Données chiffrées.
  • Fiabilité      : Taux de réussite de lecture cible ≥ 95%.
  • Traçabilité    : Chaque action est journalisée (entrée, sortie, incident, paiement).
## Stack technique

  • Modèle IA   : Détection plaque (YOLO) + Lecture OCR
  • Backend     : Python / API REST
  • Frontend    : Interface web responsive
  • Base de données : Sessions, paiements, incidents, tarification
## Contributeurs

  • @contributor1
  • @contributor2
