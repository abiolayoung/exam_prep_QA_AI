# 39.Предел функции $\dfrac{sin(x)}{x}$  при x → 0. Следствия.

***Первый замечательный предел***:

$\lim\limits_{x -> 0} \dfrac{sin(x)}{x} = 1$

В 38 вопросе я привел доказательство, что $sin(x) < x < tg(x)$,  $x \in (0;\dfrac{\pi}{2})$(рекомендую обратить внимание на скриншот)

Разделим всё на $sin(x)$

$1 < \dfrac{x}{sin(x)} < \dfrac{1}{cos(x)}$ ⇒ (переверну неравенство):

$cos(x) < \dfrac{sin(x)}{x} < 1$

$\lim\limits_{x -> 0} cos(x) = 1$, 1→ 1 ⇒ (по теореме о двух милиционерах): $\lim\limits_{x -> 0} \dfrac{sin(x)}{x} = 1$

Т.к. функция $sin(x)$ - нечетная(при отрицательных x принимает отрицательные значения), $cos(x)$ - четная функция(при изменении знака аргумента - знак функции не меняется),

то на интервале $x \in (-\dfrac{\pi}{2};0)$ отношение $\dfrac{sin(x)}{x}$ не изменит знак ⇒ $\lim\limits_{x -> 0} \dfrac{sin(x)}{x} = 1$

***Следствия из первого замечательного предела***:

***1)***$\lim\limits_{x -> 0} \dfrac{tg(x)}{x} = \lim\limits_{x -> 0} \dfrac{arctg(x)}{x} = \lim\limits_{x -> 0} \dfrac{arcsin(x)}{x} = 1$ 

1.1)$\lim\limits_{x -> 0} \dfrac{tg(x)}{x} = \lim\limits_{x -> 0} \dfrac{sin(x)}{cos(x) * x} = \lim\limits_{x -> 0} \dfrac{1}{cos(x)} * \lim\limits_{x -> 0} \dfrac{sin(x)}{x} = 1 * 1 = 1$ ( справедливо по теореме о пределе композиции функций.)

1.2)$\lim\limits_{x -> 0} \dfrac{arctg(x)}{x}$  (по теореме о пределе композиции функций):

Пусть  $t(x) = arctg(x), x = tg(t)$ 

$\lim\limits_{x -> 0} \dfrac{t(x)}{tg(t(x))} = \lim\limits_{t -> 0} \dfrac{t}{tg(t)}$ (по теореме о пределе композиции функций(12 билет)) $= 1$

1.3)Случай с $arcsin$  расписывается аналогично.

***2)***$\lim\limits_{x -> 0} \dfrac{1 - cos(x)}{x^{2}} = \dfrac{1}{2}$

$\lim\limits_{x -> 0} \dfrac{1 - cos(x)}{x^{2}} = \lim\limits_{x -> 0} \dfrac{(1 - cos(x))(1 + cos(x))}{x^{2}*(1 + cos(x))} = \lim\limits_{x -> 0} \dfrac{sin^{2}x}{x^{2}*(1 + cos(x))}$

(по теореме о пределе композиции функций) $= \lim\limits_{x -> 0}1 * \dfrac{1}{1 + cos(x)} = \dfrac{1}{2}$