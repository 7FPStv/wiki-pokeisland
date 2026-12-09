---
description: >-
  Dix-huit arènes de type tenues par des joueurs : défie leur Champion avec un
  Ticket d'Arène, gagne son badge, ou deviens toi-même Champion.
icon: shield-halved
---

# Arènes de Champions

À côté des [arènes du PokéWorld](pokeworld/arenes.md) tenues par des PNJ, PokeIsland a **18 arènes de type**, chacune confiée à un **joueur** : son **Champion**. Tu le défies en vrai combat joueur contre joueur, et une victoire te rapporte le **badge** du type et ses récompenses.

Tout part de deux commandes : **`/arene`** pour voir les arènes, **`/champion <pseudo>`** pour défier un Champion.

{% hint style="info" %}
Tu cherches les arènes à capturer au spawn ? Elles ont leur propre page : [**Balise d'arènes**](balise.md).
{% endhint %}

***

## Le menu `/arene`

Le menu affiche les 18 arènes. Chaque carte porte le type, le pseudo du Champion et une pastille d'état :

| Pastille | Ce que ça veut dire |
| --- | --- |
| 🟢 **OUVERTE** | Le Champion accepte les défis. |
| 🔴 **FERMÉE** | Le Champion ne prend pas de défi pour le moment. |
| ⚪ **SANS CHAMPION** | L'arène n'a pas encore de Champion. |

Clique sur une arène pour ouvrir sa **fiche** :

* son **Champion** et les **récompenses** de l'arène ;
* le **bilan** du Champion : combats, victoires, défaites, série en cours ;
* le **classement** des arènes, de la mieux défendue à la moins bien défendue ;
* le bouton **ME TÉLÉPORTER**, qui t'emmène à l'arène.

Le bouton **MES BADGES** montre les 18 badges, et ceux que tu as déjà gagnés.

***

## Défier un Champion

### Ce qu'il te faut

* un **Ticket d'Arène** dans ton inventaire : il s'achète au [Marchand Shop](economie/marchand-shop.md) (`/shop`), catégorie **Pierres & Held Item** ;
* une arène **ouverte**, et son Champion **connecté** ;
* une équipe qui respecte les règles ci-dessous.

### Les règles d'équipe

| Règle | Limite |
| --- | --- |
| Pokémon tenant une **Méga-Gemme** | **1** au plus |
| **Légendaires Uber** | **Interdits** |
| Autres **légendaires, fabuleux, Paradoxes, Ultra-Chimères et fusions** | **1** au plus, toutes catégories confondues |

Les **légendaires Uber** sont les légendaires « restreints » : Mewtwo, Lugia, Ho-Oh, Kyogre, Groudon, Rayquaza, Dialga, Palkia, Giratina, Reshiram, Zekrom, Kyurem, Xerneas, Yveltal, Zygarde, Cosmog, Cosmovum, Solgaleo, Lunala, Necrozma, Zacian, Zamazenta, Éthernatos, Sylveroy, Koraidon, Miraidon et Terapagos. Un seul d'entre eux dans ton équipe et le défi est refusé.

L'interdiction des légendaires Uber vaut **aussi pour le Champion** : il ne peut pas accepter un défi tant qu'il en a un dans son équipe.

Le combat se joue en **solo** (un Pokémon contre un). Les deux équipes sont **soignées** avant le combat.

### Le déroulement

1. Tape **`/champion <pseudo>`** avec le pseudo du Champion. Un menu te présente le défi : confirme.
2. Le Champion a **60 secondes** pour accepter ou refuser.
3. S'il accepte, ton **Ticket d'Arène est pris**, vous êtes tous les deux envoyés dans l'arène, et le combat démarre tout seul.
4. Si tu gagnes, ta victoire est **validée automatiquement** : badge et récompenses arrivent tout de suite.

{% hint style="success" %}
Si le Champion **refuse** ou **ne répond pas à temps**, ton ticket n'est **pas** pris.
{% endhint %}

{% hint style="warning" %}
**Quitter le combat, c'est le perdre.** Se déconnecter ou abandonner en plein défi compte comme une défaite, pour le joueur comme pour le Champion. Si tu perds, le ticket est perdu : il faut en racheter un au `/shop` pour retenter.
{% endhint %}

Si le combat s'arrête sans qu'aucun des deux joueurs l'ait coupé, le défi est annulé : personne ne perd et ton ticket t'est rendu.

***

## Les récompenses

Chaque arène donne ses récompenses **une seule fois par joueur**. Les 18 arènes donnent le **badge** de leur type et **1 Clé de la Box** de ce type. Quatorze d'entre elles donnent aussi un **Pokémon Champion** du type.

| Arène | Pokémon Champion offert |
| --- | --- |
| Normal | Lockpin |
| Feu | Pyrax |
| Eau | Amphinobi |
| Plante | — |
| Électrik | Raichu d'Alola |
| Glace | Feunard d'Alola |
| Combat | Braségali |
| Poison | — |
| Sol | Ursaking Lune Vermeille |
| Vol | Étouraptor |
| Psy | Gardevoir |
| Insecte | — |
| Roche | — |
| Spectre | Malvalame |
| Dragon | Tranchodon |
| Ténèbres | Clamiral d'Hisui |
| Acier | Métalosse |
| Fée | Azumarill |

{% hint style="info" %}
Ces badges ne sont pas ceux des arènes PNJ du PokéWorld : ils ont leur propre collection, visible par **MES BADGES** dans `/arene`. Pour les autres, voir [Badges](badges.md).
{% endhint %}

***

## Être Champion

Les Champions sont **choisis par le staff**, sur candidature. Il y a **un Champion par type**.

Depuis `/arene`, un Champion ouvre le menu de gestion de son arène. Il peut :

* **ouvrir et fermer** son arène quand il veut ;
* poser le **point d'arrivée** des visiteurs ;
* poser les **deux places de combat**, celle du Champion et celle du joueur (30 blocs d'écart au plus) ;
* suivre ses **derniers combats** et la liste des joueurs qui l'ont battu.

Quand un joueur le défie, le Champion reçoit un message **[DÉFI]** à cliquer (ou `/champion voir`) pour accepter ou refuser. Après le combat, il garde le **Ticket d'Arène utilisé** du challenger en souvenir : ce ticket ne permet plus de défier personne.

{% hint style="warning" %}
Une victoire ne se valide **plus à la main** : elle passe forcément par un défi `/champion`.
{% endhint %}

***

## Commandes

| Commande | Effet |
| --- | --- |
| `/arene` | Menu des arènes : liste, fiches, classement, badges |
| `/champion <pseudo>` | Défier un Champion d'Arène |
| `/champion voir` | Champion : répondre au défi en attente |
