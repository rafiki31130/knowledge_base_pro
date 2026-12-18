# 08. OOM sur un seul pair : comportement du search head, options et limites

## Résumé

**Quand un seul indexeur tue le processus de recherche d'un pool WLM par manque de mémoire, le search head ne le dit pas.** La recherche se termine `DONE`, sans échec, sans message d'erreur ni d'avertissement, avec un résultat partiel. Aucune option WLM ni aucun réglage `limits.conf` testé ne change ce silence.

| Question | Réponse observée en 10.4.5 |
| --- | --- |
| Que voit l'utilisateur ? | Un job terminé normalement avec un seul message d'information banal. Les données du pair tué sont incomplètes. |
| Quand ? | Le noyau tue le processus quelques secondes après le début (7,6 s et 8,5 s dans deux passes). Le search head attend ensuite la fin des autres pairs et clôt la recherche à 85 s environ. |
| Le démon du pair tombe-t-il ? | Non. Seul le processus de recherche meurt. Le service, son PID principal et son compteur de redémarrage ne changent pas. |
| Une option WLM change-t-elle cela ? | Non. WLM n'a pas de condition de mémoire dans ses règles. Il ne connaît que la durée et le classement. |
| Le tracker mémoire, `search_retry` ou le moment du kill changent-ils cela ? | Non, voir les passes ci-dessous. |
| Que faire ? | Relever le plafond du pool ou garder le swap pour éviter le kill, et détecter le kill **sur les pairs**, car le search head est muet. Voir le [chapitre 09](./09-surveillance-processus-de-recherche-tues.md). |

**Niveau de preuve.** Observé en 10.4.5, sur un laboratoire à cinq indexeurs (trois en cgroups v2, deux en v1), une grappe de search heads, une seule recherche lourde sur `_internal`, une passe par variante. Les chiffres décrivent ce laboratoire, pas une charge de production.

## 1. Scénario mesuré

Une recherche volontairement gourmande est lancée depuis un membre du SHC dans un pool dont le plafond mémoire est de 20 % de la RAM (240 734 208 octets de cgroup sur le pair visé). Le swap du pair visé est coupé pour que le plafond tue au lieu de paginer. Les autres pairs gardent leur swap.

```text
t (s)   pair visé                                 search head
 0                                                lance la recherche
+7,57   le noyau tue le processus (oom-killer,
        contrainte du cgroup du pool)             aucun message
+7,6    splunkd.log : status=killed, signum=9     aucun message
+85,1                                             DONE, isFailed=false, pair visé à 13 % de sa
                                                  contribution de référence
```

Le démon du pair visé n'est pas redémarré. Une passe ultérieure, après un nouveau jeu de données réparti, reproduit le scénario : kill à +8,5 s, `DONE` à 83 s environ, `isFailed=false`, aucun ERROR ni WARN, le pair visé à 18 % de sa contribution de référence (410 005 contre 2 229 271 événements).

Le même scénario avec le **swap actif** ne tue rien : le pool atteint son plafond (240 734 208 octets), utilise environ 267 Mo de swap, et la recherche se termine complète. Avec un plafond relevé, une passe antérieure se termine aussi complète et sans kill.

**Attention aux références.** Chaque redémarrage échelonné des pairs a modifié la répartition des copies primaires, donc la part de données servie par chaque pair. Les contributions d'une passe ne se comparent qu'à une référence prise **dans la même répartition**. Les pourcentages de ce chapitre sont donnés seulement quand cette condition est remplie.

## 2. Ce que les options changent

| Variante testée (une variable à la fois) | Effet sur le kill | Effet sur le message au search head |
| --- | --- | --- |
| Garder le swap | Pas de kill, pagination | Sans objet, résultat complet mais plus lent |
| Relever le plafond du pool | Pas de kill | Sans objet, résultat complet |
| Memory tracker de `limits.conf` (`enable_memory_tracker`, seuils 150 Mo et 8 %) | Le tracker tue les processus qui dépassent le seuil, avant ou à la place du noyau | **Aucun.** Le message n'existe que dans `splunkd.log` du pair |
| `search_retry = true` sur le search head | Aucun effet sur le kill | **Aucun.** Pas de relance, résultat partiel, `DONE` |
| Moment du kill (SIGKILL à +0,7 s, +3,7 s, +9,7 s et à +15 s) | Sans objet | **Aucun**, dans les quatre cas |
| Règle WLM `abort` ou `alert` sur la durée | Non testée | Non testée |

### Memory tracker

Le tracker est actif dans le bundle du cluster manager (`limits.conf`, stanza `[search]`). Il impose un **redémarrage échelonné des pairs**.

- **Il tue bien les processus distants des pairs.** Avec 150 Mo et 8 %, trois pairs ont perdu leur processus de recherche, y compris à un niveau où le swap aurait évité tout kill du noyau. Le tracker peut donc transformer une recherche lente mais complète en recherche partielle.
- **Un seul seuil suffit.** Avec 150 Mo seuls, le tracker a tué deux processus à environ 240 Mo, alors que le pourcentage (15 %) restait sous son défaut de 25 %. Cette passe a été écartée pour la comparaison des résultats (grappe non recherchable à ce moment) : seule sa ligne de journal est retenue. La ligne dit alors : `Forcefully terminated search process with sid=<sid> since its physical memory usage (240,7 MB) has exceeded the physical memory threshold specified in limits.conf/search_process_memory_usage_threshold (150 MB)`. Quand les deux seuils sont dépassés, la ligne commence par `since both`.
- **Le message reste local au pair.** Le job du search head se termine `DONE` avec un seul message INFO banal.
- **Non testé :** un tracker comparé à un kill noyau simultané. Les essais du tracker se sont faits swap actif.

### `search_retry`

Le réglage n'est pas pris à chaud : il faut redémarrer le membre du SHC. Une fois actif, le journal du search head le confirme (`ALLOW_RETRY=1`, `CONTINUE_ON_PEER_FAILURE=0`, `retry=1, which forces allow_partial_results=0`, contre `ALLOW_RETRY=0` et `CONTINUE_ON_PEER_FAILURE=1` sans le réglage). Malgré cela, avec le même OOM sur le pair visé et la même répartition de données, la recherche se termine `DONE` en 95 s, sans ERROR ni WARN, et le pair visé reste partiel : 366 766 événements contre 248 031 dans le témoin sans réglage. Les autres pairs sont identiques d'une passe à l'autre. Le search head ne traite donc pas la fin d'un processus de recherche comme une panne de pair à relancer. La différence de contribution du pair visé entre les deux passes vient de l'heure exacte du kill, non contrôlée, pas d'une relance.

### Moment du kill

SIGKILL manuel du processus de recherche du pair visé, une passe par phase, swap actif partout, même répartition de données que les deux passes précédentes :

| Kill (depuis le lancement) | Contribution du pair visé | Message au search head |
| --- | --- | --- |
| +0,7 s | 26 779 | aucun |
| +3,7 s | 164 279 | aucun |
| +9,7 s | 391 766 | aucun |
| +15,3 s, déclenché sur une rafale d'écriture | 560 576 | aucun |

Le résultat partiel croît avec l'avancement du processus, et le silence ne change jamais : les quatre recherches se terminent `DONE` en 97 à 99 s. Le thread actif au moment du kill était `BatchSearch` dans les trois premiers cas, non relevé dans le quatrième. Aucune de ces passes n'a de référence complète dans cette répartition, donc je ne donne pas de pourcentage.

Un SIGKILL manuel laisse la même trace sur le pair qu'un OOM du noyau : `splunkd.log` contient `status=killed, signum=9`. Pour le search head, les deux cas sont indiscernables. Le moment où le processus envoie ses résultats n'a pas pu être visé de façon contrôlée.

## 3. Ce qui reste inexpliqué

Dans des essais antérieurs de la même grappe, un message d'erreur est apparu au search head : `DISPATCHCOMM:PEER_PIPE_EXCEPTION`, texte « the search process on the peer ended prematurely », suivi d'un `ERROR` de dispatch. Il n'est **jamais** apparu dans les kills de cette campagne (deux passes d'OOM sans réglage, une passe avec `search_retry` et quatre passes de kill manuel), qu'ils viennent du noyau ou d'un SIGKILL manuel.

- **Écartés par les essais de cette campagne :** le moment du kill (quatre phases), `search_retry`, le noyau contre un SIGKILL manuel. Les essais antérieurs bruyants avaient tous `BatchSearch` comme thread actif et les silencieux `rjreaderthread`, mais `BatchSearch` était aussi le thread actif dans trois kills silencieux de la série de kill manuel : cette corrélation ne tient pas comme explication.
- **Non isolé :** ce qui a fait remonter l'erreur dans les essais antérieurs. Les pistes restantes sont la requête, le mode de recherche, le nombre de recherches concurrentes et la phase d'envoi des résultats, qui n'a pas pu être déclenchée de façon contrôlée.
- **Conséquence :** n'attendez pas du search head qu'il signale ce cas. Surveillez les pairs.

## 4. Redémarrage échelonné et recherchabilité

Poser ou retirer le memory tracker par le bundle impose un redémarrage échelonné des cinq pairs. **Les quatre redémarrages observés ont laissé la grappe non recherchable** (`all_data_is_searchable=0`) avec des buckets sans copie primaire, alors que RF et SF étaient satisfaits, tous les pairs Up et aucune correction en cours. Un pair a pu ne plus servir que 2 % de ses données et fausser un essai.

- Une demande `rebalance_primaries` n'a pas suffi dans les cas essayés.
- Un redémarrage unique du cluster manager a rétabli les primaires.
- Contrôlez les primaires avant toute mesure et après toute intervention, et refaites la référence après chaque redémarrage : la répartition des primaires entre pairs change, donc les contributions de référence aussi.

**Recommandation.** Vérifiez `all_data_is_searchable=1` et l'absence de bucket sans primaire avant et après tout changement qui redémarre les pairs. Ne contournez pas cet indicateur : en laboratoire, il avait raison.

## 5. Limites de cette campagne

- Une recherche, une charge, une grappe vide hors données de test.
- Une passe par variante, sauf les quatre phases de kill.
- Pas de recherche concurrente.
- Le tracker n'a pas été mis en concurrence avec un kill du noyau.
- La règle WLM `abort` sur la durée n'est pas exécutée : elle exige un deployer et un redémarrage du SHC, et un kill à 7,6 s précède toute durée utile.
- Splunk 10.2 et la production ne sont pas couverts.

## Sources

- Spécification `limits.conf` de Splunk Enterprise 10.4.5 : `enable_memory_tracker`, `search_process_memory_usage_threshold`, `search_process_memory_usage_percentage_threshold`, `search_retry`.
- Documentation Splunk Enterprise 10.4, page « Limit search process memory usage ».
- Journaux de laboratoire : noyau (`oom-kill`), `splunkd.log` des pairs, `search.log` du search head, états de job REST.
- [Chapitre 05](./05-exploitation-et-audit.md) pour l'état distribué et les contrôles, et [chapitre 09](./09-surveillance-processus-de-recherche-tues.md) pour les recherches de surveillance.
