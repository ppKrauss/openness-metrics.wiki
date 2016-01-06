Welcome to the openness-metrics wiki!


## Nivies de agregação ##
Os documentos são associados a suas respectivas licenças. Um conjunto de documentos é simplesmente uma lista nomes de licenças... Para simplificar, uma lista de pares licença-quantidade, pois a mesma licença pode aparecer em diversos documentos. Formalmente:

> C = { (licença1,qt1), (licença1,qt2), ... ,(licençaN,qtN) }

O mesmo conjunto pode também ser representado em termos persentuais. Seja *Tot* a soma de *qt1* a *qtN*, temos `p_i=qt_i/Tot`, que pode ser acrescentado ao conjunto:

> P = {(licença1,qt1,p1), (licença1,qt2,p2), ... ,(licençaN,qtN,pN)}

Quando *N* é 1, 2 ou 3 a apresentação de *P* pode se fazer por uma simples tabela. Quando *N* é maior, fica mais difícil tirar alguma conclusão da tabela, passando a ser importante a agregação. Para comparar dois resultados de *P* também pode ser importante a agregação.  

Ao agregar as licenças nas respectivas famílias, também é possível associar à família um *grau de abertura*. O conjunto agregado se torna algo como 

> Q = {(familia1,grau1,{licença11,licença11,...,licençaM1},qt11+q12+...qM1,p11+p12+...+pM1), (familia2,grau2,{...},...), ...}

Na apresentação dos resultados dispensaça-se a listagem de licenças da família, bastam o nome da família, o seu grau e o percentual de documentos. 

| nivel                               | apresentação                               |
| ----------------------------------- |--------------------------------------------|
| 1. licenças agregadas em familias   | cada familia com seu grau e seu percentual totalizado |
| 2. familias agregadas em escopos    | cada escopo com seu grau médio e seu percentual totalizado|
| 3. escopos agregados em média ponderada | média ponderada final                  |
