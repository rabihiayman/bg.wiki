# Intérêt des test unitaires 
L'intérêt des tests unitaires est de vérifier le bon fonctionnement de petite partie bien précise de l'application. Ils s'assurent qu'une méthode exposée à la manipulation par un utilisateur fonctionne bien de la façon dont elle a été conçue.

Ils sont la base sur laquelle les autres processus de tests doivent être construits pour assurer des fondations solides dans le cadre du développement de l'application.

# Test de sécurités
Le choix c'est porté sur Trivy qui vas effectuer plusieurs tests de sécurité des premiers test sur la vulnérabilité en analysant 3 artefacts différents le Container Images, Rootfs/Filesystem et Git Repositories.

![](https://aquasecurity.github.io/trivy/v0.27.1/imgs/vulnerability.png)

Trivy fournit des stratégies intégrées pour détecter les problèmes de configuration dans Docker, Kubernetes et Terraform. De plus, vous pouvez écrire vos propres stratégies dans Rego pour analyser JSON, YAML, HCL, etc.

![](https://aquasecurity.github.io/trivy/v0.27.1/imgs/misconf.png)

# Les différents types de déploiement 

Autonome
Un déploiement autonome inclut la base de données, la console de gestion et un agent déployé sur un seul hôte. Ce déploiement est généralement utilisé à des fins d'évaluation ou de développement.

Normale
Une installation normale place la base de données, la console de gestion et les agents sur des hôtes différents. Ce déploiement est le plus largement utilisé en environnement de fabrication.

Installation progressive
Lors d'un déploiement progressif, il y a généralement trois déploiements normaux :

  -Développement (également appelé scratch ou bac à sable) : utilisé par le personnel de développement pour créer de nouveaux projets. Il est également utilisé comme zone initiale de mise à niveau.

  -Test : utilisé par le personnel d'assurance qualité et de développement pour tester le système.

  -Production : utilisé par tous les travaux d'exécution au cours du commerce quotidien.

Les données Build Forge sont exportées d'un groupe de serveurs d'application et importées dans le suivant.


