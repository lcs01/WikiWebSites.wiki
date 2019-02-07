[lien openclassroom](https://openclassrooms.com/fr/courses/3306901-creez-des-pages-web-interactives-avec-javascript/3722361-utilisez-des-api-web)

En informatique, une interface de programmation applicative(API) est un ensemble normalisé de classes, de méthodes ou de fonctions qui sert de façade par laquelle un logiciel offre des services à d'autres logiciels. Wikipédia


appels ajax (requete ajax) 

 - theMoviedB

  - restclient

 - les csv 


 - clé 

 - Postman 

 - var : https://api.themoviedb.org/3/discover/movie?api_key=%22+myMmoviesApiKey+%22&language=en-US&sort_by=popularity.desc&include_adult=false&include_video=false&page=1

 - Créer un compte puis une key sur moviedb 

 - créer un fichier js et y implanter l'url de themoviedb avec l'api key 

```JS
 let url = "https://api.themoviedb.org/3/discover/movie?api_key=36cdd1c98b22cc020a7dd736f927707d"; 
```



 Les principaux points à retenir de ce chapitre sont les suivants.

    Une API est un ensemble de services offert par un logiciel à d'autres logiciels. Grâce aux API, les programmes informatiques peuvent interagir entre eux.

    Les API web sont des API accessibles via HTTP ou HTTPS. Elles utilisent souvent le format JSON. Il existe d'autres types d'API, accessibles via d'autres protocoles.

    On consomme une API web dans un programme au moyen d'un appel AJAX. Auparavant, il faut étudier sa documentation ou la tester à l'aide d'une extension de navigateur comme RESTClient ou Postman.

    De plus en plus de sites et de services en ligne proposent des API web. Certaines sont ouvertes tandis que d'autres sont soumises à authentification, par exemple au moyen d'une clé d'accès.





 - a mettre dans wiki temrinal/ scripshell =  Utiliser la commande dpkg –get-selections > pkg.list