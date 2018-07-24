# Le header.


Le Header est composé de trois parties : 
* Logo de l'entreprise (gauche)
* Date / heure à droite
* Nom  de l'utilisateur (à gauche de la date)

## Le profil
Il est composé d'un avatar et d'un pseudo.
Il est possible de sélectionner un autre  user en cliquant enter sur l'icone profil :  les autres utilisateurs sont visibles les uns à côté des autres, à l'horizontale. Au click sur enter sur le user sélectionné, le nouveau profil est sélectionné, et le menu se réaffiche selon les préférences de ce user.

# Le menu principal.

Le menu principal est un menu horizontal, qui reste focus sur le centre, et les éléments tournent autour à l'infini. Au click sur un élément, on entre dans le sous menu correspondant. Les éléments sont donc accessibles via les flèches <- et -> .

# Le sous menu.

Lorsqu'on clique sur un élément du sous menu, on accède à une modal qui prendra toute la place de la partie principale décrite ci dessous, et différente selon le menu. Autrement, il faudra cliquer sur la flèche du bas pour accéder aux contenus proposés.

Les cinq sous menus sont:
1. Les chaînes 
2. Les enregistrements
3. Les applications
4. Les recommandations de films
5. Les événements spéciaux et promos


# La partie principale.

C'est elle qui propose les contenus préférés du user. Elle est composée de 5 colonnes qui correspondent aux 5 sous menus.

On peut switcher d'une colonne à une autre avec les flèches <- et -> . Si on change de colonne, le focus se fait alors sur le premier élément. 
Pour faire défiler les éléments d'une colonne, on se sert des flèches &uarr; et&darr; . Lorsque le troisième élément est atteint, le focus reste fixe sur ce troisième élément et c'est le contenu qui défile à l'intérieur à l'infini. Lorsque le user refait flèche &uarr; il remonte vers le sous menu en trois clics. 

Lorsque l'on reste plus de trois secondes focus sur un élément, on peut voir:
- Pour les chaînes: le direct avec défilement en dessous qui renseigne le titre, le temps et un résumé.
- Pour les enregistrements: un extrait avec défilement en dessous qui renseigne le titre, le temps et un résumé. 
- Pour les films: la bande annonce, avec bandeau en dessous indiquant infos et résumé du film, ainsi que son prix.

# La modal de customisation du contenu

Cette modal apparait au clic sur les sous-menus:
1. Les chaînes 
2. Les enregistrements
3. Les applications

### Les chaînes

L'utilisateur peut sélectionner / déselectionner ses chaînes favorites, en appuyant sur enter. Si une chaîne est favorite et qu'il tape enter, elle sera enlevée des favoris, à l'inverse, elle sera ajoutée.
Lorsqu'il quittera la page en appuyant sur retour, les éléments seront sauvegardés, et les éléments sur la page d'accueil rechargés.

### Les enregistrements

Les enregistrements sont faits sur une autre page, et sur cette modal, l'utilisateur ne pourra que déselectionner les éléments auparavant choisis. Un bouton valider est disponible pour valider les changements.

### Les applications

L'utilisateur peut sélectionner / déselectionner ses applications favorites, en appuyant sur enter. Si une application est favorite et qu'il tape enter, elle sera enlevée des favoris, à l'inverse, elle sera ajoutée.
Lorsqu'il quittera la page en appuyant sur retour, les éléments seront sauvegardés, et les éléments sur la page d'accueil rechargés.

# Les vignettes

Les vignettes sont les composants qui permettent de voir les contenus. Elle sont composées de : 
* une image
* texte

Elles seront de trois types:
* petites pour les apps
* grandes horizontales pour les films
* moyenne pour les contents et chaînes 

Pour toutes les vignettes au focus : border shadow.

## vignette chaîne et vignette content
 au focus:
* la video se met en marche au bout de 2 sec
* en dessous : chaine + titre (défilement si titre trop long)

## vignette film
au focus:
* la bande annonce se met en marche au bout de 2 sec sur partie haute
* sur partie basse : le titre, réalisateur, le prix , la durée, la langue & le type

## vignette app
Rien de spécial

