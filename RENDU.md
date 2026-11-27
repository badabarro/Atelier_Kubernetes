# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :**
**Groupe :**

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > 3
   > 2 agents - Client  (k3d-lab-agent-0, k3d-lab-agent-1)
   > 1 serveur central (k3d-lab-server-0 - Contrôleur) 
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > docker ps affiche les conteneurs Docker en cours d'exécution

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > Deployment : gère le déploiement de l'application.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   >Un nouveau pod est automatiquement créé avec un nom différent

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   >
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   >

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   >kubectl create crée une nouvelle ressource et renvoie une erreur si elle existe déjà. kubectl apply crée la ressource si elle n'existe pas ou la met à jour si elle existe
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   >Le selector permet au Service de sélectionner les pods auxquels il doit rediriger le trafic grâce à leurs labels.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ``` 
NAME                    READY   STATUS    RESTARTS   AGE     IP          NODE               NOMINATED NODE   READINESS GATES
site-7f96ccfc66-8r7j9   1/1     Running   0          4m46s   10.42.0.7   k3d-lab-agent-0    <none>           <none>
site-7f96ccfc66-hvz7p   1/1     Running   0          4m59s   10.42.1.8   k3d-lab-agent-1    <none>           <none>
site-7f96ccfc66-rh5kx   1/1     Running   0          4m53s   10.42.2.6   k3d-lab-server-0   <none>           <none>

   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Le pod avait le statut ErrImagePull, puis ImagePullBackOff, car la version 9.99 de l'image nginx n'existe pas.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui, car Kubernetes utilise par défaut la stratégie RollingUpdate.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://organic-space-giggle-xr5xx99446fv5rw-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
