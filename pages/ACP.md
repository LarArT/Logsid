- [[trouver l'axe principaux via l'algèbre linéaire]]
- L'**Analyse en Composantes Principales (ACP)** est une méthode statistique multivariée descriptive qui permet de réduire la dimension d'un tableau de données quantitatives tout en conservant un maximum d'information (variance).
  
  Voici les correspondances et notions principales de l'ACP (souvent rédigées à la main lors des examens ou démonstrations algébriques) :
  
  ---
- ### 1. Correspondances entre les espaces et les objets
  
  | Domaine / Espace | Rôle dans l'ACP | Objets mathématiques associés |
  | --- | --- | --- |
  | **Espace des individus** ($\mathbb{R}^p$) | Représente les $n$ observations décrites par $p$ variables. | Nuage de points $N_I$, centre de gravité $g$, matrice des poids $D = \frac{1}{n} I_n$. |
  | **Espace des variables** ($\mathbb{R}^n$) | Représente les $p$ variables centrées-réduites comme des vecteurs. | Nuage des variables $N_K$, produit scalaire usuel pondéré par $D$. |
  | **Matrice de corrélation** ($R$) | Mesure les liaisons linéaires entre les variables centrées-réduites. | $R = \frac{1}{n} X^\top X$ (matrice carrée symétrique réelle de taille $p \times p$). |
  | **Axes principaux** ($u_\alpha$) | Nouvelles directions orthogonales maximisant l'inertie projetée. | Vecteurs propres normés de $R$ associés aux valeurs propres $\lambda_\alpha$. |
  | **Composantes principales** ($C_\alpha$) | Nouvelles variables synthétiques non corrélées entre elles. | $C_\alpha = X u_\alpha$ (vecteurs de $\mathbb{R}^n$ de variance $\lambda_\alpha$). |
  
  ---
- ### 2. Correspondances géométriques et interprétation
  
  * **Angle entre deux variables $\leftrightarrow$ Corrélation :**
  Dans l'espace des variables ($\mathbb{R}^n$), le cosinus de l'angle $\theta$ entre deux variables centrées-réduites $x_j$ et $x_k$ est égal à leur coefficient de corrélation linéaire :
  
  $$\cos(\theta) = r(x_j, x_k) = \langle x_j, x_k \rangle_D$$
  
  
  * Angle proche de $0^\circ$ ($\cos \theta \approx 1$) : forte corrélation positive.
  * Angle proche de $90^\circ$ ($\cos \theta \approx 0$) : absence de corrélation linéaire.
  * Angle proche de $180^\circ$ ($\cos \theta \approx -1$) : forte corrélation négative.
  
  
  * **Valeur propre ($\lambda_\alpha$) $\leftrightarrow$ Inertie (Variance) expliquée :**
  Chaque valeur propre $\lambda_\alpha$ de la matrice $R$ correspond à la variance de la $\alpha$-ième composante principale $C_\alpha$.
  * Inertie totale (en ACP normée) : $\sum_{\alpha=1}^p \lambda_\alpha = p$.
  * Part d'inertie expliquée par l'axe $\alpha$ : $\frac{\lambda_\alpha}{p}$.
  
  
  * **Coordonnée d'une variable sur un axe $\leftrightarrow$ Corrélation variable-facteur :**
  La coordonnée $g_{j\alpha}$ de la variable $j$ sur l'axe $\alpha$ est égale à sa corrélation avec la composante principale $C_\alpha$ :
  
  $$g_{j\alpha} = \sqrt{\lambda_\alpha} \, u_{j\alpha} = r(x_j, C_\alpha)$$
  
  
  * Plus $\vert{}g_{j\alpha}\vert{}$ est proche de $1$, plus la variable $j$ est bien représentée sur le **cercle des corrélations** et contribue à la signification de l'axe.
  
  
  
  ---
- ### 3. Les outils d'aide à l'interprétation (calculs à la main)
  
  Pour valider la lecture des graphiques (plan factoriel des individus et cercle des corrélations), on utilise deux indicateurs clés :
  
  1. **La qualité de représentation ($\cos^2$) :**
  Mesure à quel point un individu $i$ (ou une variable $j$) est bien projeté sur l'axe $\alpha$ (et non déformé par la perspective).
  
  $$\cos^2(\theta_{i\alpha}) = \frac{c_{i\alpha}^2}{d^2(i, g)}$$
  
  
  
  *(On interprète uniquement les points dont la somme des $\cos^2$ sur le plan retenu est élevée, généralement supérieure à $0,5$).*
  2. **La contribution ($\text{CTR}$) :**
  Mesure le poids d'un individu $i$ (ou d'une variable $j$) dans la construction de l'axe $\alpha$.
  
  $$\text{CTR}_\alpha(i) = \frac{p_i \, c_{i\alpha}^2}{\lambda_\alpha} = \frac{c_{i\alpha}^2}{n \lambda_\alpha}$$
  
  
  
  *(Un individu contribue fortement à l'axe si sa contribution dépasse la contribution moyenne $\frac{1}{n}$).*
  
  ---
  
  > **Image mentale :** Imaginez un ballon de rugby (nuage de points en 3D). Faire une ACP revient à faire tourner ce ballon pour le photographier sous l'angle où il paraît le plus allongé possible (Axe 1), puis sous l'angle perpendiculaire le plus large possible (Axe 2), afin de perdre le moins d'information possible en passant de la 3D à une photo en 2D.