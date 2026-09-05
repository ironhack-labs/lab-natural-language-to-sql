# Rapport — Natural language to SQL

## Protocole
Le notebook complète trois variantes pour SQLCoder-7b : V1 fournit le schéma et les règles SQLite sans exemple ; V2 ajoute des couples question/SQL dans le corps du prompt ; V3 place les mêmes couples dans une section Samples explicitement désignée. Les trois tables sont employees, salary et studies. La question principale demande tous les employés les mieux payés en 2024, y compris les ex æquo, triés par nom. Une traduction espagnole conserve exactement ces contraintes. Trois autres questions évaluent le comptage des études, l’absence de salaire et la moyenne annuelle.

Pour comparer les variantes, le modèle et le décodage déterministe sont identiques. La quantification NF4 permet de réduire la mémoire occupée par les poids. Le type de calcul est adapté au GPU ; la génération utilise un seul faisceau pour limiter la mémoire. Seuls les nouveaux tokens sont décodés : on évite ainsi de prendre une requête d’exemple contenue dans le prompt pour la réponse du modèle. Une réponse SQL est exécutée dans SQLite en lecture seule et confrontée à un résultat attendu.

## Observations vérifiées
Les quatre requêtes de référence ont été exécutées avec succès localement. Bob et Carla partagent le salaire maximal de 2024 ; Alice gagnait davantage en 2023, ce qui permet de détecter un filtre temporel oublié. Diego n’a aucun diplôme et Emma aucun salaire. Ces cas empêchent de valider une requête uniquement sur des données trop simples.

Des requêtes incorrectes écrites pour le test montrent quatre échecs : rechercher le maximum historique retourne Alice ; LIMIT 1 élimine un ex æquo ; utiliser ID_study provoque une erreur de colonne ; COUNT(*) après LEFT JOIN compte une ligne pour un salarié sans études. Ces échecs sont constatés dans SQLite et ne sont pas attribués au modèle. Les affirmations de l’ancien notebook concernant la supériorité d’un prompt ou les difficultés de l’espagnol ont été remplacées par des évaluations à exécuter.

## Limites et apprentissages
Aucune inférence SQLCoder n’a été exécutée ici : cet environnement ne fournit ni PyTorch/Transformers ni GPU CUDA configuré. Les sorties correspondantes sont marquées not_run. Pour terminer la comparaison empirique, il faut activer un GPU dans Colab, fournir éventuellement HF_TOKEN, passer RUN_MODEL à True et exécuter le notebook. On pourra alors comparer les réponses brutes et les statuts pass, wrong_result ou error. Une unique traduction ne permettrait pas de conclure sur toutes les langues ; un résultat identique sur une seule base ne prouve pas une équivalence générale entre requêtes.

La principale leçon est qu’un prompt doit préciser le dialecte, les relations et les contraintes métier. Les exemples peuvent guider la structure du SQL mais aussi favoriser une copie inappropriée. Le dispositif proposé mesure cette hypothèse sans inventer de résultats. La comparaison sémantique et les cas limites sont plus utiles que la concision apparente d’une requête.

Sources : [SQLCoder-7b](https://huggingface.co/defog/sqlcoder-7b), [quantification Transformers](https://huggingface.co/docs/transformers/quantization/bitsandbytes).

