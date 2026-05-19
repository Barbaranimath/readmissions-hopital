# Prédiction de Réadmissions Hospitalières par Machine Learning

## Contexte
Prédiction du risque de décès de patients atteints d'insuffisance cardiaque, sur un dataset de 299 patients réels avec suivi médical.

## Problème
Identifier en amont les patients à haut risque pour améliorer le suivi post-hospitalisation et réduire la pression sur les établissements de santé.

## Résultats

| Modèle | Précision | Rappel | F1-Score | ROC-AUC |
|--------|-----------|--------|----------|---------|
| Random Forest | - | - | - | 0.8954 |
| XGBoost | - | - | - | 0.8549 |
| Régression Logistique | - | - | - | 0.8652 |

**Meilleur modèle : Random Forest (ROC-AUC = 0.8954)**

## Facteurs clés (SHAP)
1. Temps de suivi (time)
2. Créatinine sérique (serum_creatinine)
3. Fraction d'éjection (ejection_fraction)

## Technologies
- Python, Scikit-learn, XGBoost, SHAP
- Imbalanced-learn (SMOTE)
- Pandas, NumPy, Matplotlib, Seaborn

## Structure