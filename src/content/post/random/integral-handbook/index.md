+++
title = '常用积分快速参考手册'
published = 2025-10-10
description = ''
image = ''
tags = ['Reference', 'Analysis']
category = ''
draft = false
lang = ''
+++

# 常用积分快速参考手册

## 基本的初等函数

| $f(x)$                                                   | $\int f(x) \mathrm dx + C$                        |
| -------------------------------------------------------- | ------------------------------------------------- |
| $x^p$                                                    | $\frac{1}{p + 1} x^{p + 1}$                       |
| $\frac 1 x$                                              | $\ln \|x\|$                                       |
| $\exp x$                                                 | $\exp x$                                          |
| $a^x$                                                    | $\frac 1 {\ln a} a^x$                             |
| $\ln x$                                                  | $x \ln x - x$                                     |
| $\log_ax$                                                | $\frac{1}{\ln a}(x \ln x - x)$                    |
| $\sin x$                                                 | $-\cos x$                                         |
| $\cos x$                                                 | $\sin x$                                          |
| $\tan x$                                                 | $\ln \|\sec x\| = -\ln \|\cos x\|$                |
| $\cot x$                                                 | $\ln \|\sin x\|$                                  |
| $\sec x = \frac{1}{\cos x}$                              | $\ln \|\sec x + \tan x\|$                         |
| $\csc x = \frac{1}{\sin x}$                              | $\ln \|\csc x - \cot x\|$                         |
| $\arcsin x$                                              | $x \arcsin x + \sqrt{1-x^2}$                      |
| $\arccos x$                                              | $x \arccos x - \sqrt{1-x^2}$                      |
| $\arctan x$                                              | $x \arctan x - \frac12\ln(x^2+1)$                 |
| $\sinh x$                                                | $\cosh x$                                         |
| $\cosh x$                                                | $\sinh x$                                         |
| $\tanh x$                                                | $\ln \cosh x$                                     |
| $\coth x$                                                | $\ln(\exp x - \exp -x) = \ln (2 \sinh x)$         |
| $\operatorname{sech} x = \frac 1 {\cosh x}$              | $\arctan \sinh x$                                 |
| $\operatorname{csch} x = \frac{1}{\sinh x}$              | $\ln \tanh \frac{x}{2}$                           |
| $\operatorname{arcsinh} x = \ln(x + \sqrt{x^2 + 1})$     | $x \operatorname{arcsinh} x - \sqrt{x^2+1}$       |
| $\operatorname{arccosh} x = \ln (x + \sqrt{x^2 - 1})$    | $x \operatorname{arccosh} x - \sqrt{x^2 - 1}$     |
| $\operatorname{arctanh} x = \frac12 \ln \frac{1+x}{1-x}$ | $x \operatorname{arctanh} x + \frac12 \ln(1-x^2)$ |

## 反（双曲）三角的倒数

$$
\int \frac{1}{\sqrt{1-x^2} } \mathrm d x = \arcsin x + C
$$

$$
\int \frac{1}{1 + x^2}  \mathrm d x = \arctan x + C
$$

$$
\int \frac{1} {\sqrt{x^2 + 1} } \mathrm dx = \operatorname{arcsinh} x + C
$$

$$
\int \frac{1}{ \sqrt{x^2 - 1} } \mathrm d x = \operatorname{arccosh} x + C
$$

$$
\begin{align*}
\int \frac{1}{1 - x^2 }\mathrm dx
&= \frac{1}{2} \ln \left| \frac{1 + x}{1 - x}\right| + C
\\ &= \operatorname{arctanh} x + C
\tag{ \( |x| < 1 \) }
\end{align*}
$$

加上常数的推广版本 ( $a > 0$ )

$$
\int \frac{1}{\sqrt{a^2 - x^2} } \mathrm dx
= \arcsin \left( \frac{1}{a} x \right) + C
$$

$$
\int \frac{1}{a^2 + x^2} \mathrm dx 
= \frac 1 a \arctan \left( \frac 1 a x \right) + C
$$

$$
\int \frac{1}{\sqrt{x^2 + a^2} } \mathrm dx
= \ln (x + \sqrt {x^2 + a^2}) + C
$$

$$
\int \frac{1}{\sqrt{x^2 - a^2} }\mathrm dx
= \ln(x + \sqrt{x^2-a^2}) + C
$$

$$
\begin{align*}
\int \frac{1}{a^2 - x^2 }\mathrm dx
&= \frac{1}{2a} \ln \left| \frac{a + x}{a - x} \right| + C
\\ &= \frac 1a \operatorname{arctanh} \left( \frac 1 a x \right) + C
\tag{ \( |x| < a \) }
\end{align*}
$$



## 次级结论

导数除以自身

$$
\int \frac{f'(x)}{f(x)} \,\mathrm d x
= \ln \left| f(x) \right| + C
$$

其他（ [参考来源](https://zhuanlan.zhihu.com/p/436019019) ） ( $a > 0$ )

$$
\int \sqrt{a^2-x^2} \mathrm dx
= \frac12 \left(
\sqrt{a^2-x^2} + a^2 \arcsin \left( \frac1a x \right)
\right) + C
$$

$$
\int \sqrt{x^2 \pm a^2} \mathrm dx
= \frac12 \left(
x \sqrt{x^2 \pm a^2}
\pm a^2 \ln |x + \sqrt{x^2 \pm a^2} |
\right) + C
$$

$$
\int \frac{1}{ (a^2 + x^2)^2 } \mathrm dx
= \frac{1}{2a^3} \left(
\arctan \left( \frac 1 a x \right) +
\frac{ax}{x^2 + a^2}
\right) + C
$$

$$
\int \exp x \sin x \mathrm d x
= \frac12 \exp x(\sin x - \cos x) + C
$$

$$
\int \exp x \cos x \mathrm dx
= \frac12 \exp x ( \sin x + \cos x) + C
$$
