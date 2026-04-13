
# 🚀 MongoDB Replica Set : Haute Disponibilité & Systèmes Distribués

Ce dépôt contient les ressources nécessaires pour déployer un cluster **MongoDB en mode Replica Set** à l'aide de **Docker Compose**. Ce projet a été réalisé dans le cadre d'un Master 1 en Informatique pour illustrer les mécanismes de tolérance aux pannes et de cohérence dans les systèmes distribués.

## 📖 Concepts Clés

### 1. Pourquoi ce projet ?
L'objectif est de démontrer comment garantir la **Haute Disponibilité**. Contrairement à une base de données isolée, un **Replica Set** permet :
* **La redondance des données :** Chaque nœud possède une copie intégrale de la base.
* **Le Failover automatique :** Si le nœud maître (Primary) tombe, un nouveau leader est élu en quelques secondes sans intervention humaine.

### 2. Est-ce une base de données distribuée ou répartie ?
* **Distribuée :** Oui. Le système est perçu par l'utilisateur comme une entité unique, mais il fonctionne sur plusieurs nœuds logiques (conteneurs) communiquant via le réseau.
* **Répartie :** Ce projet utilise la **réplication** (copie identique partout). Si nous utilisions le *Sharding* (découpage des données), on parlerait alors de base répartie/partitionnée.

---

## 🏗️ Architecture du Lab

* **Nœuds :** 3 instances MongoDB (mongo1, mongo2, mongo3).
* **Consensus :** Algorithme de type **Raft** (basé sur la majorité et la fraîcheur de l'Oplog).
* **Quorum :** Avec 3 nœuds, la majorité nécessaire pour une élection est de **2 voix**.



---

## 🚀 Guide de Lancement

### Prérequis
* Docker et Docker Compose installés (testé sur **Fedora Linux**).
* Accès internet pour le premier téléchargement de l'image `mongo:7.0`.

### Étape 1 : Démarrer les conteneurs
Depuis la racine du projet, lancez :
```bash
docker compose up -d
```
*Note : À ce stade, les conteneurs tournent mais sont isolés. Ils affichent des erreurs dans les logs car l'Oplog n'est pas encore initialisé.*

### Étape 2 : Initialiser le Replica Set
Connectez-vous au conteneur `mongo1` pour marier les nœuds :
```bash
docker exec -it mongo1 mongosh --eval 'rs.initiate({
  _id: "myReplicaSet",
  members: [
    { _id: 0, host: "mongo1:27017" },
    { _id: 1, host: "mongo2:27017" },
    { _id: 2, host: "mongo3:27017" }
  ]
})'
```

### Étape 3 : Vérification
Attendez quelques secondes que l'élection se termine, puis vérifiez le statut :
```bash
docker exec -it mongo1 mongosh --eval "rs.status()"
```
Vous devriez voir un nœud en `PRIMARY` et deux en `SECONDARY`.

---

## 🧪 Scénarios de Test (Démos)

### Test du Failover (La preuve par la panne)
1. **Coupez le chef :** `docker stop mongo1`
2. **Observez :** Connectez-vous à `mongo2` via `docker exec -it mongo2 mongosh`.
3. **Résultat :** Le prompt affichera `PRIMARY`. Le système a survécu et a élu un nouveau chef automatiquement grâce au mécanisme de **Heartbeat** (battement de cœur).



---

## 🛠️ Détail des commandes utilisées

| Commande / Option | Utilité technique |
| :--- | :--- |
| `--replSet "myReplicaSet"` | Identifie le groupe de réplication et active l'**Oplog** (le journal des modifications). |
| `--bind_ip_all` | Permet aux conteneurs de communiquer entre eux via le réseau Docker. |
| `rs.initiate()` | Déclenche la création physique de l'Oplog et lance la première élection. |
| `rs.status()` | Affiche la santé du cluster, les temps de latence et le rôle de chaque membre. |

---

## 📂 Structure du dépôt
* `docker-compose.yml` : Définition de l'infrastructure (Infrastructure as Code).
* `README.md` : Documentation du projet.

---
