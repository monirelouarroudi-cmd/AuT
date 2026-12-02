# Séance 6 — Géométrie dans l'espace : orthogonalité et équations de plan (TG‑33)

**Niveau :** Terminale spécialité maths — **Durée :** 2 h
**Supports de l'élève :** TG‑32 (produit scalaire), TG‑33 (orthogonalité, plans), TG‑DM‑9, TG‑BAC‑S12

---

## 0. Déroulé conseillé

| Durée | Contenu |
|---|---|
| 10 min | Retour sur la copie de l'élève (TG‑32 / TG‑33) : les erreurs à corriger |
| 30 min | Cours TG‑33 : orthogonalité, vecteur normal, équation de plan |
| 30 min | Exercices (facile → difficile) + fin de TG‑33 (5c, 6, 8, 9) |
| 40 min | Bac S12 : Ex 4 (Nouvelle‑Calédonie 2025), Ex 2 (Asie 2026), Ex 1 et 3 rapidement |
| 10 min | DM‑9 : pistes pour qu'il le termine seul |

---

## 1. Retour sur la copie de l'élève

À faire corriger **par l'élève lui‑même** :

- **TG‑32** : écrit « $\overrightarrow{AG}\cdot\overrightarrow{AG}=\sqrt3$ ». Or $\overrightarrow{AG}\cdot\overrightarrow{AG}=AG^2=3$ (et $AG=\sqrt3$).
- **TG‑32 Ex 6** : l'angle $\widehat{ACB}$ est laissé sous la forme $\cos=\frac{4}{\sqrt{66}}$ sans conclure. Il faut écrire $\widehat{ACB}=\arccos(\dots)\approx 60{,}5^\circ$.
- **TG‑33 Ex 2d** : vérifier la conclusion « perpendiculaires » : deux droites sont *perpendiculaires* seulement si elles sont **sécantes** et orthogonales. Distinguer *orthogonales* / *perpendiculaires* / *ni l'une ni l'autre*.
- **TG‑33 Ex 7d** : vérifier la constante (le « +1 ») dans l'équation de plan trouvée : toujours **tester un point** du plan.

**Résultats de référence TG‑32 Ex 6** (triangle ABC) :

| Angle | Valeur |
|---|---|
| $\widehat{BAC}$ | $\approx 74{,}2^\circ$ |
| $\widehat{ABC}$ | $\approx 45{,}3^\circ$ |
| $\widehat{ACB}$ | $\approx 60{,}5^\circ$ |

Somme : $180^\circ$ ✔.

---

## 2. Cours — Orthogonalité et équations de plan

### 2.1 Produit scalaire (rappel)

Dans un repère orthonormé, pour $\vec u(x;y;z)$ et $\vec v(x';y';z')$ :

$$\vec u\cdot\vec v=xx'+yy'+zz'$$

$$\|\vec u\|=\sqrt{x^2+y^2+z^2}$$

$$\cos(\vec u,\vec v)=\frac{\vec u\cdot\vec v}{\|\vec u\|\,\|\vec v\|}$$

**Exemple** (diagonales d'un cube) : $\overrightarrow{AG}(1;1;1)$ et $\overrightarrow{EC}(1;1;-1)$ donnent $\cos\theta=\frac13$, donc $\theta=\arccos\frac13\approx 70{,}5^\circ$.

### 2.2 Vecteurs, droites orthogonaux

- $\vec u\perp\vec v \iff \vec u\cdot\vec v=0$.
- Deux droites sont **orthogonales** si leurs vecteurs directeurs le sont (elles ne sont pas forcément sécantes).
- Deux droites sont **perpendiculaires** si elles sont orthogonales **et** sécantes.

### 2.3 Vecteur normal à un plan

Un vecteur $\vec n\neq\vec 0$ est **normal** au plan $\mathcal P$ s'il est orthogonal à **tout** vecteur de $\mathcal P$.

**Théorème (deux équerres).** Une droite est orthogonale à un plan si et seulement si elle est orthogonale à **deux droites sécantes** de ce plan. Donc :

$$\vec n \text{ normal à } (ABC)\iff \vec n\cdot\overrightarrow{AB}=0 \text{ et } \vec n\cdot\overrightarrow{AC}=0$$

### 2.4 Équation cartésienne d'un plan

Le plan passant par $A(x_A;y_A;z_A)$ de vecteur normal $\vec n(a;b;c)$ est l'ensemble des points $M(x;y;z)$ tels que $\overrightarrow{AM}\cdot\vec n=0$, soit :

$$ax+by+cz+d=0 \quad\text{avec}\quad d=-(ax_A+by_A+cz_A)$$

Réciproquement, tout plan a une équation de cette forme et $(a;b;c)$ est un vecteur normal.

### 2.5 Positions relatives

Soient $\mathcal P$ de normale $\vec n$ et $\mathcal P'$ de normale $\vec n'$ :

- $\mathcal P\parallel\mathcal P'\iff \vec n$ et $\vec n'$ colinéaires ;
- $\mathcal P\perp\mathcal P'\iff \vec n\cdot\vec n'=0$ ;
- si $\vec n$ et $\vec n'$ ne sont pas colinéaires, les plans sont sécants selon une droite.

Droite $d$ (vecteur directeur $\vec u$) et plan $\mathcal P$ (normale $\vec n$) :

- $d\perp\mathcal P\iff \vec u$ colinéaire à $\vec n$ ;
- $d\parallel\mathcal P\iff \vec u\cdot\vec n=0$ ;
- sinon $d$ coupe $\mathcal P$ en un point (on injecte la représentation paramétrique de $d$ dans l'équation de $\mathcal P$).

### 2.6 Distance d'un point à un plan

Si $H$ est le projeté orthogonal de $M$ sur $\mathcal P$ : $H$ est l'intersection de $\mathcal P$ avec la droite passant par $M$ de direction $\vec n$, et

$$d(M,\mathcal P)=MH=\frac{|ax_M+by_M+cz_M+d|}{\sqrt{a^2+b^2+c^2}}$$

### 2.7 Méthodes à retenir

1. **4 points sont‑ils coplanaires ?** On calcule une équation du plan $(ABC)$, puis on teste $D$.
2. **Prouver qu'une droite est orthogonale à un plan :** deux produits scalaires nuls avec deux vecteurs non colinéaires du plan.
3. **Volume d'un tétraèdre :** $V=\frac13\times\text{aire de la base}\times\text{hauteur}$, la hauteur étant la distance au plan de base.
4. **Aire d'un triangle :** $\frac12 AB\cdot AC\cdot\sin\widehat{BAC}$ avec $\sin=\sqrt{1-\cos^2}$.

---

## 3. Fin de TG‑33 (exercices non faits ou à reprendre)

<details>
<summary><b>Ex 5 (c)</b> — A(1;0;2), B(2;1;0), C(0;3;1), D(1;1;1) sont‑ils coplanaires ?</summary>

$\overrightarrow{AB}(1;1;-2)$ et $\overrightarrow{AC}(-1;3;-1)$ ne sont pas colinéaires. Un vecteur normal est $\vec n(5;3;4)$ :

$$\vec n\cdot\overrightarrow{AB}=5+3-8=0\qquad \vec n\cdot\overrightarrow{AC}=-5+9-4=0$$

Plan $(ABC)$ : $5x+3y+4z+d=0$ et $A\in(ABC)$ donne $5+8+d=0$, d'où $d=-13$ :

$$(ABC):\ 5x+3y+4z-13=0$$

Pour $D$ : $5+3+4-13=-1\neq0$. Donc $D\notin(ABC)$ : **les quatre points ne sont pas coplanaires.**
</details>

<details>
<summary><b>Ex 6</b> — Cube ABCDEFGH : (DF) orthogonale au plan (ACH), intersection</summary>

Repère $(A;\overrightarrow{AB},\overrightarrow{AD},\overrightarrow{AE})$ : $A(0;0;0)$, $C(1;1;0)$, $H(0;1;1)$, $D(0;1;0)$, $F(1;0;1)$.

$\overrightarrow{DF}(1;-1;1)$, $\overrightarrow{AC}(1;1;0)$, $\overrightarrow{AH}(0;1;1)$ :

$$\overrightarrow{DF}\cdot\overrightarrow{AC}=1-1=0\qquad \overrightarrow{DF}\cdot\overrightarrow{AH}=-1+1=0$$

Donc $\overrightarrow{DF}$ est normal à $(ACH)$ et $(DF)\perp(ACH)$.

Équation : $x-y+z+d=0$, avec $A$ : $d=0$, donc $(ACH):\ x-y+z=0$.

$(DF)$ : $x=t,\ y=1-t,\ z=t$. On injecte : $t-(1-t)+t=0$, donc $3t=1$, $t=\frac13$.

$$\boxed{\left(\tfrac13;\tfrac23;\tfrac13\right)}$$

C'est le centre de gravité du triangle équilatéral $ACH$.
</details>

<details>
<summary><b>Ex 8</b> — Montrer que (AB) ⊥ (CD)</summary>

Astuce : $\overrightarrow{AB}\cdot\overrightarrow{CD}=0 \iff AC^2+BD^2=AD^2+BC^2$.

Avec les données de la feuille : $AC^2+BD^2=50=AD^2+BC^2$. Donc $\overrightarrow{AB}\cdot\overrightarrow{CD}=0$, c'est‑à‑dire $(AB)\perp(CD)$ (orthogonales).
</details>

<details>
<summary><b>Ex 9</b> — Montrer que n est normal (n · u = 0)</summary>

On développe $\vec n\cdot\vec u$ avec les coordonnées littérales ; les termes s'annulent deux à deux (par exemple $a\,b-b\,a=0$), donc $\vec n\cdot\vec u=0$.
</details>

---

## 4. Exercices de consolidation

### 🟢 Facile

**F1.** $\vec u(1;2;3)$ et $\vec v(2;-1;0)$. Calculer $\vec u\cdot\vec v$ et $\|\vec u\|$. Que peut‑on dire ?

**F2.** Donner une équation du plan passant par $A(1;0;2)$ de vecteur normal $\vec n(2;-1;3)$. Le point $C(3;1;1)$ en fait‑il partie ?

**F3.** Plan $\mathcal P:\ 3x-y+2z-5=0$. Donner une équation du plan parallèle à $\mathcal P$ passant par $E(0;1;1)$.

<details>
<summary>Corrections faciles</summary>

**F1.** $\vec u\cdot\vec v=2-2+0=0$ : les vecteurs sont orthogonaux. $\|\vec u\|=\sqrt{1+4+9}=\sqrt{14}$.

**F2.** $2x-y+3z+d=0$ ; $A$ donne $2+6+d=0$, soit $d=-8$ :

$$2x-y+3z-8=0$$

Pour $C$ : $6-1+3-8=0$ ✔. Donc $C$ appartient au plan.

**F3.** Même normale $(3;-1;2)$ : $3x-y+2z+d=0$ ; $E$ donne $0-1+2+d=0$, donc $d=-1$ :

$$3x-y+2z-1=0$$
</details>

### 🟡 Moyen

Soit $A(1;1;0)$, $B(3;1;1)$, $C(1;3;2)$.

**M1.** Montrer que $A,B,C$ ne sont pas alignés, puis trouver un vecteur normal et une équation de $(ABC)$.

**M2.** Pour quelle valeur de $z$ le point $E(5;1;z)$ appartient‑il à $(ABC)$ ?

**M3.** Les plans $P:\ x+2y-2z-3=0$, $Q:\ 2x+4y-4z+1=0$ et $R:\ 2x+y+2z=0$ : étudier les positions relatives deux à deux.

<details>
<summary>Corrections moyennes</summary>

**M1.** $\overrightarrow{AB}(2;0;1)$ et $\overrightarrow{AC}(0;2;2)$ ne sont pas colinéaires. On cherche $\vec n(a;b;c)$ :

$$2a+c=0\qquad 2b+2c=0$$

Avec $a=1$ : $c=-2$, $b=2$, soit $\vec n(1;2;-2)$. Équation $x+2y-2z+d=0$ ; $A$ : $1+2+d=0$, $d=-3$ :

$$(ABC):\ x+2y-2z-3=0$$

Vérifications : $B$ : $3+2-2-3=0$ ✔ ; $C$ : $1+6-4-3=0$ ✔.

**M2.** $5+2-2z-3=0$, donc $z=2$.

**M3.**
- $\vec n_P(1;2;-2)$ et $\vec n_Q(2;4;-4)=2\vec n_P$ : colinéaires. Le point $(3;0;0)\in P$ donne dans $Q$ : $6+1=7\neq0$, donc $P$ et $Q$ sont **strictement parallèles**.
- $\vec n_P\cdot\vec n_R=2+2-4=0$ : $P\perp R$ (et donc $Q\perp R$).
</details>

### 🟠 Difficile

**D1.** Avec $P:\ x+2y-2z-3=0$ et $M(2;3;1)$ : déterminer le projeté orthogonal $H$ de $M$ sur $P$ et la distance $d(M,P)$.

**D2.** Cube $ABCDEFGH$ avec $A(0;0;0)$, $B(1;0;0)$, $D(0;1;0)$, $E(0;0;1)$. Montrer que $(EC)\perp(BDG)$, donner une équation de $(BDG)$ puis le point d'intersection de $(EC)$ et $(BDG)$.

<details>
<summary>Corrections difficiles</summary>

**D1.** Droite $(MH)$ de direction $\vec n(1;2;-2)$ : $(2+t;\ 3+2t;\ 1-2t)$. On injecte dans $P$ :

$$2+t+6+4t-2+4t-3=0\iff 9t+3=0\iff t=-\tfrac13$$

$$H\left(\tfrac53;\tfrac73;\tfrac53\right)$$

Vérification : $\frac53+\frac{14}3-\frac{10}3-3=0$ ✔. Distance : $MH=|t|\cdot\|\vec n\|=\frac13\times3=1$ (même résultat avec la formule : $\frac{|2+6-2-3|}{3}=1$).

**D2.** $C(1;1;0)$, $G(1;1;1)$. $\overrightarrow{EC}(1;1;-1)$, $\overrightarrow{BD}(-1;1;0)$, $\overrightarrow{BG}(0;1;1)$ :

$$\overrightarrow{EC}\cdot\overrightarrow{BD}=-1+1=0\qquad \overrightarrow{EC}\cdot\overrightarrow{BG}=1-1=0$$

$\overrightarrow{BD}$ et $\overrightarrow{BG}$ sont non colinéaires, donc $(EC)\perp(BDG)$. Équation : $x+y-z+d=0$ ; $B$ : $1+d=0$, d'où

$$(BDG):\ x+y-z-1=0$$

$(EC)$ : $(t;t;1-t)$. On injecte : $t+t-(1-t)-1=0$, donc $3t=2$, $t=\frac23$ :

$$\boxed{\left(\tfrac23;\tfrac23;\tfrac13\right)}$$
</details>

### 🔴 Très difficile

Reprenons $A(1;1;0)$, $B(3;1;1)$, $C(1;3;2)$ et $M(2;3;1)$.

**TD1.** Calculer $\cos\widehat{BAC}$, puis l'aire du triangle $ABC$.

**TD2.** En déduire le volume du tétraèdre $MABC$.

**TD3.** Soit $P_m:\ mx+2y-z+1=0$ et $Q:\ x-y+2z-3=0$. Pour quelle valeur de $m$ a‑t‑on $P_m\perp Q$ ? Existe‑t‑il $m$ tel que $P_m\parallel Q$ ?

<details>
<summary>Corrections très difficiles</summary>

**TD1.** $\overrightarrow{AB}\cdot\overrightarrow{AC}=0+0+2=2$, $AB=\sqrt5$, $AC=\sqrt8$ :

$$\cos\widehat{BAC}=\frac{2}{\sqrt{40}}=\frac{1}{\sqrt{10}}\qquad \sin\widehat{BAC}=\sqrt{1-\frac1{10}}=\frac{3}{\sqrt{10}}$$

$$\mathcal A=\frac12\sqrt5\sqrt8\cdot\frac3{\sqrt{10}}=\frac12\times\sqrt{40}\times\frac{3}{\sqrt{10}}=3$$

(Contrôle : $\|\overrightarrow{AB}\wedge\overrightarrow{AC}\|=\|(-2;-4;4)\|=6$ et $\frac{6}{2}=3$ ✔.)

**TD2.** La hauteur issue de $M$ est $d(M,(ABC))=1$ (question D1) :

$$V=\frac13\times3\times1=1$$

**TD3.** $\vec n_P(m;2;-1)$ et $\vec n_Q(1;-1;2)$.

- Perpendiculaires : $m-2-2=0\iff m=4$.
- Parallèles : il faudrait $\frac m1=\frac{2}{-1}=\frac{-1}{2}$, impossible. **Jamais parallèles.**
</details>

---

## 5. Sujet de bac S12 (corrections)

> Les questions rattachées aux chapitres vus plus tard (semaines 13/22) sont volontairement laissées de côté.

### Exercice 4 — Nouvelle‑Calédonie 2025 (cube, vrai/faux)

Repère : $A(0;0;0)$, $D(0;1;0)$, $C(1;1;0)$, $H(0;1;1)$, $F(1;0;1)$, $I\left(1;0;\frac23\right)$.

| Affirmation | Verdict | Justification |
|---|---|---|
| **1** | **FAUX** | À vérifier avec l'énoncé de la feuille (l'affirmation ne résiste pas au calcul avec les coordonnées ci‑dessus). |
| **2** | **VRAI** | $(HF)$ et $(DI)$ sont sécantes en $\left(\tfrac32;-\tfrac12;1\right)$ : $H+t(1;-1;0)$ et $D+s\left(1;-1;\tfrac23\right)$, $z:\ 1=\frac23s\Rightarrow s=\frac32$, puis $x:\ t=s=\frac32$. |
| **3** | **FAUX** | Avec $\vec u(\sin\alpha;\sin(\pi-\alpha);\sin(-\alpha))=\sin\alpha\,(1;1;-1)$ : $\vec u\cdot\overrightarrow{AC}=2\sin\alpha\neq0$. La vraie normale est proportionnelle à $(1;-1;-1)$. |
| **4** | **FAUX** | $N=\binom82=28\neq32$ (et non $\frac{8^2}{2}$). |

Le triangle $HAC$ a ses trois côtés égaux à $\sqrt2$ (équilatéral).

### Exercice 2 — Asie 2026

$A(1;2;3)$, $B(-1;3;1)$, $C(2;1;6)$, $D(3;-2;-1)$.

- **Q1.** $\vec n(1;4;1)$ vérifie $\vec n\cdot\overrightarrow{AB}=0$ et $\vec n\cdot\overrightarrow{AC}=0$, et $d=-(1+8+3)=-12$ :

$$(ABC):\ x+4y+z-12=0$$

- **Q3.** $\overrightarrow{AB}(-2;1;-2)$, $\overrightarrow{AC}(1;-1;3)$ : $\overrightarrow{AB}\cdot\overrightarrow{AC}=-9$, $AB=3$, $AC=\sqrt{11}$, d'où

$$\cos\widehat{BAC}=-\frac{3\sqrt{11}}{11}\qquad \sin\widehat{BAC}=\frac{\sqrt{22}}{11}$$

- **Aire de $ABC$** et **volume du tétraèdre** :

$$\mathcal A=\frac{3\sqrt2}{2}\qquad V=3$$

### Exercices 1 et 3 (rapides)

- **Ex 1** : $V=27$ ; $\alpha=\frac12$ et $\beta=\frac16$.
- **Ex 3** : angle $\approx 51^\circ$ ($\cos\widehat{BAC}=\frac{4}{\sqrt{20}\sqrt2}=\frac{\sqrt{10}}{5}$, soit $50{,}77^\circ$) ; plan d'équation $2x-y-z+4=0$ ; le plan $P_2$ a pour équation $x=2z$.

---

## 6. DM‑9 : le tétraèdre régulier caché dans le cube (pistes)

> À ne pas faire à la place de l'élève : donner seulement ces jalons.

Dans le cube d'arête 1 : le tétraèdre $ACFH$ a **toutes ses arêtes égales à $\sqrt2$** (diagonales de faces) : il est régulier.

1. Calculer les six longueurs : toutes valent $\sqrt2$.
2. Les faces sont équilatérales : angle de $60^\circ$ en chaque sommet.
3. Le plan $(CFH)$ a pour équation $x+y+z-2=0$.
4. Le pied de la hauteur issue de $A$ est $K\left(\tfrac23;\tfrac23;\tfrac23\right)$ (centre de gravité de $CFH$).
5. $AK=\frac{2\sqrt3}{3}$ et $\frac{AK}{AG}=\frac23$.
6. Volume : $V=\frac13\times\frac{\sqrt3}{2}\times\frac{2}{\sqrt3}=\frac13$ (vérifié aussi par : cube moins quatre coins $=1-4\times\frac16=\frac13$).

---

## 7. Fiche mémo (à garder)

$$\vec u\perp\vec v\iff\vec u\cdot\vec v=0$$

$$\text{plan }(A,\vec n):\ ax+by+cz+d=0,\ d=-\vec n\cdot\overrightarrow{OA}$$

$$d(M,\mathcal P)=\frac{|ax_M+by_M+cz_M+d|}{\sqrt{a^2+b^2+c^2}}$$

$$V_{\text{tétraèdre}}=\frac13\,\mathcal A_{\text{base}}\times h$$

**Réflexes de rédaction :** toujours **tester un point** après avoir trouvé une équation de plan ; justifier la **non‑colinéarité** de deux vecteurs ; conclure par une phrase en français.

**Énoncé :** soit le plan $\mathcal P : 2x - y + 2z - 6 = 0$ et le point $M(1;\,3;\,4)$. Calculer la distance de $M$ à $\mathcal P$.

**Étape 1 : lire les coefficients.** Le vecteur normal est $\vec n(2;-1;2)$, donc $a=2$, $b=-1$, $c=2$ et $d=-6$.

**Étape 2 : numérateur.** On remplace $x,y,z$ par les coordonnées de $M$ :

$$|2\times1-1\times3+2\times4-6|=|2-3+8-6|=|1|=1$$

**Étape 3 : dénominateur.** C'est la norme du vecteur normal :

$$\sqrt{2^2+(-1)^2+2^2}=\sqrt{9}=3$$

**Étape 4 : conclusion.**

$$d(M,\mathcal P)=\frac{1}{3}$$

**Remarques à donner à l'élève :**
- Si le numérateur vaut $0$, le point $M$ est dans le plan.
- La valeur absolue est indispensable, car une distance est positive.
- On peut vérifier avec la méthode du projeté. La droite $(MH)$ est $(1+2t;\ 3-t;\ 4+2t)$. On l'injecte dans le plan, ce qui donne $9t+1=0$, donc $t=-\frac13$. Alors $MH=|t|\times\|\vec n\|=\frac13\times3=\frac13$, ce qui confirme le résultat.
