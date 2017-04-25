Bienvenue sur le wiki de Flan411!

Le but du projet est de réaliser un navigateur de torrent permettant de télécharger des séries ou des films avec le *client torrent par défaut* de l'utilisateur. Ce navigateur permettrait à l'utilisateur de profiter de sites de torrents sans publicité.

# Fonctionnalités primaires

* Authentification à l'API [T411](http://www.t411.li/).
* Rechercher des torrents.
* Lister les résultats de la recherche.
* Proposer le téléchargement.
* Ouverture du fichier `.torrent` avec le client torrent par défaut de l'utilisateur.


# Fonctionnalités secondaires

* Paginer les résultats d'une recherche.
* Connexion à d'autres API.
* Afficher l'affiche de la série/film.
* Permettre de choisir un épisode précis.
* Afficher des infos d'un épisode (titre, synopsis, etc.).
* S'abonner à des séries (séries favorites).
* Vérifier automatiquement si des nouveaux épisodes sont disponibles et proposer leur téléchargement.

# Liens utiles

## HTTP

* [Modification des headers de la requête HTTP pour y insérer un token d'authentificaiton](http://stackoverflow.com/questions/14627399/setting-authorization-header-of-httpclient)
* ~~[Gérer les réponse HTTP contenant des fichiers](https://blogs.msdn.microsoft.com/henrikn/2012/02/17/httpclient-downloading-to-a-local-file/)~~
* [Gérer le téléchargement de fichier avec WebRequest](http://stackoverflow.com/a/9858048)

## MVVM (Model View ViewModel)
* [Simple navigation technique in WPF using MVVM](https://social.technet.microsoft.com/wiki/contents/articles/30898.simple-navigation-technique-in-wpf-using-mvvm.aspx)
* [Tutoriel de la documentation officielle](https://msdn.microsoft.com/en-us/library/gg430857(v=pandp.40).aspx)
* [Tutoriel Model-View-ViewModel pattern](https://www.tutorialspoint.com/mvvm/index.htm)
* [Recommandations pour le pattern MVVM](https://blog.rsuter.com/recommendations-best-practices-implementing-mvvm-xaml-net-applications/)
* [Explication supplémentaire sur le databinding en MVVM](http://www.supinfo.com/articles/single/472-wpf-mvvm-data-binding)
* [Navigation d'une vue à une autre](https://rachel53461.wordpress.com/2011/12/18/navigation-with-mvvm-2/)
* [Navigation en MVVM](https://social.technet.microsoft.com/wiki/contents/articles/30898.simple-navigation-technique-in-wpf-using-mvvm.aspx)
* [Switching between WPF XAML views using MVVM DataTriggers](http://www.technical-recipes.com/2016/switching-between-wpf-xaml-views-using-mvvm-datatriggers/)
* [Beginner MVVM Navigation Part 1](http://www.markodevcic.com/post/Beginner_MVVM_Navigation_Part_1/)
* [How to switch views in MVVM app](https://social.msdn.microsoft.com/Forums/vstudio/en-US/95b7b61b-909d-4eb1-b2ed-5af9d8d38041/how-to-switch-views-in-mvvm-app?forum=wpf)
* [worlds-simplest-csharp-wpf-mvvm-example](https://github.com/MarkWithall/worlds-simplest-csharp-wpf-mvvm-example)
* [WPF MVVM navigate views](http://stackoverflow.com/a/19654812)

## Templating avec des objets

* [ItemsControl](http://www.wpf-tutorial.com/list-controls/itemscontrol/)

## Gestion des images

Utile pour l'affichage des posters des films/séries depuis OMDb.

* [Showing image in WPF using the URL link](http://stackoverflow.com/a/18435921)
* [Image loading from web in wpf/surface](http://stackoverflow.com/a/4375543)

## Styler des composants WPF

* [Dictionnaire de ressources (Resources Dictionnary)](http://stackoverflow.com/questions/1443033/wpf-and-external-css-file)

## Animations

* [Package Font Awesome](https://github.com/charri/Font-Awesome-WPF/blob/master/README-WPF.md)

## The schaeferic zone

* [Outils de cryptographie proposés par .NET](https://msdn.microsoft.com/de-de/library/system.security.cryptography(v=vs.110).aspx)

## APIs

APIs qui pourraient être utilisées.

* [Liste plutôt exhaustive d'APIs permettant de récupérer les informations d'un film ou d'une série](https://github.com/toddmotto/public-apis#video)
* [Documentation de l'API T411](https://api.t411.li/)
* [Documentation de l'API TVShowTime](https://api.tvshowtime.com/doc)
* [The Open Movie Database (OMDb)](http://www.omdbapi.com/)