### B.1 Gestion des erreurs : Présentation de la manière dont les erreurs et les cas limites sont gérés dans le code (encapsulation, exception, programmation défensive, spécifications), avec éventuellement des exemples

J'utilise des try/catch dans la classe `Rentacar` du modèle pour vérifier:
* qu'on écrit pas sur un pointeur `null`
* qu'il n'y a pas de problème lors de la manipulation des fichiers
* qu'il n'y à pas de problème lors de la conversion des dates (String vers Date)

J'utilise un try/catch dans la classe `GerantVue` de la vue pour vérifier:
* que le chiffre entré n'est rien d'autre qu'un `int`