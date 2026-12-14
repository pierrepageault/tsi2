# Espaces préhilbertiens réels

Dans ce chapitre, $E$ désigne un $\mathbb{R}$-espace vectoriel.

## Produit scalaire et norme {#sec-08-produit-scalaire}

::: {#def-produit-scalaire}

#### Produit scalaire

Un *produit scalaire* sur $E$ est une application
$\varphi : E \times E \to \mathbb{R}$ qui vérifie les propriétés suivantes :

1. Pour tout $u,v \in E$, $\varphi(u,v) = \varphi(v,u)$ *(symétrie)*,

2. $\varphi$ est linéaire par rapport à sa première variable, et par rapport
   à sa deuxième variable *(bilinéarité)*,

3. Pour tout $v \in E$, on a $\varphi(v,v) \geqslant 0$, avec égalité si et
   seulement si $v = 0_E$ *(défini positif)*.

:::

::: {#nte-notation .callout-note}

#### Notations

On note souvent $\langle u, v \rangle$ ou $u \cdot v$ le produit scalaire de
$u$ et de $v$. Avec cette dernière notation, les deux premières propriétés d'un produit
scalaire sont plus communément appelées *commutativité* et *distributivité* ;
elles indiquent bien que l'on *calcule* avec un produit scalaire comme l'on
calcul avec le produit usuel des réels. 

:::


::: {#exm-ps-canoniques}

#### Produit scalaire euclidien sur $\mathbb{R}^{n}$

Le produit scalaire le plus important est le produit scalaire *euclidien* ou
*canonique* usuel
sur $\mathbb{R}^{n}$ :

$$
    \forall x,y \in \mathbb{R}^{n},\ \langle u,v\rangle = \sum_{i=1}^{n}x_{i}y_{i}.
$$

Pour $n=2$, on dispose de la formule bien connue 

$$
    \langle x,y \rangle = \lVert x \rVert \cdot \lVert y \rVert \cos
    \theta.
$$

qui contient toute l'intuition d'un produit scalaire général (Cauchy-Schwarz,
orthogonalité,...)

::: {#fig-08-produit-scalaire-plan}

![](./tikz/svg/08-1.svg)

Produit scalaire dans le plan.

:::

:::

Il existe de nombreux autres produits scalaires sur $\mathbb{R}^{n}$, et sur des
espaces vectoriels plus abstraits. L'aspect défini positif de ceux-ci est
toujours basé sur l'un des deux résultats suivants.

::: {#prp-ps}

#### La somme et l'intégrale sont définies positives

1. Une somme (finie ou non) de termes *positifs ou nuls* est positive, et elle
   est nulle ssi chaque
   terme de la somme est nul,

2. l'intégrale (classique ou généralisée) sur un intervalle $I$ d'une fonction
   $f$ *positive ou nulle* et *continue* sur $I$ est positive ou nulle, et est nulle ssi $f$ est
   identiquement nulle sur $I$.

:::

::: {#exm-ps-integral}

Sur $\mathbb{R}[X]$, l'application
$\varphi(P,Q) = \int_0^1 P(t)Q(t)\,dt$ est un produit scalaire.

::: {.details}

Pour $P,Q \in \mathbb{R}[X]$, la fonction $t \mapsto P(t)Q(t)$ est continue sur
le segment $[0,1]$ : $\varphi(P,Q)$ est donc bien défini.

1. *Symétrie.* Pour tout $P,Q \in \mathbb{R}[X]$, $\varphi(P,Q) = \int_0^1
   P(t)Q(t)\,dt = \int_0^1 Q(t)P(t)\,dt = \varphi(Q,P)$.

2. *Bilinéarité.* Pour $P_1,P_2,Q \in \mathbb{R}[X]$ et
   $\lambda,\mu \in \mathbb{R}$, la linéarité de l'intégrale donne

   $$
   \varphi(\lambda P_1 + \mu P_2, Q)
   = \lambda \int_0^1 P_1(t)Q(t)\,dt + \mu \int_0^1 P_2(t)Q(t)\,dt
   = \lambda\, \varphi(P_1,Q) + \mu\, \varphi(P_2,Q).
   $$

   $\varphi$ est donc linéaire par rapport à sa première variable, et par
   symétrie, elle l'est aussi par rapport à la seconde.

3. *Caractère défini positif.* Soit $P \in \mathbb{R}[X]$. La fonction
   $t \mapsto P(t)^2$ est continue et positive sur $[0,1]$, donc
   $\varphi(P,P) = \int_0^1 P(t)^2\,dt \geqslant 0$. Si de plus
   $\varphi(P,P) = 0$, alors d'après la @prp-ps, $P(t)^2 = 0$ pour tout
   $t \in [0,1]$. Le polynôme $P$ possède alors une infinité de racines : c'est
   le polynôme nul.

$\varphi$ est donc bien un produit scalaire sur $\mathbb{R}[X]$.

:::

:::

::: {#def-espace-prehilbertien}

Un **espace préhilbertien réel** est un couple $(E,\varphi)$ où $E$ est un
$\mathbb{R}$-espace vectoriel et $\varphi$ est un produit scalaire sur $E$.
Un **espace euclidien** est un espace préhilbertien réel de dimension finie.

:::


::: {#def-norme}

Soit $(E,\varphi)$ un espace préhilbertien réel. La **norme** (associée au produit scalaire $\varphi$) d'un vecteur $v \in E$ est la quantité 

$$\lVert v \rVert = \sqrt{\varphi(v,v)}.$$

:::

::: {#rem-norme-euclidienne}

La norme d'un vecteur $v$ généralise la notion de *longueur* : pour le produit scalaire euclidien classique du plan, on retrouve la formule usuelle 

$$
    \lVert (x_1,x_2)\lVert = \sqrt{x_1^{2}+x_{2}^{2}}.
$$

:::

::: {#nte-cauchy-schwarz .callout-note}

#### L'inégalité de Cauchy-Schwarz dans le plan

Dans le plan, il existe une inégalité simple entre la norme de deux vecteurs et
leur produit scalaire :

$$
    |\langle u,v \rangle| = \lVert u \rVert \cdot \lVert v \rVert|\cos \theta| \leqslant \lVert u \rVert \cdot \lVert v \rVert,
$$

avec égalité ssi $|\cos \theta =1|$ i.e. ssi $u$ est $v$ sont *colinéaires*.

Cette propriété semble découler de la *formule* donnant le produit scalaire
de $u$ et de $v$ ; il n'en est rien. Elle résulte en fait uniquement de la *symétrie*, de la *bilinéarité* et de l'aspect *défini positif* d'un produit scalaire. Il en sera de même de toutes les propriétés des produits scalaires.

:::

::: {#prp-cauchy-schwarz}

#### Inégalité de Cauchy-Schwarz

Soit $(E,\varphi)$ un espace préhilbertien réel, de norme associée $\lVert \cdot
\rVert$. Pour tout $u,v \in E$, on a

$$|\varphi(u,v)| \leqslant \lVert u \rVert \cdot \lVert v \rVert,$$

avec égalité si et seulement si $u$ et $v$ sont liés.

:::
::: {#prp-proprietes-norme}

#### Propriétés de la norme

Soit $(E,\varphi)$ un espace préhilbertien réel, de norme associée $\varphi$.
Alors

1. pour tout $v \in E$, $\lVert v \rVert \geqslant 0$, avec égalité si et
   seulement si $v = 0_E$,

2. pour tout $\lambda \in \mathbb{R}$ et $v \in E$,
   $\lVert \lambda v \rVert = |\lambda| \cdot \lVert v \rVert$,

3. pour tout $u,v \in E$,
   $\lVert u+v \rVert \leqslant \lVert u \rVert + \lVert v \rVert$
   *(inégalité triangulaire, ou de Minkowski)*.

:::

::: {#def-distance}

Si $u,v \in E$, la **distance** entre $u$ et $v$ est la quantité
$d(u,v) = \lVert u - v \rVert$.

:::

::: {#fig-08-distance-vecteurs layout-ncol=2}

![](./tikz/svg/08-3a.svg)

![](./tikz/svg/08-3b.svg)

Distance entre deux vecteurs. Lorsqu'on parle de distance entre $u$ et $v$, il est plus clair de ne pas représenter l'origine, et de voir $u$ et $v$ comme des « points ».

:::

::: {#exm-distance-plan}

#### Distance entre deux points du plan

La distance entre deux vecteurs d'un espace préhilbertien réel généralise la
distance usuelle entre deux points $A,B$ du plan :

$$
d(A,B) = \lVert B-A \rVert = \lVert \overrightarrow{AB} \rVert =
\sqrt{(x_B-x_A)^{2} + (y_{B}-y_{A})^{2}}.
$$

:::

::: {#prp-distance}

#### Propriété de la distance

Soit $(E,\varphi)$ un espace préhilbertien réel, de distance associée $d$. Alors

1. pour tout $u,v \in E$, $d(u,v)=d(v,u)$,

2. pour tout $u, v \in E$, $d(u,v)=0 \Longleftrightarrow u=v$,

3. pour tout $u,v,w \in E$,

   $$
    d(u,v) \leqslant d(u,w)+ d(w,v).
   $$

::: {#fig-08-inegalite-triangulaire}

![](./tikz/svg/08-2.svg)

Inégalité triangulaire.

:::

:::



## Orthogonalité {#sec-08-orthogonalite}

::: {#def-vecteurs-orthogonaux}

Deux vecteurs $u,v \in E$ sont **orthogonaux** si et seulement si
$\langle u,v \rangle = 0$. On note alors $u \perp v$.

:::

::: {#thm-pythagore}

#### Théorème de Pythagore

Deux vecteurs $u$ et $v$ de $E$ sont orthogonaux si et seulement si

$$\lVert u+v \rVert^2 = \lVert u \rVert^2 + \lVert v \rVert^2.$$

:::

::: {#def-sev-orthogonaux}

Deux sous-espaces vectoriels $F$ et $G$ de $E$ sont **orthogonaux** si et
seulement si pour tout $u \in F$ et $v \in G$, on a $\langle u,v \rangle = 0$.
On note alors $F \perp G$ et on les représente à l'aide d'un angle droit.


::: {#fig-08-sev-orthogonaux}

![](./tikz/svg/08-4.svg)

Deux sous-espaces orthogonaux.

:::

:::

::: {#exm-droites-plans}

Droites et plans orthogonaux dans l'espace euclidien usuel $\mathbb{R}^{2}$ ou
$\mathbb{R}^{3}$.

:::

::: {#prp-intersection-orthogonaux}

#### Somme directe et orthogonalité

Si $F \perp G$, la somme $F+G$ est nécessairement directe i.e.  $F \cap G = \{0_E\}$.

:::

::: {#exm-plans-non-orthogonaux}

Deux plans de l'espace ne peuvent pas être orthogonaux (car leur intersection
contient au moins une droite).

::: {#fig-08-plans-non-orthogonaux}

![](./tikz/svg/08-5.svg)

Deux plans de l'espace ne sont jamais orthogonaux.

:::

:::

::: {#def-orthogonal-sev}

Soit $F$ un sous-espace vectoriel de $E$. L'**orthogonal** de $F$, noté $F^{\perp}$,
est l'ensemble

$$F^{\perp} = \{ v \in E \mid \forall u \in F,\ \langle u,v \rangle = 0 \}.$$

::: {#fig-08-orthogonal-sev}

![](./tikz/svg/08-6.svg)

Orthogonal d'un sous-espace vectoriel.

:::

:::

::: {#prp-orthogonal-est-sev}

#### Propriétés de l'orthogonale

Soit $F$ un sous-espace vectoriel de $(E,\varphi)$. Alors 

1. $F^{\perp}$ est un sous-espace vectoriel de $E$ orthogonal à $F$,

2. Si $G$ est un sous-espace vectoriel de $E$ orthogonal à $F$, alors $G
   \subset F^{\perp}$.

::: {#fig-08-orthogonal-plus-grand}

![](./tikz/svg/08-7.svg)

L'orthogonal de $F$ est le plus grand sous-espace vectoriel orthogonal à $F$ (au sens de l'inclusion).

:::

:::


::: {#prp-caracterisation-orthogonal}

#### Caractérisation à l'aide d'une famille génératrice

Si $F = \operatorname{Vect}(\mathcal{G})$, alors $v \in F^{\perp}$ si et
seulement si pour tout $u \in \mathcal{G}$, on a $\langle u,v \rangle = 0$.

:::

::: {#exm-ortho-droite}

#### Orthogonale d'une droite dans $\mathbb{R}^{3}$

Dans $\mathbb{R}^{3}$, l'orthogonale de la droite $D$ engendrée par un vecteur
non nul $n=(a,b,c)$ est le plan vectoriel d'équation cartésienne $ax+by+cz=0$.

::: {#fig-08-orthogonal-droite}

![](./tikz/svg/08-8.svg)

Orthogonal de la droite $D = \operatorname{Vect}(n)$.

:::

:::


::: {#prp-somme-directe}

#### Somme directe 

Si $F$ est un sous esapce vectoriel de *dimendion finie* de $(E,\varphi)$,
alors 

$$
    E = F \oplus F^{\perp}.
$$

:::

::: {#nte-matrice-gram .callout-note}

#### Matrice de Gram

La démonstration introduit la *matrice de Gram* associée à une base
$(e_{1},\dots,e_{n})$ de $F$, définie par 

$$
    G = (\varphi(e_i,e_j))_{1 \leqslant i,j \leqslant n} \in S_{n}(\mathbb{R}).
$$

On montrera que cette matrice est symétrique, définie positive, ce qui fournira
une autre démonstration de son inversibilité. 

:::

<!-- L'inversibilité de la matrice de Gram est une conséquence de l'*unicité* de $v$ ! -->

::: {#cor-somme-directe}

#### Double orthogonal

Si $(E,\varphi)$ est de *dimension finie*, alors pour tout sous-espace
vectoriel $F$ de $E$, on a $F = (F^{\perp})^{\perp}$.

:::

::: {#rem-cas-general}

Dans le cas général, on dispose seulement de l'inclusion $F \subset (F^{\perp})^{\perp}$. 

:::


## Projection orthogonale sur un sous-espace de dimension finie {#sec-08-projection}

### Projection orthogonale

::: {#def-projecteur-orthogonal}

#### Projection orthogonale sur un sous-esapce de dimension finie

Soit $F$ un sous-esapce vectoriel de *dimension finie* de $(E,\varphi)$. Le
projecteur orthogonal sur $F$ est le projecteur sur $F$ parallèlement à $F^{\perp}$.

::: {#fig-08-projection-orthogonale}

![](./tikz/svg/08-9.svg)

Projection orthogonale sur $F$.

:::

:::

::: {#nte-proj-ortho .callout-note}

Un projecteur orthogonal est avant tout un projecteur ! En particulier, si $q$
désigne la projetion orthogonale sur $F^{\perp}$, alors
$p+q=\operatorname{Id}$.

::: {#fig-08-lien-p-q}

![](./tikz/svg/08-10.svg)

Lien entre $p$ et $q$ : $u - p(u) = q(u)$.

:::

:::

::: {#def-projecteur-orthogonal}

#### Projecteur orthogonal

Un projecteur $p$ de $(E,\varphi)$ est un projecteur orthogonal si
$\operatorname{im} p \perp \ker p$.

:::

::: {#rem-projecteur-ortho}

Un projecteur orthogonal est donc un projeteur dont les sous-espaces propres
$E_{0}(p)= \ker p$ et $E_{1}(p) = \operatorname{im} p$ sont *orthogonaux*. On a
alors $\operatorname{im}(p) = \ker(p)^{\perp}$ et $p$ est le *projecteur
orthogonal* sur $\operatorname{im}(p)$.

:::

Les projecteurs orthogonaux sont important car ils permettent de calculer des distances, et donc de résoudre des problèmes d'*optimisatoin*. 

::: {#def-distance-sev}

#### Distance à un sous-espace vectoriel de dimension finie

Soit $F$ un sous-espace vectoriel de *dimension finie* de $(E,\varphi)$ et $v
\in E$. La *distance* de $v$ à $F$ est le scalaire

$$
    d(v,F) = \inf_{u \in F} d(u,v) = \inf_{u \in F} \lVert u-v \lVert.
$$

::: {#fig-08-distance-sev}

![](./tikz/svg/08-11.svg)

Distance à un sous-espace vectoriel de dimension finie.

:::

:::

::: {#exm-distance-sin}

Minimiser la quantité 

$$
    \sqrt{\int_0^{\pi} (\sin t - at^{2} -bt-c)^{2}dt},
$$

lorsque $a,b$ et $c$ parcourent $\mathbb{R}$ revient à calculer une distance. 

::: {.details}

On considère l'espace vectoriel $E=C^{0}([0,\pi],\mathbb{R})$ muni du produit
scalaire

$$
   \forall f,g \in E,\ \langle f,g \rangle = \int_{0}^{\pi} f(t)g(t)dt.
$$

Puisque $\sqrt{\int_{0}^{\pi}(\sin t- at^{2}-bt-c)^{2}dt}= \lVert \sin - P \rVert$ avec
$P(t)=at^{2}+bt+c$. Il s'agit donc de calculer $d(\sin,F)$ avec $F =
\operatorname{Vect}(t \mapsto 1,\ t \mapsto t, t \mapsto t^{2})$.

:::
:::

Comme suggéré par l'intuition euclidienne, le minimum est atteint au
projeté orthogonal.

::: {#thm-projection}

#### Théorème de projetion

Soit $F$ un sous-espace vectoriel de dimension *finie* de $(E,\varphi)$ et $v
\in E$. Alors l'$\inf$ définissant la distance de $v$ à $F$ est un $\min$,
atteint en un *unique* point qui est le projeté orthogonal $p(v)$ de $v$ sur $F$. 

::: {#fig-08-theoreme-projection}

![](./tikz/svg/08-12.svg)

Théorème de projection.

:::

:::

::: {#exm-sin}

L'$\inf$ de l'exemple précédent est un $\min$, atteint au projeté orthogonale
$P$ de $\sin$ sur $F= \operatorname{Vect}(1,t,t^{2})$.

:::

Pour calculer des distances (et donc *minimiser* certaines quantités), on est donc amené à calculer des projetés orthogonaux sur des espaces de
dimension finie. Puisque un projecteur orthogonal est avant tout un projecteur,
on dispose de la caractérisation suivante :

::: {#prp-caractérisation-projete}

#### Caractérisation du projeté orthogonal

Soit $F$ un sous-espace vectoriel de dimension *finie* de $(E,\varphi)$ et $v
\in E$. Le projecté orthogonal de $v$ sur $F$ est caractérisé par les deux
conditions

$$
    \begin{cases}
      v \in F,\\
      v-p(v) \in F^{\perp}.
    \end{cases}
$$
:::

::: {#tip-caractérisation .callout-tip}

Si $F= \operatorname{Vect}(e_{1},\dots,e_{n})$, la première condition fournit
$n$ *équations*, tandis que la deuxième condition fournit $n$ équations.

:::

::: {#exm-calcul-sin}

On reprend l'@exm-distance-sin. Il s'agit de calculer le projeté orthogonal 
de $\sin$ sur $F=\operatorname{Vect}(1,t,t^{2})$. Notons $P= at^{2}+bt+c$ ce projeté
orthogonal. Celui-ci est carctérisé par les trois équations

$$
    \begin{cases}
       \langle \sin - P, 1\rangle =0,\\
       \langle \sin - P, t\rangle =0,\\
       \langle \sin - P,t^{2}\rangle = 0,
    \end{cases}
$$

i.e. 

$$
    \begin{cases}
        a \langle t^{2},1\rangle + b \langle  t,1 \rangle + c
        \langle 1,1 \rangle = \langle \sin,1 \rangle,\\
        a \langle t^{2},t\rangle + b \langle t,t \rangle + c
        \langle 1,t \rangle = \langle \sin,t \rangle,\\
        a \langle t^{2},t^{2}\rangle + b \langle t,t^{2} \rangle + c
        \langle 1,t^{2} \rangle = \langle \sin,t^{2} \rangle.
    \end{cases}
$$

La matrice associée à ce système est la *matrice de Gram*

$$
    G = \begin{pmatrix}
       \langle t^{2},1 \rangle &\langle t,1 \rangle &\langle 1,1 \rangle\\
\langle t^{2},t \rangle&\langle t,t \rangle&\langle 1,t \rangle\\
\langle t^{2},t^{2} \rangle&\langle t,t^{2} \rangle&\langle 1,t^{2} \rangle
    \end{pmatrix} \in \mathcal{M}_{3}(\mathbb{R}).
$$

et le second membre est 

$$
    \begin{pmatrix}
        \langle \sin,1\rangle\\
        \langle \sin, t \rangle\\
        \langle \sin, t^{2}\rangle
    \end{pmatrix}
$$

La résolution de ce système donne le triplet $(a,b,c)$ optimal (tous les
calculs sont explicites). 

Les coefficients de $G$ et du second membre se calculent ici à la main : pour
$i,j \in \{0,1,2\}$, $\langle t^{i},t^{j}\rangle = \frac{\pi^{i+j+1}}{i+j+1}$,
et par intégrations par parties,

$$
    \langle \sin,1 \rangle = 2,\quad
    \langle \sin,t \rangle = \pi,\quad
    \langle \sin,t^{2} \rangle = \pi^{2}-4.
$$

On obtient

$$
    a = \frac{60}{\pi^{3}} - \frac{720}{\pi^{5}} \approx -0{,}4177,\quad
    b = -\frac{60}{\pi^{2}} + \frac{720}{\pi^{4}} \approx 1{,}3122,\quad
    c = \frac{12}{\pi} - \frac{120}{\pi^{3}} \approx -0{,}0505,
$$

et la distance cherchée vaut $d(\sin,F) = \lVert \sin - P \rVert \approx
0{,}0306$.

Ces calculs se mènent aussi numériquement en Python. On calcule les produits
scalaires avec `quad`, puis on résout le système avec `np.linalg.solve`.

```python
import numpy as np
import scipy.integrate as integr
import matplotlib.pyplot as plt

def ps(f, g):
    """Produit scalaire de f et g sur [0, pi]."""
    return integr.quad(lambda t: f(t) * g(t), 0, np.pi)[0]

inconnues = [lambda t: t**2, lambda t: t, lambda t: 1]  # coefficients a, b, c
tests = [lambda t: 1, lambda t: t, lambda t: t**2]      # une équation par fonction

G = np.array([[ps(f, g) for f in inconnues] for g in tests])  # matrice de Gram
B = np.array([ps(np.sin, g) for g in tests])                  # second membre
a, b, c = np.linalg.solve(G, B)

P = lambda t: a * t**2 + b * t + c
d = np.sqrt(ps(lambda t: np.sin(t) - P(t), lambda t: np.sin(t) - P(t)))
print(a, b, c, d)

t = np.linspace(0, np.pi, 200)
plt.plot(t, np.sin(t), label="sin")
plt.plot(t, P(t), "--", label="P")
plt.legend()
plt.show()
```

::: {#fig-08-approximation-sin}

![](./tikz/svg/08-14.svg)

La fonction $\sin$ et sa meilleure approximation $P$ sur $[0,\pi]$ par un
polynôme de degré au plus $2$, au sens de la norme associée au produit scalaire.

:::

:::


### Familles orthogonales, orthonormées

Les problèmes de projection orthogonales deviennent vite gourmands en calcul. Il
peut donc être intéressant de construire des bases qui *facilitent les calculs*; c'est
le principe des bases *orthonormées*. Celle-ci rendent trivial trois problèmes
calculatoires importants:

- calculer les coordonnées d'un vecteur dans une base,
- calculer des produits scalaires et des normes,
- calculer des projetés orthogonaux.

::: {#def-famille-orthonormee}

Une famille $\mathcal{F}$ de vecteurs de $E$ est **orthogonale** si ses
éléments sont deux à deux orthogonaux. Elle est **orthonormée** si ses
éléments sont de plus deux à deux *unitaires*, c'est-à-dire de norme $1$.

:::

::: {#exm-bases-canoniques}

Les bases canoniques de $\mathbb{R}^n$, $\mathcal{M}_{n,1}(\mathbb{R})$ et
$\mathcal{M}_{n,p}(\mathbb{R})$ sont orthonormées pour leurs produits scalaires
canoniques. Attention, la base canonique de $\mathbb{R}[X]$ n'est en général
pas orthonormée pour les produits scalaires rencontrés en pratique. 

:::

::: {#prp-famille-orthogonale-libre}

#### Liberté

Toute famille orthogonale de vecteurs non nuls de $(E,\varphi)$ est libre.

:::

::: {#cor-famille-orthonorme-libre}

Toute famille orthonormée de $(E,\varphi)$ est libre.

:::

::: {#tip-normalisation .callout-tip}

Si $\mathcal{F}$ est une famille orthogonale de vecteurs non nuls, on peut
facilement la rendre orthonormée en normant ses vecteurs, c'est-à-dire en les
divisant par leur norme.

:::

::: {#prp-calculs-base-orthonormee}

#### Calculs dans une base orthonormée

Si $\mathcal{B} = (\varepsilon_1, \dots, \varepsilon_n)$ est une base
*orthonormée* de $E$, et si
$u = u_1 \varepsilon_1 + \dots + u_n \varepsilon_n$ et
$v = v_1 \varepsilon_1 + \dots + v_n \varepsilon_n$, alors

1. $\forall i \in \{1,\dots,n\},\quad u_i = \langle u, \varepsilon_i \rangle$.

2. $\displaystyle \langle u,v \rangle = \sum_{i=1}^n u_i v_i$,

3. $\displaystyle \lVert u \rVert = \sqrt{\sum_{i=1}^n u_i^2}$,


:::


::: {#cor-formule-projection}

#### Projection en base orthonormée 

Si $F$ est un sous-espace vectoriel de $E$ de dimension finie, et si
$\mathcal{B} = (\varepsilon_1, \dots, \varepsilon_r)$ est une base *orthonormée*
de $F$, alors le projeté orthogonal d'un vecteur $u \in E$ sur $F$ est

$$ p(u)= \sum_{i=1}^r \langle u, \varepsilon_i \rangle \, \varepsilon_i.$$


:::


Il existe un procédé général pour orthonormer une famille; c'est le procédé de
Gram-Schmidt. Il faut savoir le mettre en oeuvre pour $2$ ou $3$ vecteurs. Au
dela, on utilise l'outil informatique.


::: {#prp-gram-schmidt}

#### Procédé d'orthonormalisation de Gram-Schmidt

Soit $\mathcal{F} = (e_1, \dots, e_n)$ une famille *libre* de $E$. Alors il
existe une famille *orthonormée* $\mathcal{G} = (\varepsilon_1, \dots,
\varepsilon_n)$ de $E$ telle que

$$\forall i \in \{1,\dots,n\},\quad
\operatorname{Vect}(e_1,\dots,e_i) =
\operatorname{Vect}(\varepsilon_1,\dots,\varepsilon_i).$$

:::

::: {#tip-gram-schmidt .callout-tip}

#### Procédé de Gram-Schmidt

Le procédé de Gram-Schmidt se résume simplement : l'itération consite à retirer
au vecteur suivant sa projection orthogonale sur l'espace vectoriel engendré
par les vecteurs précédent, puis à normer le résultat.

::: {#fig-08-gram-schmidt}

![](./tikz/svg/08-13.svg)

Procédé de Gram-Schmidt : on « redresse » le vecteur $e_{k+1}$ en lui retirant sa projection orthogonale sur $\operatorname{Vect}(\varepsilon_1,\dots,\varepsilon_k)$.

:::

:::

::: {#exm-gram-schmidt-r3}

Orthonormaliser dans $\mathbb{R}^3$ la famille $u = (1,-1,0)$ et
$v = (2,1,1)$ à l'aide du procédé de Gram-Schmidt.

::: {.details}

On munit $\mathbb{R}^{3}$ de son produit scalaire canonique.

1. *Premier vecteur.* On norme $u$ : $\lVert u \rVert = \sqrt{2}$, donc
   $$\varepsilon_1 = \frac{u}{\lVert u \rVert} = \frac{1}{\sqrt{2}}(1,-1,0).$$

2. *Second vecteur.* On retire à $v$ sa projection orthogonale sur
   $\operatorname{Vect}(\varepsilon_1)$. Comme
   $\langle v, \varepsilon_1 \rangle = \frac{2-1}{\sqrt{2}} = \frac{1}{\sqrt{2}}$,

   $$
   \varepsilon_2^{*} = v - \langle v, \varepsilon_1 \rangle\, \varepsilon_1
   = (2,1,1) - \frac{1}{2}(1,-1,0)
   = \left(\frac{3}{2}, \frac{3}{2}, 1\right).
   $$

   On vérifie que $\langle \varepsilon_2^{*}, u \rangle = \frac{3}{2} -
   \frac{3}{2} + 0 = 0$. Enfin, $\lVert \varepsilon_2^{*} \rVert^{2} =
   \frac{9}{4} + \frac{9}{4} + 1 = \frac{11}{2}$, d'où

   $$
   \varepsilon_2 = \frac{\varepsilon_2^{*}}{\lVert \varepsilon_2^{*} \rVert}
   = \frac{1}{\sqrt{22}}(3,3,2).
   $$

La famille $\left(\frac{1}{\sqrt{2}}(1,-1,0),\ \frac{1}{\sqrt{22}}(3,3,2)\right)$
est orthonormée et engendre le même plan que $(u,v)$.

:::

:::

::: {#cor-base-orthonormee}

#### Existence de bases orthonormées

Tout espace euclidien possède une base orthonormée.

:::



\newpage

## Exercices {.unnumbered}

{{< include ./td/08.md >}}
