## 2. Architecture générale

Architecture modulaire, claire et extensible :

```
┌─────────────────────────────────────────┐
│               Interface CLI             │
│   questions | exam | profile | teacher  │
└──────────────┬──────────────────────────┘
               │
    ┌──────────┼──────────┐
    │          │          │
┌───▼───┐   ┌──▼────┐   ┌──▼────┐
│Parser │   │Examens│   │Profil │
└───────┘   └────────┘   └────────┘
               │
         ┌─────▼──────┐
         │    VCard    │
         └─────────────┘
```

Flux général :  
**Fichier GIFT → Parser → Services (Exam/Profile) → CLI → Sorties (GIFT, JSON, VCF)**

---

## 4. Structure du projet

```
src/
├── cli/
│   ├── index.js              # Point d'entrée CLI
│   ├── questions.js          # SPEC_1
│   ├── exam.js               # SPEC_2, SPEC_4, SPEC_5, SPEC_6
│   ├── profile.js            # SPEC_7, SPEC_8, SPEC_9
│   └── teacher.js            # SPEC_3
│
├── parser/
│   └── GIFTParser.js         # Parsing du format GIFT
│
├── model/
│   ├── Question.js
│   └── CollectionQuestion.js
│
├── services/
│   ├── examService.js
│   ├── profileService.js
│   └── vcardService.js
│
tests/
├── parser.spec.js
├── exam.spec.js
├── profile.spec.js
├── collection.spec.js
└── integration.spec.js
```

---

## 7. Tests (Jest)

Lancer tous les tests :

```
npm test
```

Lancer un test spécifique :

```
npx jest tests/parser.spec.js
```

Tests couverts :

- Parsing GIFT  
- CollectionQuestion  
- ExamService (build, check, simulate, bilan)  
- ProfileService  
- Pipeline d’intégration complet  

Tous les tests sont **validés**.

---