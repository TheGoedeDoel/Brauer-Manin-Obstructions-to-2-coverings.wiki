	
\textbf{Three Torsion in the Tate-Shafarevich Group}
		
		The following non-singular curve $X/\mathbb{Q}$, known as the Selmer curve, 
		\begin{equation}\label{selmer curve}
		X: 3x^3 + 4y^3 + 5z^3 = 0, 
		\end{equation}
		is non-trivial of order 3 in the Tate-Shafarevich group of the elliptic curve 
		\[
		E: x^3+y^3+60z^3 = 0 
		\]
		of conductor $24300 = 2^2\cdot 3^5\cdot 5^2$. In \cite{selmer}, Selmer considers  the general class of curves 
		\[
		aX^3 + bY^3 + cZ^3 = 0.
		\]
		He created tables for many different choices of $a,b,c$ pp 347-360, documenting which of the curves are soluble or insoluble. Of particular interest for us is table $4^b$ on p 352. For the $a,b,c$ as in (\ref{selmer curve}), he computes that $X(\Q)= \emptyset$ using infinite descent on the Jacobian $X^3 + Y^3 = 60Z^3$ and some computations involving class groups and units of the cubic extension $\mathbb{Q}(\sqrt[3]{6})$ \cite[Theorem IX p 306 and Chapter VII p 277]{selmer}. We recommend the reader to look through \cite{conrad} if one wishes to see the explit computations.  
		
		For our purposes, it will be natural to append the primitive third root of unity $\rho\in\mu_{3}$ to $\mathbb{Q}$ since we will be working with cubic extensions of $\mathbb{Q}$; otherwise, those fields will not be Galois. As mentioned in \cite[p 211]{selmer}, the curve $X$ remains insoluble over $K = \mathbb{Q}(\rho)$.  
		
		Now the first step is to devise a method to compute $\text{Pic}(X_{v})/3\text{Pic}(X_{v})$ for any $v\in\mathfrak{M}(K)$. By Proposition \ref{proposition 5.1.2}, we have that 
		\[
		\text{Pic}(X_v)/3\text{Pic}(X_v) \cong \Z/3\Z \oplus E(K_v)/3E(K_v). 
		\] 
		Thus problem is reduced to computing $E(K_v)/3E(K_v)$ and $K_v$-rational points $\mathcal{P}_v\in E(K_v)$. Let $C := -24300$. Now we have that $E(K)[3]$ is nonempty, so $E(K_v)[3]$ is also nonempty. Let $P := (0,90\sqrt{-3})\in E(K_v)[3]$; This determines a 3-isogeny $\psi : E\rightarrow E'$ where 
		\[
		E' : v^2 = u^3 - 27C
		\] 
		where 
		\[
		\psi := \bigg(\frac{y^2+ 3C}{x^2},\frac{y(x^3-8C)}{x^3}\bigg) . 
		\]
		then repeating the process from above we obtain that the dual isogeny is given by 
		\[
		\hat{\psi} := \bigg(\frac{v^2- 3\cdot 27C}{9u^2},\frac{v(u^3+8\cdot 27C)}{27u^3}\bigg)
		\]
		%Then $\psi$ and its dual $\hat{\psi}$ determine an exact sequence which will be useful for computing $E(K_v)/3E(K_v)$ as in standard descent by isogeny: 
%		\[
%		0 \rightarrow E'(K_v)[\hat{\psi}]/\psi(E(K_v)[3])\rightarrow E'(K_v)/\psi(E(K_v))\rightarrow E(K_v)/3E(K_v)\rightarrow E(K_v)/\psi'(E'(K_v))\rightarrow 0 
%		\]
		We know that $\psi$ is surjective as it is a nonconstant map of curves; suppose that $E'(K_v)\ni Q' = (u,v)=\psi(Q)=\psi(x,y)$, where $Q\in E$ is not necessarily rational. Our goal is to determine the map $\delta : E'(K_v)/\psi(E(K_v))\rightarrow K_v^*/K_v ^{*^3}$. First, we map $E'(K_v)/\psi(E(K_v)) \rightarrow H^1(K_v,E[\psi]), Q'\mapsto (\sigma\mapsto Q^\sigma-Q)$. Then the map $E[\psi]\rightarrow \mu_{3}, P\mapsto \rho$ induces the isomorphism $H^1(K_v, E[\psi])\rightarrow H^1(K_v, \mu_3)$, which will send
		\begin{flalign*}
			(\sigma \mapsto Q^\sigma - Q)\longmapsto \sigma \mapsto \begin{cases} 1 & \text{if } Q^\sigma - Q  =\mathcal{O}\\
				\rho & \text{if } Q^\sigma - Q  =P \\
				\rho^2 & \text{if } Q^\sigma - Q  = 2P
			\end{cases}
		\end{flalign*}
		Finally, we have that $H^1(K_v, \mu_3)\cong K_v^*/K_v^{*^3}$ by the canonical isomorphism from Galois cohomology. This implies that every cocycle is defined by an element $\alpha =\beta^3 \mapsto (\sigma \mapsto \beta^\sigma/\beta)$. Hence, we need to determine the action of $\sigma \in G_{K_v}$ on the element $Q$ to find the image of $Q'$ in $K_v^*/K_v^{*^3}$. First, we assume that $u\neq 0$, then using the definition of $\psi$ we have that 
		\[
		u=\frac{y^2+3C}{x^2}.
		\]
		
		Multiplying through by $x^2$ and using the defining equation for $E$, we obtain $x^3 - ux^2 +4C = 0.$ The discriminant of this polynomial is $16Cv^2$, a square in $K_v^*$. Therefore, we have that the splitting field of this polynomial is obtained by appending any root to $K_v$. Using the cubic formula and simplifying, we obtain that one of the roots is given by $x = \frac{1}{3}\sqrt[3]{e} + \frac{1}{3}\sqrt[3]{\bar{e}} - \frac{u}{3}$, where $e = (v+\sqrt{-27C})^2$ and $\bar{e} = (v-\sqrt{-27C})^2$, with $\sqrt{-27C}=2\cdot 3^4\cdot 5\in \mathbb{Q}$. From Cardano's formulas, the other roots are $\rho\frac{1}{3}\sqrt[3]{e} + \rho^2\frac{1}{3}\sqrt[3]{\bar{e}} - \frac{u}{3}$ and $\rho^2\frac{1}{3}\sqrt[3]{e} + \rho\frac{1}{3}\sqrt[3]{\bar{e}} - \frac{u}{3}$. We also have that $\sqrt[3]{e}\sqrt[3]{\bar{e}}=u^2$, so that the Galois action of $\sigma$ on  $\sqrt[3]{e}$ determines that of $\sqrt[3]{\bar{e}}$. Therefore, the action of $\sigma$ on $Q$ is determined by the action on $\sqrt[3]{e}$. Moreover, there is an identity $(v+\sqrt{-27C})^2 = \frac{1}{v + \sqrt{-27C}}$ in $K_{v}^*/K_{v}^{*^3}$, which determines the map. 
		
		Now $K_v(Q)/K_v$ is thus at worst a degree 3 extension. We can also show that $e\in K_v^{*^3}$ if and only if $Q' \in \psi(E(K_v))$. If we consider the three torsion point $(0, \sqrt{-27C})$, then we see using the map $\phi$ that $y^2 + 3C =0$, which implies $ y= \sqrt{-3C}\in\mathbb{Q}\subseteq K_v$ and $x=\sqrt[3]{-4C}$, so that the action of $\sigma$ on $x$ determines that on $Q$. Therefore, we obtain the map 
		\begin{flalign*}
			E'(K_v)/\psi(E(K_v))&\longrightarrow K_v^*/K_v^{*^3}\\
			(u,v) &\longmapsto (v + \sqrt{-27C})^{-1}\\
			(0,\sqrt{-27C})& \longmapsto -4C 
		\end{flalign*}
		If our point $(u,v)$ corresponds to a generator of this group then we have that there exists $z \in K_{v}^{*^3}$ such that 
		\[
		v + \sqrt{-27C} = z^3\delta^{-1}
		\]
		Now since $\delta$ is a generator of the Selmer group, we have that $\delta^{-1}$ is also a generator, and we may assume that it is also integral, and so we continue to write $\delta$. Substituting $v= z^3\delta -  \sqrt{-27C} $ into our equation for $E'$ returns 
		\begin{flalign*} 
			u^3 & = (z^3\delta-\sqrt{-27C})^2 + 27C\\
			& = z^3\delta(z^3\delta-2\sqrt{-27C}).
		\end{flalign*} 
		This implies that $\delta(z^3\delta-2\sqrt{-27C})$ is an element of $K_v^{*^{3}}$. As such we can instead solve 
		\[
		t^3 - \delta(z^3\delta -2\sqrt{-27C}) = 0, 
		\]
		where $t= u/z$. We homogenise the equation so that we may lift any solutions using Hensel's lemma. 
		\[
		T^3 - \delta(Z^3\delta -2\sqrt{-27C}W^3) =0 
		\]
		
		Then we have that $z = Z/W$. Hence $u = ZT/W^2$ and $v = (Z/W)^3\delta - \sqrt{-27C}$. One method to compute such a solution is via a brute force search of the points $(\bar{T},\bar{Z},\bar{W}) = (t_1+\rho t_{2}, z_1+\rho z_2, w_1 + \rho w_2)$ in $\mathcal{O}_v/\mathfrak{m}_v^n$ that lift to a solution. There are finitely many values $\delta \in K_v^*/K_v^{*^3}$ and finitely many such tuples. To slighly accelerate this computation, one may multiply through by an appropriate power of the uniformiser $\pi\in\mathfrak{m}_{v}$ so that $Z$ and $W$ are coprime, i.e. that at least one has valuation equal to zero. If no such solution is found after a reasonable number of $n$, it likely that there is a power $n$ of $\mathfrak{m}_v$ such that the equation admits no solutions modulo $\mathfrak{m}_v^n$. With a bit of knowledge of the three torsion group $E(K_v)[3]$, we will see that this latter step will often not be necessary.
		
		%Let $z = Z/\pi^n$ for $n\geq 0$. We clear out any negative valuations by multiplying through by $\pi^{3n}$, where $v(\pi)=1$: 
		%\[
		%T^3 - \delta(Z^3\delta-2\sqrt{-27C}\pi^{3n}) = 0
		%\]
		%	and we obtain that $u = ZT/\pi^{2n}$ and $v = \delta(Z/\pi^n)^3-\sqrt{-27C}$. From these computations we may assume that $Z$ and $2\sqrt{-27C}\pi^{3n}$ are coprime, i.e. at least one has valuation equal to 0. 
		
		Now, for the dual $\hat{\psi}$ we compute that $u = 9\sqrt{f}+9\sqrt{\bar{f}}+3x$  with $f = (y+\sqrt{C})^2$ and $\bar{f} = (y-\sqrt{C})^2$. This implies that
		\begin{flalign*}
			E(K_v)/\hat{\psi}(E'(K_v))&\longrightarrow K_v^*/K_v^{*^3}\\
			(x,y) &\longmapsto (y+\sqrt{C})^{-1}\\
			(0, \sqrt{C})&\longmapsto 4C
		\end{flalign*} 
		This means that $\sqrt[3]{4C} = 2\cdot 3\sqrt[3]{-2\cdot 3^2 \cdot 5^2} \in K_{v}^{*^3}$ if and only if $E[3]\subseteq E(K_v)$. As usual in descent via an isogeny, we have the short exact sequence of $\mathbb{F}_3$-vectors spaces: 
		\[
		0\longrightarrow \frac{E'(K_v)[\hat{\psi}]}{\psi(E(K_v)[3])}\longrightarrow \frac{E'(K_v)}{\psi(E(K_v))}\longrightarrow \frac{E(K_v)}{3E(K_v)} \longrightarrow \frac{E(K_v)}{\hat{\psi}(E'(K_v))}\longrightarrow 0,
		\]
		As such, a basis of $E(K_v)/3E(K_v)$ is selected via picking the basis elements of $E(K_v)/\hat{\phi}(E'(K_v))$ and the images of $E'(K_v)/\phi(E(K_v))$ excluding those that are in the kernel of $\hat{\phi}$. Again, $E'[3]\subseteq E(K_v)$ if and only if $\mathcal{P}\in E(K_v)[3]$ is an element of $3E(K_v)$.
		
		Since $X(K_v)\neq\emptyset $, we have that $X_v \cong E_v$ so that there exists a $K_v$-rational isomorphism $E_v\rightarrow X_v$.  Magma does not have general schemes over $p$-adic fields implemented. To compute this map, we will find an algebraic field extension $F$ of $K$ such that $F\mathbb{Q}_p\subseteq K_v$ and $X/F\cong E/F$. Then using Magma, it is a simple matter to obtain this map. As $X(F)\neq\emptyset$, we will obtain an isomorphism $\phi : E_1 \rightarrow X$ for some elliptic curve $E_1$. The elliptic curves $E_1$ and $E$ are isomorphic via some map $\phi_1 : E \rightarrow E_1$, and we compose them $\phi' := \phi_1\circ \phi$ to obtain an $F$-rational map which lifts to a map on $K_v$ using the fibre product $(-)\times_k K_{\nu}$. 
		
		Suppose that $\mathcal{P}\in X(K)$, then $K(\mathcal{P}) = K$, which means that $\deg(\mathcal{P})=1$. Thus, we have that for any $v\in\mathfrak{M}(K)$ that $\pi_{v}^{-1}\mathcal{P}$ corresponds to exactly one point $\mathcal{Q}\in X_{v}$ with $\pi_{v}(\mathcal{Q})=\mathcal{P}$ such that $K_v(\mathcal{Q}) = K_{v}$ by Corollary \ref{corollary divisors}. Thus we have that $\mathcal{Q}\in X_{v}(K_v)$ so that $\phi_{v} = \theta_v(\text{Norm}_\mathcal{Q}(f(\mathcal{Q})))=\theta_{v}(f(\mathcal{Q}))$, and also we note $\mathcal{Q}$ will have the same coordinates as $\mathcal{P}$ when viewed as $K_v$-projective point. Therefore, for each $v$, we have that $\mathcal{Q}$ is given as linear combination of the basis elements in $\text{Pic}(X_v)/3\text{Pic}(X_v)$.  Since $\mathcal{Q}$ is a degree 1 point of $X(K_v)$ and we have well-defined degree modulo $3$, we can thus write $\mathcal{Q} = a_{2,1}\mathcal{Q}_{2,1}+a_{2,2}\mathcal{Q}_{2,2}$ with $a_{2,1} + a_{2,2} = 1$, $\mathcal{Q}=a_{5,1}\mathcal{Q}_{5,1} + a_{5,2}\mathcal{Q}_{5,2}$ with $a_{5,1} + a_{5,2} = 1$ and $\mathcal{Q}=a_{3,1}\mathcal{Q}_{3,1} + a_{3,2}\mathcal{Q}_{3,2}+a_{3,3}\mathcal{Q}_{3,3}+a_{3,4}\mathcal{Q}_{3,4}$ such that $\sum a_{i} =1$ in the respective groups $X(K_v)$. Then, via our main theorem, we have that
		\[
		\mathcal{P}\mapsto \prod_{v}\phi_{v}([\mathcal{P}])=1.
		\]   