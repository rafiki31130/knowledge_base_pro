# 09. Surveiller la perte d'un processus de recherche sur un pair

## Objet

Le [chapitre 08](./08-oom-un-pair-comportement-et-options.md) montre qu'un processus de recherche tué sur un pair ne laisse aucun message au search head. Ce chapitre propose les recherches à planifier **sur les journaux des pairs** pour détecter ce cas, et les contrôles voisins qui évitent de se tromper.

**Statut de validation.** Une recherche est dite **testée** si elle a été exécutée sur le laboratoire et que son résultat correspond à l'attendu. Elle est dite **non testée** sinon. Aucun seuil d'alerte n'a été étalonné : les seuils sont des points de départ à ajuster sur une semaine de mesure.

| Id | Objet | Couvre le cas silencieux | Statut |
| --- | --- | --- | --- |
| S1 | Kill d'un processus de recherche, vu dans `splunkd.log` du pair | **Oui** | **Testée** |
| S1b | Kill par le memory tracker, avec le SID | **Oui** | **Testée** |
| S2 | Compteurs cgroup et journal noyau (hors Splunk) | Oui | Lecture testée sur v1 et v2, collecte Splunk non testée |
| S3 | Messages de recherche distribuée du search head | Non (cas bruyant seul) | **Testée** sur des cas réels antérieurs |
| S4 | Écart de contribution par pair | Indirect | **Testée** (cas normal et panne) |
| S5 | Pression mémoire des pools | Non | Testée, angle mort mesuré |
| S6 | Pools publiés dans `metrics.log` | Non | Testée, portée limitée |
| S7 | Couverture WLM par pair | Condition préalable | **Testée** (cas sain) |
| S8 | Santé du cluster manager | Condition préalable | Non exécutable dans le laboratoire, voir S8 |

## 1. Détection principale : `splunkd.log` des pairs

### S1. Processus de recherche tué (testée)

```spl
search index=_internal sourcetype=splunkd component=SearchProcessRunner "status=killed" host=<indexeurs>
| rex "preforked process=(?<emplacement>\d+/\d+) status=killed, signum=(?<signum>\d+)"
| rex "max_rss_kb=(?<max_rss_kb>\d+)"
| stats count as kills min(_time) as premier max(_time) as dernier max(max_rss_kb) as pic_rss_kb by host signum
```

La ligne recherchée est celle du pair, par exemple :

```text
WARN  SearchProcessRunner [<tid> PreforkedSearchesManager-0] - preforked process=0/2 status=killed, signum=9, signame="Killed", coredump=0, ..., max_rss_kb=289396, ...
```

- **Test.** Sur un kill connu, fenêtre d'une minute : une ligne, `signum=9`, `kills=1`, `pic_rss_kb=289396`, sur le pair attendu. Sur 24 heures : huit lignes `signum=9`, toutes sur le pair visé par les essais. Je n'ai pas rapproché ce total de la liste des essais, donc il n'est pas prouvé exhaustif.
- **Fenêtre et fréquence.** `-16m@m`, toutes les 5 minutes. Alerte si `kills > 0`.
- **Ce que la ligne ne donne pas.** Ni le SID, ni le pool, ni la cause. Un SIGKILL manuel laisse la même ligne qu'un OOM du noyau.
- **Faux positifs possibles.** `kill -9` manuel, ou arrêt administré qui finit en SIGKILL. Je n'ai pas testé si une annulation de recherche ou un arrêt normal produit cette ligne : mesurez-le avant de fixer un seuil.

### S1b. Kill par le memory tracker (testée)

Le tracker ne laisse **pas** la ligne de S1 : il écrit une autre ligne, qui porte le SID.

```spl
search index=_internal sourcetype=splunkd component=SearchProcessMemoryTracker "Forcefully terminated search process" host=<indexeurs>
| rex "sid=(?<sid>\S+) since"
| rex "physical memory usage \((?<rss_mb>[\d.]+) MB\)"
| stats count as kills values(sid) as sid max(rss_mb) as pic_mb by host
```

Le test sur 24 heures rend un compte pour trois pairs (1, 2 et 2 lignes), ce qui correspond à la présence du tracker sur ces trois pairs pendant les essais. Alerte si `kills > 0` quand le tracker est activé. Sans tracker, cette recherche reste vide, ce qui est normal.

## 2. Attribution et cause : hors Splunk

### S2. Compteurs cgroup et journal noyau (lecture testée, collecte non testée)

Le compteur `oom_kill` des cgroups n'est pas indexé par Splunk. Lisez-le sur le pair.

```bash
# cgroups v2 : le kill est compté à la feuille ; le compteur hiérarchique du pool augmente aussi
cat /sys/fs/cgroup/system.slice/Splunkd.service/search/<pool>/memory.events
cat /sys/fs/cgroup/system.slice/Splunkd.service/search/<pool>/_leaf/memory.events.local
# cgroups v1
cat /sys/fs/cgroup/memory/system.slice/Splunkd.service/search/<pool>/memory.oom_control
```

- En v2, `oom_kill` du pool passe de 0 à 1 dans `memory.events` (hiérarchique), pas dans `memory.events.local` du pool.
- En v1, l'OOM peut viser la **catégorie** `search` et non le pool : lisez aussi `oom_memcg` dans le journal noyau.
- Le journal noyau donne le pool et le PID : `oom-kill:constraint=CONSTRAINT_MEMCG,...,oom_memcg=.../search/<pool>,task_memcg=...,task=splunkd,pid=<pid>`.
- **Les compteurs repartent de zéro** à chaque redémarrage du service, car WLM recrée ses cgroups. Après un redémarrage, le lecteur a trouvé tous les pools à `oom_kill 0` sur un pair v2 et sur un pair v1, avec le même `/proc/vmstat oom_kill 0`, alors que des kills avaient eu lieu la veille. Relevez-les régulièrement et conservez les écarts ailleurs que sur le pair.
- **Test.** La lecture des fichiers ci-dessus a fonctionné sur un pair v2 (`memory.events` et `memory.events.local` du pool et de `_leaf`) et sur un pair v1 (`memory.oom_control`, `memory.failcnt`). Le passage de 0 à 1 de `oom_kill` du pool a été observé pendant un essai d'OOM antérieur.

Pour le rendre cherchable, déployez une entrée `journald://` avec `journalctl-dmesg = true` et un `journalctl-grep` sur les lignes `oom-kill:` et `Killed process`, vers un index applicatif et un sourcetype explicites. **Non testé** : droits de lecture du compte du service sur le journal noyau (une modification de droits, à approuver), compatibilité de l'ancienne version de systemd des invités v1, et persistance du journal entre redémarrages.

Rattachement PID vers pool par Splunk : `_introspection` échantillonne les processus toutes les dix secondes environ. Il peut relier un PID à son pool avant sa mort (testé), mais pas si le kill survient entre deux échantillons.

## 3. Signaux du search head

### S3. Messages de recherche distribuée (testée sur des cas réels)

```spl
search index=_internal sourcetype=splunk_search_messages "PEER_PIPE_EXCEPTION"
| rex "sid=(?<sid_message>\S+)"
| stats count as occurrences dc(sid_message) as sids min(_time) as premier values(message) as message by host
```

**Test.** Sur 60 jours, la recherche trouve quatre occurrences pour quatre recherches distinctes, toutes sur le membre du SHC qui lançait les essais, la première le 24 novembre : ce sont les cas bruyants des essais antérieurs. Le fichier `search_messages.log` est aussi indexé depuis chaque pair (une ligne chacun sur la période), mais l'erreur `PEER_PIPE_EXCEPTION` n'est écrite que côté search head. Le même journal contient d'autres messages utiles, par exemple `DISTRIBUTED:UNABLE_TO_DISTRIBUTE` quand un pair est injoignable, ou les erreurs de syntaxe des utilisateurs : filtrez sur `message_key`. Cette recherche ne couvre de toute façon que les cas où le search head voit l'erreur. Comptez les SID distincts, car deux recherches concurrentes produisent chacune leur paire d'erreurs. Ne l'utilisez jamais comme détection unique.

### S4. Écart de contribution par pair (testée)

Un pair qui ne sert plus ses données apparaît comme un écart par rapport à son propre volume de la veille. La comparaison à une moyenne entre pairs est trompeuse : la répartition est inégale par conception.

```spl
| tstats count WHERE index=<index_métier> host=<indexeurs> earliest=-25h@h latest=-24h@h BY splunk_server
| eval reference=count, maintenant=0
| append [| tstats count WHERE index=<index_métier> host=<indexeurs> earliest=-1h@h latest=@h BY splunk_server | eval maintenant=count, reference=0]
| stats sum(maintenant) as maintenant sum(reference) as reference by splunk_server
| eval ratio=round(maintenant/max(reference,1),2)
| where reference>0 AND ratio<0.5
```

**Test**, sur `_internal` avec des fenêtres d'une heure fixées à la main :

- **Cas normal** (deux heures où la grappe tournait) : cinq lignes, ratios de 1,28 à 1,35, aucune alerte.
- **Cas de panne** (la fenêtre « maintenant » prise pendant que la grappe était arrêtée) : cinq alertes, `maintenant=0`, `ratio=0.00`. Grâce à `append`, un pair qui ne rend plus rien reste dans le résultat, ce qu'une jointure ne fait pas.

Sans le filtre `host=<indexeurs>`, le search head apparaît aussi dans le résultat. Limites :

- Un pair qui n'avait **déjà aucune donnée** dans la fenêtre de référence n'apparaît pas (le pair sans bucket primaire de l'essai en est un exemple). Gardez un inventaire des pairs attendus.
- Une fenêtre de référence où la grappe était arrêtée ne produit aucune ligne, donc aucune alerte : choisissez une référence réellement active.
- Ce signal suit un pair qui ne sert plus, pas une recherche partielle précise. Il suit aussi la perte de copies primaires, ce qui recoupe S8.

## 4. Santé des pools et de WLM

### S5. Pression mémoire des pools (testée, avec un angle mort mesuré)

```spl
search index=_introspection sourcetype=splunk_resource_usage component=PerProcess "data.workload_pool"=*
| rename "data.workload_pool" as pool, "data.mem_used" as mem, "data.workload_pool_mem_limit" as limite
| eval mem=tonumber(mem), limite=tonumber(limite)
| bin _time span=5s
| stats sum(mem) as mem_pool max(limite) as limite by _time host pool
| stats max(mem_pool) as pic max(limite) as limite by host pool
| eval pct_pic=round(100*pic/limite,1)
```

Sommez les processus par échantillon avant de moyenner, comme la Monitoring Console : une moyenne par processus ne mesure pas le pool. Cette recherche dépend de l'application livrée qui active le générateur `_introspection`.

**Angle mort mesuré.** Pour le processus tué par le noyau lors du premier essai, les échantillons d'`_introspection` donnent 77 Mo (limite du pool 229,6 Mo) puis 174,5 Mo, soit 76 % de la limite, environ six secondes avant le kill. Il n'y en a pas d'autre : l'échantillonnage est de dix secondes. Une alerte « 90 % pendant trois intervalles » ne se déclenche donc pas. Utilisez S5 comme indicateur de tendance, jamais comme détection d'OOM. Sur six heures, le pic du pool de recherche est 34,3 % du plafond sur le pair le plus chargé de l'essai.

### S6. Plafonds publiés dans `metrics.log` (testée, portée limitée)

```spl
search index=_internal source=*metrics.log group=workload_management earliest=-24h
| stats latest(_time) as dernier dc(workload_pool) as n values(workload_pool) as pools by host
| eval age_min=round((now()-dernier)/60,1)
```

Chaque pair publie **trois** pools seulement (ingestion, divers, indexeur non mappé), jamais les pools de recherche. Pour contrôler les pools de recherche, interrogez l'endpoint REST des pools. Avec `earliest=-30m`, un pair muet depuis plus de 30 minutes disparaît du résultat : prenez une fenêtre de 24 heures ou un inventaire.

### S7. Couverture WLM par pair (testée, cas sain)

```spl
| rest /services/workloads/status splunk_server=*
| search title="workload-management-status"
| eval enabled=tonumber('general.enabled'), erreur=coalesce('general.error_message',"")
| where isnull(enabled) OR enabled!=1 OR len(trim(erreur))>0
| table splunk_server enabled erreur
```

**Test.** Sans le filtre `where`, la requête rend six lignes (cinq pairs et le search head), toutes avec `enabled=1` et une erreur vide. Avec le filtre, elle ne rend rien, ce qui est le résultat attendu sur une grappe saine. Le cas d'un pair sans WLM n'a pas été recréé pour ce test ; il a été observé dans un essai antérieur avec `general.enabled=0`. Un pair sans WLM n'a pas de plafond de pool : un OOM y frappe l'instance entière. Un pair absent de la liste n'est pas vu : ajoutez un inventaire.

### S8. Santé du cluster manager (non exécutable dans le laboratoire)

```spl
| rest /services/cluster/manager/health
| fields all_data_is_searchable all_peers_are_up no_fixup_tasks_in_progress
```

Alerte si `all_data_is_searchable != 1`. Après un redémarrage échelonné, cet indicateur est resté à 0 dans quatre cas sur quatre ([chapitre 08](./08-oom-un-pair-comportement-et-options.md), section 4). Les champs ont été lus en REST directement sur le cluster manager tout au long des essais.

**Test.** Depuis le search head, la recherche ne rend **rien**, sans erreur, avec ou sans `splunk_server=*` : le cluster manager n'est pas un pair de recherche du search head, et `splunk_server=*` ne couvre que les indexeurs et le serveur local. Sur le cluster manager lui-même, Splunk a refusé la recherche : `Search not executed: The minimum free disk space (5000MB) reached for .../dispatch`. Le disque du cluster manager du laboratoire est trop petit ; je n'ai pas modifié ce seuil.

Deux conséquences pour la production :

- Planifiez S8 sur la Monitoring Console, si le cluster manager y est déclaré comme pair de recherche, ou sur le cluster manager lui-même. Une recherche vide n'est pas une preuve de santé : faites alerter aussi sur l'absence de ligne.
- Un cluster manager dont le disque passe sous 5 Go libres n'exécute plus ses recherches planifiées, sans alerte visible. Surveillez son espace disque par un autre moyen.

## 5. Mettre en place les alertes

Créez une `savedsearch` par recherche retenue, dans une application locale dédiée.

```ini
[wlm_kill_processus_pair]
search = index=_internal sourcetype=splunkd component=SearchProcessRunner "status=killed" host=<indexeurs> | stats count as kills by host
dispatch.earliest_time = -16m@m
dispatch.latest_time = now
cron_schedule = */5 * * * *
enableSched = 1
counttype = number of events
relation = greater than
quantity = 0
alert.severity = 4
alert.suppress = 1
alert.suppress.period = 1h
alert.suppress.fields = host
action.email = 1
action.email.to = <liste d'exploitation>
```

- Gravité haute : S1, S1b (si le tracker est actif), S7 et S8. Gravité moyenne : S3 à S6.
- Pour S8, alertez aussi quand la recherche ne rend aucune ligne : une recherche vide peut venir d'un serveur injoignable. Pour S7, une recherche vide est le cas sain ; contrôlez séparément, sans le filtre, que le nombre de lignes égale le nombre de membres attendus.
- Relisez la configuration par `btool savedsearches list <app> --debug` et par REST, puis déclenchez une exécution et vérifiez le résultat et l'envoi.
- Aucune recherche ne contient de secret. L'authentification de l'envoi se règle dans l'action.
- Pour tester une recherche sans mettre le jeton dans une commande, passez par un fichier d'en-têtes à droits restreints et gardez la vérification TLS active.

## 6. Ce que cette surveillance ne couvre pas

- Une recherche tuée sans ligne `status=killed` ni ligne du tracker, par exemple si `splunkd.log` n'est pas collecté sur un pair : vérifiez l'ingestion des journaux de chaque pair.
- Un kill pendant une annulation de recherche.
- La cause exacte du kill : S1 ne distingue pas OOM, SIGKILL manuel ou fin de grâce. S2 et le journal noyau le font.
- Un pair absent de la grappe : seul un inventaire le détecte.

## Sources

- Fichiers par défaut de Splunk Enterprise 10.4.5 : `props.conf`, `inputs.conf` (surveillance de `var/log/splunk` vers `_internal`), `log.cfg` (`search_messages.log`).
- Spécifications 10.4.5 : `inputs.conf` (`journald://`), `savedsearches.conf`.
- Journaux de laboratoire : `splunkd.log` des pairs, journal noyau, `_introspection`, `metrics.log`.
- [Chapitre 05](./05-exploitation-et-audit.md) et [chapitre 08](./08-oom-un-pair-comportement-et-options.md).