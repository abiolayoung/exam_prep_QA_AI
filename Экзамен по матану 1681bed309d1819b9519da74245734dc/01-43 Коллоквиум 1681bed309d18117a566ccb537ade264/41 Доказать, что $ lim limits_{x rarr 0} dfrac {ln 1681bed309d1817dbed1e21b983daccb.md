# 41. Доказать, что $\lim\limits_{x \rarr 0}\dfrac {ln(1 + x)} x=1,$ $\lim\limits_{x \rarr 0}\dfrac {a^x-1} x =ln\:a,$ $\lim\limits_{x \rarr 0}\dfrac {(1 + x)^\alpha-1} x =\alpha.$ Ермолович Анна.

$$
\lim\limits_{x \rarr 0}\dfrac {\log_{\tiny a}(1+x)} x=\dfrac 1 {\ln a},\quad a>0,\;a≠1.
$$

В *частности,*

$$
\lim\limits_{x \rarr 0}\dfrac {\ln(1 + x)} x=1
$$

***Доказательство.*** Так как $\log_{\tiny a}(1+x) = \dfrac {\ln(1+x)}{\ln a},$ достаточно доказать равенство для натурального логарифма. Имеем

$$
\lim\limits_{x \rarr 0}\dfrac {\ln(1 + x)} x=\lim\limits_{x \rarr 0} {\ln(1 + x)}^{\tiny\dfrac 1 x}=\ln\lim\limits_{x \rarr 0} {(1 + x)}^{\tiny\dfrac 1 x}=\ln e = 1.
$$

- **пояснения**
    
    $$
    \ln x^n=n\ln x
    $$
    
    $$
    \darr
    $$
    
    $$
    \dfrac 1 x\ln(1 + x)={\ln(1 + x)}^{\tiny\dfrac 1 x}
    $$
    

Во втором равенстве мы воспользовались непрерывностью логарифма в точке $e$ и теоремой о непрерывности композиции (для ее применения мы доопределяем ${(1 + x)}^{\tiny\dfrac 1 x} = e$ при $x = 0$). $\quad\square$

$$
\lim\limits_{x \rarr 0}\dfrac {a^x-1} x =\ln a,\quad a>0.
$$

В *частности,*

$$
\lim\limits_{x \rarr 0}\dfrac {e^x-1} x =1.
$$

***Доказательство.*** При $a=1$ доказываемое равенство тривиально; пусть $a≠1.$ Возьмем последовательность $\{x_{\tiny n}\}: x_{\tiny n} \rarr 0, x_{\tiny n} ≠0.$ Тогда в силу непрерывности и строгой монотонности показательной функции $y_{\tiny n}=a^ {x_{\tiny n}}-1 \rarr 0,\; y_{\tiny n} ≠0.$ При этом

$$
x_{\tiny n}\ln a=\ln (1+y_{\tiny n}).
$$

- **пояснения**
    
    $$
    1+y_{\tiny n}=a^ {x_{\tiny n}}
    $$
    
    $$
    e^{\ln(1+y_{\tiny n})}=e^{x_{\tiny n}\ln a}\Harr x_{\tiny n}\ln a=\ln(1+y_{\tiny n})
    $$
    

Пользуясь замечательным пределом для логарифма, находим

$$
\dfrac {a^{x_{\tiny n}}-1}{x_{\tiny n}}=\dfrac {y_{\tiny n}} {x_{\tiny n}}=\dfrac {y_{\tiny n}} {\ln(1+y_{\tiny n})}\ln a\rarr \ln a.\quad\square
$$

- **пояснения**
    
    $$
    x_{\tiny n}=\dfrac{\ln(1+y_{\tiny n})}{\ln a}
    $$
    

$$
\lim\limits_{x \rarr 0}\dfrac {(1 + x)^\alpha-1} x =\alpha, \quad\alpha\in\mathbb R.
$$

***Доказательство.*** При $\alpha=0$ доказываемое равенство тривиально; пусть $\alpha≠0.$ Возьмем последовательность $\{x_{\tiny n}\}: x_{\tiny n} \rarr 0, x_{\tiny n} ≠0;$ не уменьшая общности, можно считать, что $| {x_{\tiny n}}|<1.$ Тогда в силу непрерывности и строгой монотонности степенной функции $y_{\tiny n}={(1 +x_{\tiny n})}^\alpha-1  \rarr 0,\; y_{\tiny n} ≠0.$ При этом

$$
\alpha\ln(1+x_{\tiny n})=\ln(1+y_{\tiny n}).
$$

- **пояснения**
    
    $$
    y_{\tiny n}+1={(1 +x_{\tiny n})}^\alpha 
    $$
    
    $$
    e^{\ln(1+y_{\tiny n})}=e^{\alpha\ln(1+x_{\tiny n})}\Harr\alpha\ln(1+x_{\tiny n})=\ln(1+y_{\tiny n})
    $$
    

Пользуясь замечательным пределом для логарифма, находим

$$
\dfrac {(1 + x_{\tiny n})^\alpha-1} {x_{\tiny n}}=\dfrac {y_{\tiny n}} {x_{\tiny n}}=\dfrac {y_{\tiny n}} {\ln(1+y_{\tiny n})}\alpha\dfrac {\ln (1+x_{\tiny n})} {x_{\tiny n}} \rarr \alpha.\quad\square
$$

- **пояснения**
    
    $$
    \alpha=\dfrac {\ln(1+y_{\tiny n})}{\ln(1+x_{\tiny n})}\Harr1=\dfrac\alpha{\dfrac {\ln(1+y_{\tiny n})}{\ln(1+x_{\tiny n})}}=\dfrac {\alpha\ln(1+x_{\tiny n})}{\ln(1+y_{\tiny n})}
    $$
    
    Умножим на $1=\dfrac {\alpha\ln(1+x_{\tiny n})}{\ln(1+y_{\tiny n})}:$
    
    $$
    \dfrac {y_{\tiny n}} {x_{\tiny n}}=\dfrac {y_{\tiny n}} {x_{\tiny n}}\dfrac {\alpha\ln(1+x_{\tiny n})}{\ln(1+y_{\tiny n})}=\dfrac {y_{\tiny n}} {\ln(1+y_{\tiny n})}\alpha\dfrac {\ln (1+x_{\tiny n})} {x_{\tiny n}}
    $$
    

[40. Предел Функции $\Big(1+\dfrac1x\Big)^x$при  $x\rarr\infty$. Ермолович Анна.](41%20%D0%94%D0%BE%D0%BA%D0%B0%D0%B7%D0%B0%D1%82%D1%8C,%20%D1%87%D1%82%D0%BE%20$%20lim%20limits_%7Bx%20rarr%200%7D%20dfrac%20%7Bln%201681bed309d1817dbed1e21b983daccb/40%20%D0%9F%D1%80%D0%B5%D0%B4%D0%B5%D0%BB%20%D0%A4%D1%83%D0%BD%D0%BA%D1%86%D0%B8%D0%B8%20$%20Big(1+%20dfrac1x%20Big)%5Ex$%D0%BF%D1%80%D0%B8%20$x%20r%201681bed309d18110b6f3e6225b915af1.md)