# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :**
**Groupe :**

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > 3 noeuds / il y a un master node (server) et 2 workers (agent)
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > docker ps affiche la liste des conteneurs en cours d'exécution sur notre machine. Un noeud est une machine qui fait partie de notre cluster et qui fait tourner nos conteneurs

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   >Il a créer 3 objets, le Web qui a créer un ReplicatSet qui a lui même créer un Pod
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   >Un nouveau Pod a été créer, plus jeune que les autres. Il vient du même préfix car il garde le même replicaSet. Grace à la boucle de réconciliation de Kubernetes. Une fois le pod supprimé, l'état DESIRED 1 passe à 0, il n'est donc plus respecté.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   >Non le message n'a pas survécu, le mesage que nous avons ajouté a été fait directement dans le système de fichier du conteneur. Après suppression, le Replica a recréer le conteneur depuis l'image qui ne contenait pas la modification.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   >Car le port-forward a fait le tunnel en passant par ce pod, après avoir été supprimé, le pod d'accroche du tunel a été coupé.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   >create créer un objet et échoue si l'objet existe déjà. apply on décrit l'était voulu dans un fichier YAML et Kubernetes se charge de le créer
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   >Le Selector indique à quels pods envoyer le trafic. Si le selector n'a aucun pod, kuberneted ne le signale pas mais le service  n'a pas d'endpoint.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
site-5cc664db9c-rz9lg   1/1     Running            0          59s   10.42.2.7   k3d-lab-agent-1    <none>           <none>
site-5cc664db9c-t28km   1/1     Running            0          73s   10.42.0.8   k3d-lab-agent-0    <none>           <none>
site-5cc664db9c-wt9ns   1/1     Running            0          67s   10.42.1.7   k3d-lab-server-0   <none>           <none>
site-fc576997-b8t8n     0/1     ImagePullBackOff   0          42s   10.42.0.9   k3d-lab-agent-0    <none>           <none>
   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    >ImagePullBackOff  .kubectl describe pod site-fc576997-b8t8n
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui le site restait accessible car il fait des màj progressive, il supprime le pod actuel seuelemnt si le nouveau est prêt.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    >https://studious-space-orbit-v66qq7gvq6xwhp44x-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >kubectl get deploy mario. Oui ils parlent au même composant -> API serveur de Kubernetes

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
