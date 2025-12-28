# TP20 - Architecture Microservices

Ce projet illustre une architecture microservices mise en œuvre avec Spring Boot et Spring Cloud. Il permet de comprendre les mécanismes de communication et de gestion entre différents services distribués.

## Structure du Projet

Le projet est divisé en plusieurs modules :

*   **Eureka Server** : Serveur de découverte de services (Service Discovery) permettant aux microservices de s'enregistrer et de se localiser mutuellement.
*   **Gateway** : Passerelle API (API Gateway) agissant comme point d'entrée unique pour acheminer les requêtes vers les microservices appropriés.
*   **Service Voiture** : Microservice RESTful dédié à la gestion des entités "Voiture".
*   **Client** : Application cliente pour consommer les services exposés.

## Technologies Utilisées

*   Java via Maven
*   Spring Boot
*   Spring Cloud Netflix Eureka
*   Spring Cloud Gateway

<img width="632" height="314" alt="image" src="https://github.com/user-attachments/assets/3baf19fc-17c5-401b-8f42-bb51d7607c88" />
<img width="633" height="303" alt="image" src="https://github.com/user-attachments/assets/a2d06918-4ef0-4b0c-835a-e5da4eab22db" />
<img width="196" height="166" alt="image" src="https://github.com/user-attachments/assets/7e817703-a93c-46c4-979d-793f0266492d" />
<img width="222" height="132" alt="image" src="https://github.com/user-attachments/assets/82a1f295-6bcc-42e9-9f01-3387c86d283c" />
<img width="246" height="168" alt="image" src="https://github.com/user-attachments/assets/1a4c4371-c2b6-460a-8f94-b1ff90b7fe8f" />
<img width="392" height="266" alt="image" src="https://github.com/user-attachments/assets/e68eadd4-4eaf-4302-91cc-780142a8ae0d" />
