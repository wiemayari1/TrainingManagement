# Architecture Client-Serveur & Programmation Middleware
## Synthèse globale de l'évaluation – Semestre 1

**Année universitaire :** 2026/2027  
**Niveau :** 2ème année Ingénieur  
**Thèmes :** Sockets, TCP/UDP, RPC/RMI, ORB et CORBA  
**Note totale :** 20 points

---

## Exercice 1 : Sockets et communication Client-Serveur (2 points)

On souhaite développer une application de messagerie permettant à plusieurs clients d'envoyer des messages à un serveur central. Le serveur attend les connexions des clients et reçoit leurs messages.

Voici un extrait du code côté serveur en Java :

```java
ServerSocket serveur = new ServerSocket(5000);

Socket socket = serveur.accept();

System.out.println("Client connecté");
```

**Questions :**

1. Identifier le rôle des classes `ServerSocket` et `Socket` dans cette application.
2. Expliquer le rôle de la méthode `accept()` et préciser à quel moment elle est exécutée.
3. Quel est le rôle du port 5000 ?
4. Quelles sont les principales étapes nécessaires pour établir une communication entre un client et un serveur à l'aide des sockets ?

---

## Exercice 2 : Protocoles de communication TCP et UDP (2 points)

### Question 1 : Tableau comparatif

Compléter le tableau suivant :

| Critères | TCP | UDP |
|---|---|---|
| Type de communication | ... | ... |
| Établissement de connexion | ... | ... |
| Fiabilité | ... | ... |
| Contrôle de réception | ... | ... |
| Ordre de transmission | ... | ... |
| Gestion des erreurs | ... | ... |
| Vitesse et surcharge | ... | ... |
| Types d'applications | ... | ... |

### Question 2 : Choix du protocole

On souhaite développer deux applications :

- **Application A :** transfert d'un fichier important qui ne doit pas perdre de données.
- **Application B :** transmission audio en temps réel.

1. Quel protocole choisir pour chaque application ?
2. Justifier les deux choix.
3. Expliquer pourquoi UDP peut être préférable à TCP dans certaines applications temps réel.

### Question 3 : Classes Java importantes

Citer les classes Java principales utilisées pour réaliser une communication avec TCP et UDP, puis préciser brièvement le rôle de chacune.

---

## Exercice 3 : Appels de procédures et méthodes à distance (RPC et RMI) (3 points)

### Question 1 : Tableau comparatif

Compléter le tableau suivant :

| Critères | RPC | RMI |
|---|---|---|
| Signification | ... | ... |
| Type d'appel distant | ... | ... |
| Élément appelé à distance | ... | ... |
| Paradigme de programmation | ... | ... |
| Langage associé au modèle étudié | ... | ... |
| Mécanisme de communication | ... | ... |
| Représentation des paramètres | ... | ... |
| Gestion des résultats | ... | ... |

### Question 2 : Fonctionnement de RPC et RMI

On considère le scénario suivant :

Un client souhaite demander à un serveur de calculer la somme de deux nombres.

Extrait de code :

```java
int resultat = calculerSomme(5, 8);
System.out.println(resultat);
```

1. Expliquer le principe de l'appel distant dans RPC.
2. Quel est le rôle du Stub côté client ?
3. Quel est le rôle du Skeleton côté serveur dans l'architecture RPC classique ?
4. Quelle différence existe-t-il entre appeler une méthode locale et appeler une méthode distante avec RMI ?

---

## Exercice 4 : ORB et architecture CORBA (3 points)

### Question 1

1. Définir CORBA.
2. Expliquer le rôle de l'ORB (Object Request Broker).
3. Quel est le rôle de l'IDL dans une architecture CORBA ?

### Question 2

On considère une architecture CORBA composée des éléments suivants :

- Client.
- ORB.
- Interface IDL.
- Objet distant.
- Serveur.

1. Expliquer le rôle de chaque élément.
2. Décrire le cheminement d'une requête depuis le client jusqu'à l'objet distant.
3. Expliquer comment CORBA permet la communication entre des applications développées dans des langages différents.

---

# Étude de cas : Système de gestion des rendez-vous médicaux avec RMI (10 points)

## 1. Énoncé

Un centre médical souhaite mettre en place une application informatique permettant aux patients de consulter les disponibilités des médecins et de prendre des rendez-vous à distance. Actuellement, la gestion des rendez-vous est effectuée manuellement, ce qui peut entraîner des difficultés dans l'organisation des consultations, notamment lorsque plusieurs patients souhaitent réserver le même créneau horaire.

Pour résoudre ce problème, le centre médical décide de développer une application distribuée basée sur une architecture Client-Serveur utilisant Java RMI (Remote Method Invocation).

L'application sera composée de plusieurs clients qui représentent les patients et d'un serveur central chargé de gérer les informations relatives aux médecins et aux rendez-vous. Le serveur héberge un objet distant appelé `GestionRendezVous`, qui propose plusieurs méthodes permettant de consulter les disponibilités, rechercher un médecin, réserver un rendez-vous et annuler une réservation.

Pour rendre cet objet accessible aux différents clients, le serveur doit créer et enregistrer l'objet distant auprès du registre RMI appelé `Registry`, en utilisant un nom précis. Chaque client peut ensuite rechercher cet objet dans le registre afin d'obtenir sa référence distante.

Lorsqu'un patient souhaite prendre un rendez-vous, son application cliente invoque la méthode correspondante sur l'objet distant. La requête est transmise au serveur grâce au mécanisme RMI. Le serveur vérifie les disponibilités du médecin, traite la demande et retourne une réponse au client indiquant si la réservation a été acceptée ou refusée.

Le système doit également gérer les accès simultanés afin d'éviter que deux patients réservent le même créneau horaire. En outre, il doit prendre en considération les éventuelles erreurs de communication et les indisponibilités du serveur.

Grâce à cette architecture, le centre médical souhaite centraliser la gestion des rendez-vous, faciliter l'accès aux services et améliorer la communication entre les clients et le serveur. Cette solution doit également permettre d'ajouter de nouvelles fonctionnalités dans le futur sans modifier complètement l'architecture existante.

## 2. Mots-clés

- Java RMI
- Rendez-vous médicaux
- Client-Serveur
- Objet distant
- Remote Interface
- Registry
- Serveur
- Invocation distante

## 3. Architecture proposée

**Client (Patient)** ↔ **Serveur RMI / Registry** ↔ **Objet distant GestionRendezVous** ↔ **Gestion des rendez-vous**

## 4. Questions proposées (10 points)

### Question 1 : Analyse de l'architecture (2 points)

a. Identifier les différents composants de l'architecture proposée.

b. Expliquer le rôle de l'interface distante et de l'objet distant `GestionRendezVous`.

c. Pourquoi utilise-t-on Java RMI dans cette application plutôt qu'une simple communication locale ?

### Question 2 : Implémentation de RMI (3 points)

On souhaite créer une interface distante permettant de rechercher un rendez-vous disponible.

Compléter le code suivant :

```java
import java.rmi.*;

public interface GestionRendezVous extends ______ {

    public String rechercherRendezVous(String medecin)
        throws ______;
}
```

Puis répondre aux questions :

a. Quelle interface doit être étendue par `GestionRendezVous` ?

b. Pourquoi utilise-t-on `RemoteException` ?

c. Quel est le rôle de l'interface distante dans RMI ?

### Question 3 : Fonctionnement du Registry (2 points)

On considère les instructions suivantes côté serveur :

```java
LocateRegistry.createRegistry(1099);

Naming.rebind("GestionRendezVous", obj);
```

Et côté client :

```java
GestionRendezVous g =
    (GestionRendezVous) Naming.lookup(
        "rmi://localhost/GestionRendezVous");
```

a. Expliquer le rôle de `createRegistry()`.

b. Expliquer le rôle de `Naming.rebind()`.

c. Quel est le rôle de `Naming.lookup()` côté client ?

### Question 4 : Analyse et amélioration du système (3 points)

a. Décrire les étapes d'une invocation distante lorsqu'un patient souhaite réserver un rendez-vous.

b. Que se passe-t-il si le serveur devient indisponible pendant une invocation distante ?

c. Proposer deux améliorations permettant d'améliorer la fiabilité et les performances de cette application.

---

**Fin de l'examen – Bon travail !**
