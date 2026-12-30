# CampusImpact

**Quels événements allient un faible coût par présence et une satisfaction élevée ?**

CampusImpact est un projet de base de données Oracle destiné à l’ADEI et aux clubs de l’INSEA. Il vise à les aider à répartir les financements et à programmer les prochains événements.

Le modèle rapproche les dépenses engagées, les présences réelles et les avis recueillis. Il permettra aussi de comparer le financement demandé à l’aide accordée par l’ADEI et de repérer les écarts par rapport au budget prévisionnel.

**État du projet** : Le modèle conceptuel de données (MCD) et le modèle logique de données (MLD) sont validés. Les scripts Oracle et les tests restent à réaliser.

## Modèle conceptuel de données

Les rectangles représentent les entités et les losanges les associations. Le premier attribut de chaque entité est son identifiant. Chaque cardinalité se lit depuis l’entité vers l’association.

```mermaid
flowchart TB
    C["<b>CLUB</b><br/>id_club<br/>nom_club<br/>domaine<br/>date_creation"]
    P["<b>PARTICIPANT</b><br/>id_participant<br/>nom<br/>prenom<br/>type_participant<br/>etablissement<br/>filiere"]
    E["<b>EVENEMENT</b><br/>id_evenement<br/>nom_evenement<br/>type_evenement<br/>date_debut<br/>date_fin<br/>lieu_principal<br/>ouvert_externes<br/>budget_previsionnel<br/>montant_demande<br/>montant_accorde"]
    F["<b>OPERATION_FINANCIERE</b><br/>id_operation<br/>nature<br/>montant<br/>date_operation<br/>categorie<br/>libelle<br/>tiers<br/>statut"]
    O{"ORGANISATION"}
    I{"<b>PARTICIPATION</b><br/>date_inscription<br/>presence<br/>note_satisfaction<br/>commentaire"}
    G{"GENERER"}
    C ---|"0,N"| O
    O ---|"1,N"| E
    P ---|"0,N"| I
    I ---|"0,N"| E
    E ---|"0,N"| G
    G ---|"1,1"| F
    classDef entite fill:#DBEAFE,stroke:#1D4ED8,color:#172554
    classDef association fill:#DCFCE7,stroke:#15803D,color:#14532D
    class C,P,E,F entite
    class O,I,G association
```

| Association | Règle de gestion |
| --- | --- |
| ORGANISATION | Un club peut organiser zéro à plusieurs événements. Chaque événement a au moins un club organisateur. |
| PARTICIPATION | Un participant peut s’inscrire à zéro à plusieurs événements. Un événement peut avoir zéro à plusieurs inscrits. Une seule inscription est admise par couple participant–événement. |
| GENERER | Un événement peut avoir zéro à plusieurs opérations financières. Chaque opération concerne exactement un événement. |

## Modèle logique de données

Le MLD comprend **six tables, six clés primaires (PK) et cinq clés étrangères (FK)**. Les quatre entités donnent chacune une table. Les deux associations plusieurs-à-plusieurs donnent les tables `ORGANISATION` et `PARTICIPATION`.

| Table | Clé primaire | Autres colonnes |
| --- | --- | --- |
| `CLUB` | `id_club` | nom_club, domaine, date_creation |
| `EVENEMENT` | `id_evenement` | nom_evenement, type_evenement, date_debut, date_fin, lieu_principal, ouvert_externes, budget_previsionnel, montant_demande, montant_accorde |
| `PARTICIPANT` | `id_participant` | nom, prenom, type_participant, etablissement, filiere |
| `OPERATION_FINANCIERE` | `id_operation` | nature, montant, date_operation, categorie, libelle, tiers, statut, id_evenement |
| `ORGANISATION` | `(id_club, id_evenement)` | Aucune |
| `PARTICIPATION` | `(id_participant, id_evenement)` | date_inscription, presence, note_satisfaction, commentaire |

### Clés étrangères et règles d’intégrité

| Clé étrangère | Clé référencée |
| --- | --- |
| `OPERATION_FINANCIERE.id_evenement` | `EVENEMENT.id_evenement` |
| `ORGANISATION.id_club` | `CLUB.id_club` |
| `ORGANISATION.id_evenement` | `EVENEMENT.id_evenement` |
| `PARTICIPATION.id_participant` | `PARTICIPANT.id_participant` |
| `PARTICIPATION.id_evenement` | `EVENEMENT.id_evenement` |

L’association `GENERER` se traduit par la clé étrangère `OPERATION_FINANCIERE.id_evenement`. La contrainte `NOT NULL` impose de renseigner l’événement et la clé étrangère vérifie son existence. Plusieurs opérations peuvent référencer le même événement.

Dans chaque table associative, les deux clés étrangères forment ensemble la clé primaire. Chaque couple est unique. Un événement peut ainsi avoir plusieurs clubs organisateurs, et une personne peut s’inscrire à plusieurs événements sans pouvoir s’inscrire deux fois au même.

**Point à vérifier lors de l’implémentation** — Les clés étrangères seules ne garantissent pas que chaque événement possède au moins un club organisateur. Cette règle nécessitera un contrôle complémentaire.

## Choix de conception

### Organisation et programmation

Les clubs ne disposent pas d’une enveloppe annuelle prédéfinie. Même en cas de coorganisation, les clubs déposent une demande commune. Le budget appartient donc à l’événement.

Un événement peut durer plusieurs jours et occuper plusieurs salles. Le modèle conserve la période globale, avec une fin strictement postérieure au début, et le lieu principal lorsqu’il est connu. Il permet de repérer des chevauchements de dates, mais pas de vérifier les réservations salle par salle.

### Inscriptions, présences et satisfaction

L’ouverture aux externes dépend de l’événement. Les profils possibles sont les étudiants de l’INSEA, les étudiants externes, les lauréats, les professionnels et le grand public. L’établissement et la filière peuvent rester sans valeur selon le profil.

L’inscription préalable est obligatoire. La présence et l’avis dépendent du couple participant–événement, ce qui explique leur place dans `PARTICIPATION`.

| Valeur de `presence` | Signification | Évaluation |
| --- | --- | --- |
| `NULL` | Présence encore inconnue | Aucune |
| `0` | Absence constatée | Aucune |
| `1` | Présence confirmée | Note facultative de 1 à 5, entière, avec commentaire facultatif si une note est fournie |

### Financement et dépenses

| Donnée | Interprétation |
| --- | --- |
| `budget_previsionnel` | Coût total estimé de l’événement |
| `montant_demande` | Somme sollicitée auprès de l’ADEI |
| `montant_accorde` | Décision en attente (`NULL`), refus (`0`) ou financement partiel ou intégral (montant positif) |
| Dépenses engagées | Somme des dépenses enregistrées, payées ou en attente |

Chaque opération porte un montant strictement positif en dirhams. Sa nature indique le sens du mouvement. Une dépense est en attente ou payée. Une recette est en attente ou encaissée. Les recettes peuvent provenir de l’ADEI, de plusieurs sponsors, de la billetterie ou d’autres contributions.

Le montant accordé décrit une décision. Lorsque l’ADEI verse les fonds, seule la recette encaissée entre dans le calcul du solde de trésorerie.

## Indicateurs pour les décisions de l’ADEI

L’apport du projet consiste à rapprocher le coût par présence de la satisfaction moyenne et du taux de réponse. Par exemple, pour un événement fictif avec 3 000 DH de dépenses, 100 inscrits, 75 présents et 15 avis, le coût est de **40 DH par présence** et le taux de réponse de **20 %**. Même une très bonne moyenne ne décrit alors que l’avis d’un présent sur cinq.

Les calculs respecteront trois précautions.

- Regrouper séparément les opérations et les participations par événement avant de les rapprocher, pour éviter de compter chaque dépense une fois par inscrit.
- Compter une seule fois le budget d’un événement coorganisé dans les totaux globaux. La répartition entre clubs reste à définir pour les comparaisons financières par club.
- Exclure les avis manquants de la moyenne et laisser le coût par présence indéfini lorsqu’aucune présence n’est confirmée.

## Exécution prévue

Les scripts seront préparés pour un schéma Oracle vide, puis exécutés dans cet ordre.

1. `01_schema.sql` : création des tables et des contraintes.
2. `02_data.sql` : insertion d’au moins 100 lignes entièrement fictives, avec des valeurs manquantes et des parents sans correspondance.
3. `03_queries.sql` — dix questions métier et leurs requêtes, avec résultats à documenter après exécution.
4. `04_transaction.sql` — démonstration commentée de la correction d’une erreur dans une transaction.
