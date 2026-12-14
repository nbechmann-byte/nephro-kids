# Néphi & Moi — Application pédagogique (Syndrome néphrotique de l’enfant)

Application web pédagogique interactive destinée aux enfants dès **8 ans** atteints du syndrome néphrotique idiopathique, conçue pour accompagner les séances d’**Éducation Thérapeutique du Patient (ETP)**.

## Lancer l’application en local

```bash
cd nephro-kids
npm install
npm run dev
```

Puis ouvrir l’adresse locale affichée dans le terminal (en général `http://localhost:5173`).

## Les 5 modules inclus (avec mini-jeu dédié)
1. **Mes super reins** → *Le Jeu du Super Filtre*
2. **Le syndrome néphrotique** → *Détective des Signes*
3. **Mes traitements & mon assiette** → *Le Défi de l’Assiette*
4. **Ma mission surveillance** → *L’Atelier Bandelette Urinaire*
5. **Ma vie au quotidien** → *Vrai, Faux & Super Réponses*

## Collaborer avec l’infirmière (Relecture & modification du contenu)
- **Dans l’application :** cliquez sur le bouton **« Relecture ETP »** dans la barre supérieure pour afficher les notes de validation médicale, puis sur **« Fiche complète »** pour consulter ou imprimer (PDF) tous les textes d’un seul coup.
- **Dans le code :** tous les textes pédagogiques, questions et scénarios sont regroupés dans un seul fichier facile à éditer :
  `src/data/medicalContent.ts`

## Vie privée
Toutes les données de progression (étoiles, badges) sont enregistrées uniquement dans le navigateur local (`localStorage`). Aucune donnée personnelle ni médicale n’est envoyée sur un serveur.

## Convertir ensuite en application mobile (Android / iOS)
Le projet est basé sur **React + Vite + TypeScript + Tailwind CSS**, directement compatible avec **Capacitor** :

```bash
npm install @capacitor/core @capacitor/cli
npx cap init "Néphi & Moi" "fr.etp.nephikids" --web-dir dist
npm run build
npm install @capacitor/android @capacitor/ios
npx cap add android
npx cap add ios
```
