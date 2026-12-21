# Protocole expérimental

Question : une correction ou substitution de traitement pariétal peut-elle atteindre une précision RANS comparable avec moins de cellules ou d'itérations et un temps total inférieur ?

| Jalon | Expérience | Livrable |
|---|---|---|
| J0 | DNS MKM | Profils U+, contraintes de Reynolds, bilan de cisaillement |
| J1 | Lois de paroi classiques | Erreurs de profil et frottement |
| J2 | RANS de référence | Cas, maillages, convergence et temps reproductibles |
| J3 | Sensibilité au maillage et wall functions | Courbe précision/coût conventionnelle |
| J4 | Correction ML simple | Modèle, contraintes et test sur Reynolds non vu |
| J5 | Couplage CFD conditionnel | Validation a posteriori et mesures de temps total |
| J6 | Transfert optionnel | Plaque plane NASA |

## Physique
Canal incompressible pleinement développé : nu*dU/dy - mean(u'v') = u_tau²*(1-y/h), h demi-hauteur. Vérifier signes, unités et bilan. Re_tau = u_tau*h/nu. Cf = tau_w/(0.5*rho*U_b²).

## Apprentissage
Séparer les cas entiers par Reynolds, pas les points d'un même profil. Ne pas utiliser y+ ou Re_tau construits avec le vrai u_tau pour prédire ce même u_tau. Comparer à une loi de paroi conventionnelle et distinguer erreur vis-à-vis du RANS et erreur vis-à-vis du DNS. Fixer les tolérances sur les grandeurs d'intérêt avant le test final.

## Coût
S = T_RANS / T_RANS_ML à précision acceptable comparable, même matériel et critères d'arrêt. Mesurer temps total, cellules, itérations, mémoire, inférence et stabilité. Rapporter séparément production des données et entraînement ; évaluer amortissement. Répéter les mesures. Un gain d'inférence seul ne démontre pas un gain CFD.

Le couplage et le transfert ne sont pas des prérequis pour commencer l'analyse DNS. Les lois thermiques sont une perspective.