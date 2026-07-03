# TP XML - Relevé de Compte Bancaire

## Contexte

Ce dépôt contient les livrables du TP portant sur la gestion de relevés de comptes
bancaires au format XML. Chaque document `<releve>` (identifié par un `RIB`) contient
une `dateReleve`, un `solde` et un ensemble d'`<operations>` (bornées par `dateDebut`
et `dateFin`), chaque `<operation>` étant caractérisée par un `type` (CREDIT ou DEBIT),
une `date`, un `montant` et une `description`.

## Sommaire des livrables

| #   | Consigne du TP                                                                                          | Fichier associé                                                                                       |
| --- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| 1   | Structure graphique de l'arbre XML                                                                      | [01_arbre_xml.svg](01_arbre_xml.svg)                                                                  |
| 2   | Définition de la DTD + exemple XML conforme                                                             | [02_releve.dtd](02_releve.dtd) — exemple : [02_releve_valide_dtd.xml](02_releve_valide_dtd.xml)       |
| 3   | Définition du schéma XSD + exemple XML conforme                                                         | [03_releve.xsd](03_releve.xsd) — exemple : [03_releve_valide_xsd.xml](03_releve_valide_xsd.xml)       |
| 4   | Transformation XSLT vers HTML : affichage de toutes les données, avec totaux des débits et des crédits  | [04_releve_vers_html.xsl](04_releve_vers_html.xsl) → sortie : [04_resultat.html](04_resultat.html)    |
| 5   | Transformation XSLT vers HTML : affichage des opérations de type CREDIT uniquement                      | [05_operations_credit.xsl](05_operations_credit.xsl) → sortie : [05_resultat_credit.html](05_resultat_credit.html) |

## Contrôles effectués

L'ensemble des validations et transformations a été vérifié avec `lxml` :

- `02_releve_valide_dtd.xml` respecte la DTD `02_releve.dtd`
- `03_releve_valide_xsd.xml` respecte le schéma `03_releve.xsd`
- La feuille `04_releve_vers_html.xsl`, appliquée à `03_releve_valide_xsd.xml`, génère correctement `04_resultat.html` avec les totaux débit/crédit
- La feuille `05_operations_credit.xsl`, appliquée à `03_releve_valide_xsd.xml`, génère correctement `05_resultat_credit.html` en ne listant que les opérations de type CREDIT