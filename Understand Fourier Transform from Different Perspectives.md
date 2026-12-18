# Understand Fourier Transform from Different Perspectives

## 1. From the Perspective of Integral Transform

### 1.1 Basic Idea of Integral Transform

An integral transform converts one function into another by integrating it against a kernel function. Its general form is

$$
F(s) = \int f(t) K(t,s)\,dt. \tag{1.1}
$$

Here, $f(t)$ is the original function, $F(s)$ is the transformed function, and $K(t,s)$ is the kernel.

How does the kernel measure $f(t)$? Each value of $s$ selects a different function of $t$ from the family $K(t,s)$. For real-valued, square-integrable functions, we can interpret the integral as a dot product.

- If $F(s_0)=0$, then $f(t)$ and $K(t,s_0)$ are orthogonal.
- If $|F(s_1)|>|F(s_2)|$ and the two kernels have the same norm, then $f(t)$ aligns more strongly with $K(t,s_1)$ than with $K(t,s_2)$. Taking the absolute value ignores the sign of the alignment.

Now consider the Fourier transform, where $j^2=-1$.

$$
F(\omega) = \int_{-\infty}^{\infty} f(t)e^{-j\omega t}\,dt. \tag{1.2}
$$

The kernel $K(t,\omega)=e^{-j\omega t}$ acts as a probe. As we vary $\omega$, we measure the contribution of each angular frequency to $f(t)$.

### 1.2 Inverse Integral Transform

An inverse transform reconstructs the original function from its transformed representation. When the inverse of (1.1) has an integral kernel $L(s,t)$, we can write it as

$$
f(t) = \int F(s) L(s,t)\,ds. \tag{1.3}
$$

- **Analysis** uses the forward kernel to measure the original function.
- **Synthesis** combines the inverse kernel functions, weighted by those measurements, to reconstruct the original function.

The inverse Fourier transform is

$$
f(t) = \frac{1}{2\pi}\int_{-\infty}^{\infty} F(\omega)e^{j\omega t}\,d\omega. \tag{1.4}
$$

Why does the factor $\frac{1}{2\pi}$ appear? Replace it with an unknown constant $C$ and substitute (1.2) into the inverse transform. Interpreting the integral over $\omega$ in the distributional sense gives

$$
\begin{aligned}
f(t) &= C \int_{-\infty}^{\infty}
  \left[\int_{-\infty}^{\infty} f(\tau)e^{-j\omega\tau}\,d\tau\right]
  e^{j\omega t}\,d\omega \\
&= C \int_{-\infty}^{\infty} f(\tau)
  \left[\int_{-\infty}^{\infty} e^{j\omega(t-\tau)}\,d\omega\right]d\tau \\
&= C \int_{-\infty}^{\infty} f(\tau)\,2\pi\delta(t-\tau)\,d\tau \\
&= 2\pi C f(t).
\end{aligned}
\tag{1.5}
$$

The Dirac delta $\delta(t-\tau)$ picks out the value $f(t)$. To recover the original function, we need $2\pi C=1$, so we choose $C=\frac{1}{2\pi}$.

### 1.3 Normalization of the Kernel Function

A kernel can give a larger result simply because its norm is larger. To compare how well different kernels match the same function, we can divide each kernel by its norm, provided that the norm is finite and nonzero.

$$
\widetilde{K}(t,s) = \frac{K(t,s)}{\lVert K(\cdot,s)\rVert}. \tag{1.6}
$$

A common choice is the $L^2$ norm.

$$
\lVert K(\cdot,s)\rVert_2 = \left(\int |K(t,s)|^2\,dt\right)^{1/2}. \tag{1.7}
$$

Using the normalized kernel gives

$$
F(s) = \int f(t)\widetilde{K}(t,s)\,dt. \tag{1.8}
$$

What happens when we try this with the Fourier kernel? Since $|e^{-j\omega t}|=1$ for every $t$, its squared norm over the whole real line diverges.

$$
\int_{-\infty}^{\infty}|e^{-j\omega t}|^2\,dt
= \int_{-\infty}^{\infty}1\,dt
= \infty.
$$

We therefore cannot scale the Fourier kernel to have unit $L^2$ norm on the whole real line. The factor $\frac{1}{2\pi}$ in (1.4) serves a different purpose. It ensures that the forward and inverse transforms together recover $f(t)$.
