# Immotrust v2

Immotrust est une application Flutter dédiée à la **vérification d’identité sécurisée**.  
Cette version 2 introduit une architecture plus robuste, une meilleure gestion d’état persistant et une intégration avancée de modèles ONNX pour la détection de mouvements faciaux et la vérification de documents (CNI).

---

## 🚀 Fonctionnalités principales

- **Vérification faciale avec détection de mouvements**  
  Empêche les tentatives de fraude en exigeant des gestes spécifiques (clignement, mouvement de tête).

- **Vérification de documents (CNI)**  
  Analyse et classification des images de cartes d’identité via un modèle ONNX optimisé.

- **Gestion d’état persistante**  
  Utilisation de `SharedPreferences` pour conserver le statut de vérification même après redémarrage de l’application.

- **Interface utilisateur intuitive**  
  Feedback immédiat et clair sur le statut de vérification, avec un bouton flottant conditionné à la réussite des contrôles.

---

## 🛠️ Technologies utilisées

- **Flutter / Dart 3.9**
- **ONNX Runtime Flutter**
- **Image preprocessing avec `package:image`**
- **Android Gradle Plugin 8**
- **SharedPreferences** pour la persistance

---

## 📂 Structure du projet

