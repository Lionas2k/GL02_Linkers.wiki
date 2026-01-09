## 1. Installation

```
git clone https://github.com/alexiszott/GL02_Linkers.git
cd GL02_Linkers
npm install
```

Vérification de l'installation :

```
node src/cli/index.js --help
```

---

## 2. Utilisation de la CLI

Toutes les commandes suivent la forme :
```
node src/cli/index.js <groupe> <commande> [options]
```

---

### ✔ A. Questions (SPEC_1)

**Lister les questions**
```
node src/cli/index.js questions list data/testQuestions.gift
```

**Afficher une question**
```
node src/cli/index.js questions show data/testQuestions.gift --id Q4
```

**Rechercher une question**
```
node src/cli/index.js questions search data/testQuestions.gift --keyword "capital"
```

---

### ✔ B. Examen (SPEC_2 & SPEC_6)

**Construire un examen**
```
node src/cli/index.js exam build data/testQuestions.gift --ids "Q1,Q2,Q3,Q4,Q5,Q6,Q7,Q8,Q9,Q10,Q11,Q12,Q13,Q14,Q15"
```

**Vérifier la qualité**
```
node src/cli/index.js exam check generatedExam.gift
```

---

### ✔ C. Simulation & Bilan (SPEC_4 & SPEC_5)

**Simuler un examen**
```
node src/cli/index.js exam simulate generatedExam.gift
```
→ génère automatiquement `generatedExam_responses.json`

**Générer un bilan**
```
node src/cli/index.js exam bilan generatedExam.gift generatedExam_responses.json
```

---

### ✔ D. Profil & Comparaison (SPEC_7 à SPEC_9)

**Afficher le profil**
```
node src/cli/index.js profile show data/testQuestions.gift
```

**Histogramme ASCII**
```
node src/cli/index.js profile histogram data/testQuestions.gift
```

**Comparer deux examens**

Créer deux examens et les comparer

Pour permettre la comparaison entre deux examens, il est nécessaire de créer deux fichiers GIFT valides contenant chacun 15 à 20 questions, conformément aux spécifications.

- Créer un premier examen (Exam A)
```
node src/cli/index.js exam build data/testQuestions.gift --ids "Q1,Q2,Q3,Q4,Q5,Q6,Q7,Q8,Q9,Q10,Q11,Q12,Q13,Q14,Q15"
```


- Renommer le fichier généré :
```
ren generatedExam.gift examA.gift
```

- Créer un second examen (Exam B)

Il doit lui aussi contenir 15 questions uniques pour être valide :
```
node src/cli/index.js exam build data/testQuestions.gift --ids "Q6,Q7,Q8,Q9,Q10,Q11,Q12,Q13,Q14,Q15,Q16,Q17,Q18,Q19,Q20"
```

- Renommer le fichier :
```
ren generatedExam.gift examB.gift
```

- Comparer les deux examens
```
node src/cli/index.js profile compare examA.gift examB.gift
```
Cette commande affiche :

Le score de similarité

Les différences par type de question (MC, TF, MATCH, ESSAY…)

Un résumé statistique clair et lisible 


---

### ✔ E. VCard (SPEC_3)

```
node src/cli/index.js teacher vcard --nom "Dupont" --prenom "Alice" --email "alice@utt.fr" --etablissement "UTT" --matiere "Informatique"
```

---