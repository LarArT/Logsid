- **Démonstration : Caractérisation des valeurs propres par le déterminant** #mathématiques #algèbre-linéaire
	- **Propriété :** Un scalaire $\mu$ est une valeur propre d'une matrice carrée $M$ d'ordre 2 si et seulement si $\det(M - \mu I_2) = 0$.
	- **Étapes du raisonnement :**
		- **Définition d'une valeur propre :** Par définition, $\mu$ est une valeur propre de $M$ s'il existe un vecteur colonne non nul $X \neq \begin{pmatrix} 0 \\ 0 \end{pmatrix}$ tel que :
		  $$MX = \mu X$$
		- **Réécriture avec la matrice identité :** On utilise la matrice identité $I_2$ pour écrire $\mu X = \mu I_2 X$. L'équation devient alors :
		  $$MX = \mu I_2 X$$
		- **Factorisation de l'expression :** En passant tous les termes du même côté et en factorisant par $X$ à droite, on obtient :
		  $$(M - \mu I_2)X = 0$$
		- **Condition sur le noyau :** L'existence d'un vecteur $X$ non nul vérifiant $(M - \mu I_2)X = 0$ signifie que le noyau $\ker(M - \mu I_2)$ n'est pas réduit au vecteur nul. L'application linéaire associée n'est donc pas injective.
		- **Passage au déterminant :** Pour une matrice carrée, ne pas être injective équivaut à ne pas être inversible. Or, une matrice est non inversible si et seulement si son déterminant est nul :
		  $$\det(M - \mu I_2) = 0$$