---
description: >-
  Dix-huit arènes de type tenues par des joueurs : défie leur Champion, gagne
  son badge, sa clé et son Pokémon, ou deviens toi-même Champion.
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

### Les trois défis

Contre chaque Champion, tu choisis ton défi dans le menu. Plus le ticket est cher, plus la victoire rapporte :

| Défi | Ticket | Victoire | Après une défaite, à refaire dans |
| --- | --- | --- | :---: |
| **Gratuit** | aucun | le **badge** | 7 jours |
| **Argent** | **Ticket d'Arène Argent** (50 000 $) | le **badge** et la **clé** | 3 jours |
| **Or** | **Ticket d'Arène Or** (200 000 $) | le **badge**, la **clé** et le **Pokémon Champion** | 1 jour |

Chaque défi a son propre délai, et il est compté **par Champion** : perdre le défi gratuit ne bloque ni l'Argent, ni l'Or. Un défi **gagné** est terminé : le menu affiche « Déjà gagné ».

Les tickets s'achètent au [Marchand Shop](economie/marchand-shop.md) (`/shop`), catégorie **Pierres & Held Item**.

### Ce qu'il te faut

* une arène **ouverte**, et son Champion **connecté** ;
* une équipe qui respecte les règles ci-dessous.

### Les règles d'équipe

| Règle | Limite |
| --- | --- |
| Pokémon tenant une **Méga-Gemme** | **1** au plus |
| Pokémon de la **liste interdite** | **Aucun** |
| Autres **légendaires, fabuleux, Paradoxes, Ultra-Chimères et fusions** | **1** au plus, toutes catégories confondues |

**La liste interdite** (elle vaut aussi pour le **Champion**) :

* **Toutes formes confondues** : Rayquaza, Groudon, Kyogre, Xerneas, Zamazenta, Koraidon, Miraidon, Palkia, Lunala, Magearna, Éthernatos, Courrousinge, Cancrelove, Hydragon, Superdofin, Feu-Perçant, Serpente-Eau, Flotte-Mèche, Hotte-de-Fer, Rugit-Lune.
* **Formes précises** : Zacian Épée Suprême (ou tenant l'Épée Rouillée), Sylveroy Cavalier d'Effroi et Cavalier du Froid, Shifours Style Poing Final, Darumacho de Galar, Deoxys Normale, Attaque et Vitesse, Kyurem Noir et Blanc, Méga-Mewtwo Y (ou Mewtwo tenant sa gemme), Necrozma Crinière du Couchant, Ailes de l'Aurore et Ultra.
* **Munja** avec un type Téra **Électrik**.
* Tout Pokémon **Gigamax**. Le **Dynamax** est coupé pendant le combat.

Le combat se joue en **solo** (un Pokémon contre un), **sans objets du sac**. Les deux équipes sont **soignées** avant le combat.

### Le déroulement

1. Tape **`/champion <pseudo>`** avec le pseudo du Champion. Un menu te présente les trois défis : choisis le tien.
2. Le Champion a **60 secondes** pour accepter ou refuser.
3. S'il accepte, ton **ticket est pris** et vous êtes tous les deux envoyés dans l'arène.
4. Vous avez **30 secondes** pour choisir le **Pokémon qui ouvre le combat**. Tu vois l'équipe adverse : passe la souris sur un Pokémon pour lire son talent, son objet, sa nature, son type Téra et ses attaques. Sans choix, c'est le premier de ton équipe.
5. Le combat démarre. Si tu gagnes, ta victoire est **validée automatiquement** : les récompenses de ton défi arrivent tout de suite.

{% hint style="success" %}
Si le Champion **refuse** ou **ne répond pas à temps**, ton ticket n'est **pas** pris.
{% endhint %}

{% hint style="warning" %}
**Quitter le combat, c'est le perdre.** Se déconnecter ou abandonner en plein défi compte comme une défaite, pour le joueur comme pour le Champion. Si tu perds, le ticket est perdu : il faut attendre le délai du défi et en racheter un au `/shop` pour retenter.
{% endhint %}

Si le combat s'arrête sans qu'aucun des deux joueurs l'ait coupé, le défi est annulé : personne ne perd et ton ticket t'est rendu.

***

## Les récompenses

Ce que tu gagnes dépend du défi choisi : le **badge** du type, **1 Clé de la [Box](box-de-type.md)** de ce type (Argent et Or) et le **Pokémon Champion** du type (Or). Quatre arènes n'ont pas de Pokémon Champion : le défi Or n'y est pas proposé.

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

Quand un joueur le défie, le Champion reçoit un message **[DÉFI]** à cliquer (ou `/champion voir`) pour accepter ou refuser. Après le combat, il garde le **ticket utilisé** du challenger en souvenir : ce ticket ne permet plus de défier personne.

{% hint style="warning" %}
Une victoire ne se valide **plus à la main** : elle passe forcément par un défi `/champion`.
{% endhint %}

***

## Commandes

| Commande | Effet |
| --- | --- |
| `/arene` | Menu des arènes : liste, fiches, classement, badges |
| `/champion <pseudo>` | Défier un Champion d'Arène |
| `/champion depart` | Rouvrir le choix du Pokémon de départ |
| `/champion voir` | Champion : répondre au défi en attente |
