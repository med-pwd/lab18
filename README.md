FireStorm Lab - Reverse Engineering \& Firebase Exploitation



Objectif



L'application Android \*\*FireStorm\*\* contient une fonction de génération de mot de passe pour Firebase, mais celle-ci n'est jamais appelée dans le flux normal de l'application. L'objectif est de :



1\. Forcer l'exécution de la fonction avec \*\*Frida\*\*

2\. Récupérer le mot de passe généré dynamiquement

3\. S'authentifier sur \*\*Firebase\*\*

4\. Extraire le \*\*flag\*\* depuis la base de données



\*\*Niveau :\*\* Medium  

\*\*Techniques :\*\* Reverse Android (Jadx), Hooking Java (Frida), Authentification Firebase  




\---



\##  Prérequis



| Outil | Version |

|-------|---------|

| Python | 3.8+ |

| ADB | Platform-tools |

| Frida | 16.0+ |

| Jadx | 1.5.5+ |

| Émulateur Android | API 33+ (rooté) |



\### Installation rapide

<img width="860" height="434" alt="Capture" src="https://github.com/user-attachments/assets/417c0fef-fe1e-4a78-a94e-8158833c562e" />

<img width="478" height="245" alt="pwnsec" src="https://github.com/user-attachments/assets/1fb6198b-f23f-400e-a8a7-1f23107e118b" />
<img width="845" height="474" alt="getflag" src="https://github.com/user-attachments/assets/5cb83073-b657-4552-afbc-8c366a9c78b2" />
<img width="177" height="367" alt="firestormm" src="https://github.com/user-attachments/assets/71aa3c02-58bf-463d-86ae-c7a6e3c441d2" />



