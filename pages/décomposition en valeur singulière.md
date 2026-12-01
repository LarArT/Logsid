- **Énoncé de l'exemple**
	- Soit la matrice A de taille 2 \times 3 :
	  `A = \begin{pmatrix} 3 & 2 & 2 \\ 2 & 3 & -2 \end{pmatrix}`
	- On cherche à décomposer A sous la forme A = U \Sigma V^T, où U est de taille 2 \times 2, \Sigma de taille 2 \times 3, et V^T de taille 3 \times 3.
- **Étape 1 : Calculer A^T A et trouver ses valeurs propres et vecteurs propres**
	- On calcule d'abord le produit A^T A (matrice carrée symétrique de taille 3 \times 3) :
	  `A^T A = \begin{pmatrix} 3 & 2 \\ 2 & 3 \\ 2 & -2 \end{pmatrix} \begin{pmatrix} 3 & 2 & 2 \\ 2 & 3 & -2 \end{pmatrix} = \begin{pmatrix} 13 & 12 & 2 \\ 12 & 13 & -2 \\ 2 & -2 & 8 \end{pmatrix}`
	- **Recherche des valeurs propres** : on résout \det(A^T A - \lambda I_3) = 0.
		- Le polynôme caractéristique donne :
		  `-\lambda(\lambda - 25)(\lambda - 9) = 0`
		- Les valeurs propres rangées par ordre décroissant sont :
		  `\lambda_1 = 25, \quad \lambda_2 = 9, \quad \lambda_3 = 0`
	- **Recherche des vecteurs propres unitaires (v_1, v_2, v_3)** :
		- Pour \lambda_1 = 25 : on résout (A^T A - 25 I_3)x = 0, ce qui donne le vecteur directeur (1, 1, 0)^T. Sa norme vaut \sqrt{1^2 + 1^2 + 0^2} = \sqrt{2}. On normalise :
		  `v_1 = \begin{pmatrix} \frac{1}{\sqrt{2}} \\ \frac{1}{\sqrt{2}} \\ 0 \end{pmatrix}`
		- Pour \lambda_2 = 9 : on résout (A^T A - 9 I_3)x = 0, ce qui donne (1, -1, 4)^T. Sa norme vaut \sqrt{1^2 + (-1)^2 + 4^2} = \sqrt{18} = 3\sqrt{2}. On normalise :
		  `v_2 = \begin{pmatrix} \frac{1}{3\sqrt{2}} \\ -\frac{1}{3\sqrt{2}} \\ \frac{4}{3\sqrt{2}} \end{pmatrix}`
		- Pour \lambda_3 = 0 : on résout A^T A x = 0, ce qui donne (2, -2, -1)^T. Sa norme vaut \sqrt{2^2 + (-2)^2 + (-1)^2} = \sqrt{9} = 3. On normalise :
		  `v_3 = \begin{pmatrix} \frac{2}{3} \\ -\frac{2}{3} \\ -\frac{1}{3} \end{pmatrix}`
	- **Vérification rapide** : les trois vecteurs sont bien orthogonaux deux à deux (v_1 \cdot v_2 = 0, v_1 \cdot v_3 = 0, v_2 \cdot v_3 = 0) et de norme 1. Ils forment les colonnes de V.
- **Étape 2 : Construire la matrice \Sigma**
	- On prend les racines carrées des valeurs propres non nulles :
	  `\sigma_1 = \sqrt{25} = 5 \quad \text{et} \quad \sigma_2 = \sqrt{9} = 3`
	- La troisième valeur propre étant nulle (\lambda_3 = 0), il n'y a que deux valeurs singulières non nulles.
	- On construit \Sigma de même taille que A (2 \times 3) en plaçant \sigma_1 et \sigma_2 sur la diagonale :
	  `\Sigma = \begin{pmatrix} 5 & 0 & 0 \\ 0 & 3 & 0 \end{pmatrix}`
- **Étape 3 : Déduire les vecteurs u_i directement depuis les v_i**
	- On applique la formule u_i = \frac{1}{\sigma_i} A v_i pour chaque valeur singulière strictement positive :
	- **Pour u_1 (\sigma_1 = 5)** :
	  `u_1 = \frac{1}{5} \begin{pmatrix} 3 & 2 & 2 \\ 2 & 3 & -2 \end{pmatrix} \begin{pmatrix} \frac{1}{\sqrt{2}} \\ \frac{1}{\sqrt{2}} \\ 0 \end{pmatrix} = \frac{1}{5} \begin{pmatrix} \frac{5}{\sqrt{2}} \\ \frac{5}{\sqrt{2}} \end{pmatrix} = \begin{pmatrix} \frac{1}{\sqrt{2}} \\ \frac{1}{\sqrt{2}} \end{pmatrix}`
	- **Pour u_2 (\sigma_2 = 3)** :
	  `u_2 = \frac{1}{3} \begin{pmatrix} 3 & 2 & 2 \\ 2 & 3 & -2 \end{pmatrix} \begin{pmatrix} \frac{1}{3\sqrt{2}} \\ -\frac{1}{3\sqrt{2}} \\ \frac{4}{3\sqrt{2}} \end{pmatrix} = \frac{1}{3} \begin{pmatrix} \frac{3 - 2 + 8}{3\sqrt{2}} \\ \frac{2 - 3 - 8}{3\sqrt{2}} \end{pmatrix} = \frac{1}{3} \begin{pmatrix} \frac{9}{3\sqrt{2}} \\ \frac{-9}{3\sqrt{2}} \end{pmatrix} = \begin{pmatrix} \frac{1}{\sqrt{2}} \\ -\frac{1}{\sqrt{2}} \end{pmatrix}`
	- On remarque que u_1 et u_2 sont automatiquement unitaires et orthogonaux (u_1 \cdot u_2 = 0), avec le bon signe garanti.
- **Étape 4 : Compléter la base de U si nécessaire**
	- La matrice U doit être carrée de taille m \times m, soit 2 \times 2.
	- Comme nous avons déjà obtenu 2 vecteurs (u_1 et u_2), la base de \mathbb{R}^2 est déjà complète : il n'y a aucun vecteur supplémentaire à chercher.
- **Résultat final et vérification**
	- On assemble les trois matrices (V^T s'obtient en mettant v_1, v_2, v_3 en **lignes**) :
	  `A = \underbrace{\begin{pmatrix} \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} \\ \frac{1}{\sqrt{2}} & -\frac{1}{\sqrt{2}} \end{pmatrix}}_{U} \underbrace{\begin{pmatrix} 5 & 0 & 0 \\ 0 & 3 & 0 \end{pmatrix}}_{\Sigma} \underbrace{\begin{pmatrix} \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} & 0 \\ \frac{1}{3\sqrt{2}} & -\frac{1}{3\sqrt{2}} & \frac{4}{3\sqrt{2}} \\ \frac{2}{3} & -\frac{2}{3} & -\frac{1}{3} \end{pmatrix}}_{V^T}`
	- **Image mentale de ce résultat** :
		- V^T tourne l'espace en 3D pour aligner la direction v_3 sur le troisième axe, qui sera ensuite écrasé par la colonne de zéros de \Sigma (c'est la projection de 3D vers 2D).
		- \Sigma étire le premier axe d'un facteur 5 et le deuxième d'un facteur 3.
		- U fait pivoter le plan 2D de 45^\circ pour placer l'image dans sa position finale.
-