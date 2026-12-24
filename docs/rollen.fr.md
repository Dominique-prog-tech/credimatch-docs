---
description: "Rôles et droits dans CrediMatch : attribuer un ensemble de droits à des utilisateurs, comme Voir tous les bureaux pour le back-office."
---

# Rôles & droits

Un rôle est un ensemble de droits. Vous créez un rôle, choisissez les droits qui en font partie et l'attribuez à des
utilisateurs. Vous donnez ainsi par exemple au back-office le droit de voir tous les [bureaux](kantoren.md).

![L'écran Rôles & droits avec le rôle Backoffice choisi, le droit Voir tous les bureaux coché et un utilisateur](images/rollen-fr.png "Rôles & droits")

## Ouvrir l'écran

Dans le menu, sous **Organisation**, cliquez sur **Rôles**. Cet écran est destiné à l'administrateur de votre
organisation.

## Le rôle système

Le rôle **Administrateur du client** a toujours tous les droits, y compris ceux qui s'ajoutent plus tard. Vous ne pouvez ni le
supprimer ni modifier ses droits. Qui a ce rôle gère votre organisation dans CrediMatch.

## Créer un rôle

1. Sous **Rôles**, tapez le nom dans le champ **Nouveau rôle**, par exemple *Back-office*.
2. Cliquez sur **Ajouter**. Le rôle apparaît dans la liste et est aussitôt sélectionné.

## Les droits d'un rôle

1. Cliquez sur le rôle.
2. Dans la colonne **Droits**, cochez ce que le rôle permet.
3. Cliquez sur **Enregistrer les droits**. À côté du bouton apparaît **enregistré**.

| Droit | Ce qu'il donne |
|---|---|
| **Voir tous les bureaux** | tous les bureaux de votre organisation, y compris ceux auxquels l'utilisateur n'est pas rattaché |
| **Voir la corbeille** | ouvrir la [corbeille](prullenbak.md) |
| **Restaurer des enregistrements** | remettre un élément de la corbeille |
| **Gérer les banques et paramètres** | choisir avec quelles [banques](banken.md) votre organisation travaille |
| **Utiliser l'écran d'essai** | ouvrir l'[écran d'essai](proefscherm.md) : vérifier un cas fictif auprès des banques |
| **Supprimer définitivement des dossiers** | [supprimer définitivement](dossiers.md#supprimer-definitivement-un-dossier) un dossier. Cette action est irréversible |

## Attribuer un rôle à des utilisateurs

Cliquez sur le rôle et cochez à droite, sous **Utilisateurs**, ceux qui reçoivent le rôle. Décocher retire le rôle.

- **Un nouveau rôle** s'applique dès que l'utilisateur se reconnecte.
- **Un rôle retiré** cesse de s'appliquer dans les cinq minutes. Un utilisateur connecté à ce moment doit se reconnecter
  et perd ce qui n'est pas encore enregistré.

## Supprimer un rôle

Cliquez sur le rôle, puis sur **Supprimer le rôle**. Les utilisateurs qui l'avaient perdent les droits qu'il donnait.

## Erreurs fréquentes

!!! warning "Droits cochés mais pas enregistrés"
    Une coche dans la colonne **Droits** ne s'applique qu'après **Enregistrer les droits**. Les utilisateurs du rôle,
    eux, se cochent sans bouton d'enregistrement.
