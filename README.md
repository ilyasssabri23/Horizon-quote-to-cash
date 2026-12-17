# Horizon Quote-to-Cash Guard

**Salesforce Revenue Cloud + n8n + facture électronique (plateforme agréée en sandbox)**

Projet personnel de démonstration : sécuriser la donnée dès le **Quote**, pour que la facture électronique parte du premier coup.

Horizon est une ETI fictive qui vend des bouteilles de gaz industriel. Depuis le 1er septembre 2026, la réception de factures électroniques est obligatoire pour toutes les entreprises, et leur émission l'est pour les grandes entreprises et les ETI. Une facture rejetée par la plateforme agréée (SIREN faux, adresse incomplète) est une facture encaissée en retard. Ce projet contrôle la donnée en amont, dans le CRM.

![Dashboard](captures/15_dashboard_quote_to_cash.png) 

## Principe

- **Salesforce porte toute la logique métier, en natif** : Discount, Approval Process, Validation Rules, Order, Reports et Dashboard.
- **n8n ne sert que d'intégration avec l'extérieur** : l'API Sirene de l'INSEE et la plateforme agréée SuperPDP.

## Le flow en 7 étapes

| # | Étape | Outil | Ce qui se passe |
| --- | --- | --- | --- |
| 1 | Account vérifié à l'INSEE | n8n | Lit les Accounts non vérifiés (SOQL), interroge l'API Sirene 3.11, écrit raison sociale, `Statut_SIREN__c` (Actif / Cessé / Introuvable), code NAF, TVA intracommunautaire |
| 2 | Discount automatique par palier | Salesforce | Before-save Record-Triggered Flow sur Quote Line Item + Custom Metadata Type `Grille_Remise_Volume__mdt` : 10 → 5 %, 50 → 8 %, 100 → 12 % (Flow, et non Pricing Procedure : voir Limites) |
| 3 | Contrôles avant Accepted | Salesforce | Approval Process au-delà de 15 % ; Validation Rule : pas de Quote en Accepted si l'Account n'est pas Actif à l'INSEE |
| 4 | Order créé et activé | Salesforce Revenue Cloud | Create Order depuis le Quote ; activation impossible sans Billing Address, Shipping Address et Bill To Contact |
| 5 | Facture électronique déposée | n8n + SuperPDP | Construit la facture à partir de l'Order (lignes, Discount, TVA, totaux), la convertit au format CII (EN 16931), la dépose sur la plateforme agréée en sandbox, qui contrôle le format, les mentions et le destinataire |
| 6 | Statut renvoyé sur l'Order | n8n → Salesforce | Lit les statuts officiels fr:200 → fr:203, met à jour l'Order ; un rejet crée une Task pour l'équipe facturation |
| 7 | Pilotage | Salesforce | Dashboard de 6 graphiques : factures par statut, Accounts par Statut SIREN, Discounts par palier, Quotes par Status, montants des Quotes et des Orders par statut de facture |

**Exemple de bout en bout :** 60 bouteilles d'argon à 54,29 € → Discount 8 % (palier 2) → 2 996,81 € HT → Order 00000121 → facture FAC-2026-00000121, 3 596,17 € TTC, déposée puis reçue par l'acheteur de test.

## Contenu du dépôt

```
docs/
  Horizon_Quote_to_Cash_etapes_du_flow.pdf   détail de chaque étape, avec captures
  Horizon_Quote_to_Cash_Guard.pptx           présentation (9 slides)
workflows/
  01_verification_sirene_insee.json          n8n : vérification INSEE des Accounts
  02_emission_facture_superpdp_sandbox.json  n8n : émission de la facture et retour des statuts
  archive/                                   premières versions (Discount calculé par n8n, plateforme simulée)
captures/                                    captures d'écran de la démo
```

## Configuration Salesforce (Developer Edition)

- **Account** : custom fields `SIREN__c` (Unique, External ID), `Raison_Sociale_INSEE__c`, `Statut_SIREN__c` (picklist), `Code_NAF__c`, `TVA_Intracom__c`, `SIREN_Verifie_Le__c` ; Validation Rule de format (9 chiffres).
- **Quote** : Validation Rules « SIREN obligatoire en Accepted » et `Devis_accepte_SIREN_actif` ; Approval Process pour un Discount > 15 %.
- **Quote Line Item** : field `Source_Remise__c` ; Flow « Horizon - Remise de palier automatique ».
- **Order** : fields `Statut_Facture_Electronique__c`, `Numero_Facture__c`, `Date_Emission_Facture__c`, `Motif_Rejet__c`.
- **External Client App** pour n8n (OAuth 2.0 avec PKCE).

## Importer les workflows dans n8n

1. Dans n8n : **Import from File**, puis choisir un fichier du dossier `workflows/`.
2. Remplacer `YOUR-ORG.my.salesforce.com` par le domaine de votre org Salesforce.
3. Créer les credentials (aucun secret n'est inclus dans ce dépôt) :
   - **Salesforce Horizon** : OAuth2 API, grant type PKCE, liée à votre External Client App ;
   - **INSEE Sirene** : Header Auth `X-INSEE-Api-Key-Integration` avec votre clé du portail API de l'INSEE ;
   - **SuperPDP Sandbox** : OAuth2 API, grant type Client Credentials, token URL `https://api.superpdp.tech/oauth2/token`.

## Limites assumées

- **Discount :** la remise par paliers est un Record-Triggered Flow avec un Custom Metadata Type, **pas une Pricing Procedure**. Le Volume Discount natif (Pricing Procedure, Decision Tables) ne s'appliquait pas dans cette Developer Edition, faute de Product Selling Model sur les produits.
- **Facture :** elle est construite par n8n à partir de l'Order. Revenue Cloud Billing est disponible en Developer Edition, mais n'a pas été configuré : **choix de périmètre**, le projet se concentre sur la qualité de la donnée et la plateforme agréée.
- **Sandbox SuperPDP :** la plateforme n'accepte que ses entreprises de test. La facture déposée garde donc le vendeur et l'acheteur de test fournis par SuperPDP ; les lignes, le Discount, la TVA, les totaux et le numéro viennent de l'Order Salesforce. En production, l'acheteur serait identifié par son SIREN vérifié à l'INSEE.
- **Filtre d'émission :** le workflow facture les Orders dont l'Account a un SIREN, sans vérifier qu'il est Actif (la Validation Rule bloque déjà le Quote en amont).
- n8n tourne en local, avec un déclenchement manuel.

## Évolutions pour la production

- Pricing Procedure et Decision Table de volume natives, à la place du Flow.
- Déclenchement par Platform Event à l'activation de l'Order ; middleware hébergé.
- Revenue Cloud Billing pour générer la facture (Billing Schedule, puis Invoice) ; n8n, MuleSoft ou un connecteur de la plateforme uniquement pour la transmission à la plateforme agréée choisie par le client.
- Second filet de sécurité dans le workflow d'émission : `AND Account.Statut_SIREN__c = 'Actif'`.
- Nouvelles mentions obligatoires de la réforme dans la facture : SIREN du client, adresse de livraison si différente, catégorie de l'opération (biens, services ou mixte).
- OmniStudio : FlexCard pour afficher le statut INSEE sur l'Account, Integration Procedures pour les appels à l'INSEE et à la plateforme agréée.
- Revérification périodique du SIREN ; suivi des statuts jusqu'à l'encaissement (fr:212).

## Données

Horizon et Industrie Durand sont fictifs. Le SIREN de 2PACE, une entreprise réelle dont les données SIRENE sont publiques, sert uniquement à tester l'API de l'INSEE. Toutes les factures ont été émises dans le bac à sable SuperPDP, entre deux entreprises de test : aucune facture réelle n'a été transmise.

---

Ilyass Sabri · MSc Finance & Risk Management (Master 2), ISC Paris · [LinkedIn](https://www.linkedin.com/in/ilyass-sabri)
